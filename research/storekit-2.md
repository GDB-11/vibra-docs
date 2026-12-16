# Investigación: StoreKit 2

PBI VIBR2-1168 · Tarea VIBR2-1169 · Sprint 3 · Redactado el 2026-12-15

## 1. Resumen

StoreKit 2 es la API en Swift de Apple para compras dentro de la app, disponible desde iOS 15. Usa `async`/`await` y entrega cada transacción firmada por la App Store en formato JWS, ya comprobada por el framework.

En Vibra cubre las dos formas de escuchar:

- **Suscripción** mensual o anual: acceso a todo el catálogo mientras esté vigente.
- **Compra** de un álbum o una pista: acceso permanente.

Los pagos son simulados con StoreKit Testing en Xcode y un archivo local `Vibra.storekit`, sin App Store Connect ni cobros reales ([decisión 010](../decisions/010-simulated-payments-storekit2.md)). Quién puede escuchar qué lo decide el backend ([decisión 009](../decisions/009-entitlements-backend.md)).

## 2. Diferencias con StoreKit 1

Apple marca la API original (StoreKit 1) como **deprecada** y recomienda la API en Swift cuando la versión mínima del sistema lo permite. Las compras hechas con cualquiera de las dos son visibles desde ambas.

| Aspecto | StoreKit 1 (API original) | StoreKit 2 |
|---|---|---|
| Disponibilidad | iOS 3+ | iOS 15+ |
| Modelo de programación | Delegados, observadores y callbacks | `async`/`await` y `AsyncSequence` |
| Cargar productos | `SKProductsRequest` + delegado | `try await Product.products(for:)` |
| Comprar | Añadir un `SKPayment` a `SKPaymentQueue` | `try await product.purchase(options:)` |
| Resultado de la compra | Llega aparte, al `SKPaymentTransactionObserver` | Valor de retorno: `.success`, `.pending`, `.userCancelled` |
| Cambios fuera de la compra | El mismo observador | `Transaction.updates` |
| Finalizar | `SKPaymentQueue.finishTransaction(_:)` | `await transaction.finish()` |
| Prueba de compra | Recibo de la app, un archivo que hay que leer y validar | Una transacción firmada (JWS) por cada compra o renovación |
| Verificación | A cargo del desarrollador | Automática, expuesta como `VerificationResult`; el servidor puede volver a verificar |
| Qué posee el usuario | Se deduce del recibo | `Transaction.currentEntitlements` |
| Restaurar | `restoreCompletedTransactions()` | El historial ya está disponible; `AppStore.sync()` solo a petición del usuario |
| Estado de la suscripción | Se deduce del recibo o se consulta desde el servidor | `Product.SubscriptionInfo.status(for:)` y `RenewalInfo` |
| Vincular con una cuenta propia | `applicationUsername` (string) | `appAccountToken` (UUID) |
| Validación en servidor | `verifyReceipt` (deprecado) | App Store Server API y App Store Server Library |
| Interfaz | Propia | Propia o StoreKit views (`StoreView`, `ProductView`, `SubscriptionStoreView`, iOS 17+) |

**Por qué StoreKit 2 en Vibra:** la app es nueva, apunta a iOS 26.5 y usa Swift 6 con concurrencia estricta. No hay ningún motivo de compatibilidad para usar la API original.

## 3. Tipos de producto

| Tipo (`Product.ProductType`) | Qué es | ¿Caduca? | ¿Se restaura? | Ejemplo | En Vibra |
|---|---|---|---|---|---|
| `.consumable` | Se gasta y se puede volver a comprar | Al usarse | No | Monedas en un juego | No se usa |
| `.nonConsumable` | Se compra una vez | No | Sí | Desbloquear una función | **Sí**: 5 álbumes y 42 pistas (a 15 de diciembre) |
| `.autoRenewable` | Suscripción que se cobra cada periodo hasta cancelarse | Al final del periodo, si no se renueva | Sí, mientras esté vigente | Música en streaming | **Sí**: plan mensual (S/ 16.90) y anual (S/ 149.90) |
| `.nonRenewable` | Acceso por un tiempo fijo, sin renovación automática | Sí; la duración la controla la app | La gestiona la app | Pase de una temporada | No se usa |

Notas:

- Los dos planes están en un mismo **grupo de suscripción** («Vibra Premium»). Un usuario tiene como máximo una suscripción activa por grupo, y pasar de mensual a anual es un cambio de nivel o de duración, no una segunda suscripción.
- Cada álbum o pista a la venta es **un producto distinto** de StoreKit. Por eso la demo vende pocos. El backend los relaciona con el catálogo mediante `storeProductId`.
- La compra perpetua es `.nonConsumable`. Si fuera `.consumable`, no aparecería como derecho vigente y no se podría restaurar.

Configuración: [`Vibra.storekit`](../../vibra-ios/Vibra.storekit).

## 4. Verificación de transacciones

### 4.1 Cómo funciona

1. La App Store firma cada transacción como un **JWS** (JSON Web Signature).
2. StoreKit comprueba la firma en el dispositivo y entrega un `VerificationResult<Transaction>`:
   - `.verified(transaction)`: pasó las comprobaciones de StoreKit.
   - `.unverified(transaction, error)`: no las pasó. No se debe dar acceso.
3. La app entrega el contenido y llama a `transaction.finish()`. Una transacción sin finalizar vuelve a aparecer en `Transaction.unfinished`.

```swift
switch result {
case .verified(let transaction):
    try await entregar(transaction)   // primero se entrega
    await transaction.finish()        // después se finaliza
case .unverified(_, let error):
    registrar(error)                  // sin acceso
}
```

Las transacciones llegan por cuatro vías, y una app tiene que contemplarlas todas:

| Vía | Cuándo |
|---|---|
| Resultado de `Product.purchase()` | Compra iniciada en la app, en ese momento |
| `Transaction.updates` | Renovaciones, aprobaciones de Ask to Buy, reembolsos, compras en otro dispositivo. Se escucha desde el arranque |
| `Transaction.unfinished` | Transacciones que la app no llegó a finalizar (cierre inesperado, sin red) |
| `Transaction.currentEntitlements` | Lo que da derecho a algo ahora mismo. Vibra lo usa al restaurar |

### 4.2 Dispositivo frente a servidor

La verificación de StoreKit ocurre en el dispositivo y protege a la app. **No protege al backend:** un servidor que recibe «compré X» no tiene por qué creerlo, porque la petición se puede fabricar sin la app. En producción, el servidor verifica el JWS (`Transaction.jwsRepresentation` expone el valor firmado) con la App Store Server Library, consulta la App Store Server API y recibe App Store Server Notifications V2 para renovaciones y reembolsos.

### 4.3 Qué hace Vibra

```mermaid
sequenceDiagram
    participant App as App (PurchaseService)
    participant SK as StoreKit 2
    participant API as vibra-backend
    App->>SK: purchase(options: [.appAccountToken(cuenta)])
    SK-->>App: .success(VerificationResult)
    alt unverified
        App->>App: registra el error, no envía nada
    else verified
        App->>App: obtiene y persiste la Idempotency-Key
        App->>API: POST /v1/storekit/transactions
        alt 200 o 409 duplicate-purchase
            API-->>App: aceptada o ya comprada
            App->>SK: transaction.finish()
        else 403, 5xx o sin red
            API-->>App: fallo temporal
            App->>App: no finaliza; reintenta de 5 s a 5 min
        else 400, 404 o 422
            API-->>App: rechazada
            App->>App: no finaliza; no reenvía hasta restaurar o reabrir la app
        end
    end
```

Decisiones de diseño:

- **Se finaliza después de que el backend acepte.** Si la app se cierra entre la compra y el registro, la transacción sigue en `Transaction.unfinished` y se reenvía. La excepción son las transacciones revocadas, que se finalizan sin enviarse.
- **Una `Idempotency-Key` por cuenta y transacción**, guardada en disco antes del envío, para que un reintento no duplique el pago.
- **`appAccountToken` lleva el ID de la cuenta de Vibra**, de modo que una transacción de otra cuenta en el mismo dispositivo no se le atribuye al usuario actual.
- **Un solo envío en vuelo por transacción**, porque `purchase()` y `Transaction.updates` pueden entregar la misma a la vez.

**Limitación conocida:** Vibra no envía el JWS. Manda `productId`, `transactionId` y `expiresDate`, y el backend confía en esos datos solo con `Billing:DemoMode=true`. Con el modo demo activo, cualquier usuario registrado puede darse acceso con una transacción inventada. Es aceptable para una demo de curso y no lo sería en producción ([decisión 010](../decisions/010-simulated-payments-storekit2.md)).

## 5. Pruebas con `StoreKitTest`

### 5.1 Entornos

| Entorno | Productos | Firma | Cuenta de pago de Apple | Para qué |
|---|---|---|---|---|
| StoreKit Testing en Xcode | Archivo `.storekit` local | Local, no la de la App Store | No (en Simulador) | Desarrollo, pruebas automáticas, la demo de Vibra |
| Sandbox | App Store Connect | App Store, entorno de pruebas | Sí | Integración real con los servidores de Apple |
| TestFlight | App Store Connect | App Store, entorno de pruebas | Sí | Pruebas con usuarios antes de publicar |

### 5.2 Pruebas manuales en Xcode

1. Crear un *StoreKit Configuration File* (File > New > File from Template).
2. Activarlo en Product > Scheme > Edit Scheme > Run > Options > **StoreKit Configuration**. El esquema `Vibra` ya apunta a `Vibra.storekit`.
3. Ejecutar la app desde Xcode y comprar.
4. Inspeccionar y manipular desde Debug > StoreKit > **Manage Transactions**: borrar, reembolsar, aprobar o rechazar compras pendientes.

En el editor del `.storekit` también se puede acelerar la renovación (Vibra la tiene en *Any Renewal Every 30 Seconds*), activar Ask to Buy y forzar errores.

### 5.3 Pruebas automáticas con `SKTestSession`

El framework `StoreKitTest` controla ese mismo entorno desde código:

| Necesidad | API |
|---|---|
| Abrir una sesión sobre un `.storekit` | `SKTestSession(contentsOf:)` |
| Partir de un estado limpio | `resetToDefaultState()`, `clearTransactions()` |
| Ejecutar sin diálogos | `disableDialogs = true` |
| Comprar desde la prueba | `buyProduct(identifier:)` |
| Simular un reembolso | `refundTransaction(identifier:)` |
| Forzar una renovación o caducidad | `forceRenewalOfSubscription(productIdentifier:)`, `expireSubscription(productIdentifier:)` |
| Ask to Buy | `askToBuyEnabled`, `approveAskToBuyTransaction(identifier:)`, `declineAskToBuyTransaction(identifier:)` |
| Acelerar el tiempo | `timeRate` |
| Simular fallos | `setSimulatedError(_:forAPI:)` (sustituye a `failTransactionsEnabled`, deprecado) |

Ejemplo con Swift Testing:

```swift
import StoreKitTest
import Testing

@Suite(.serialized)
struct CompraTests {
    @Test func unaCompraQuedaComoDerechoVigente() async throws {
        let session = try SKTestSession(contentsOf: url)
        session.resetToDefaultState()
        session.disableDialogs = true
        session.clearTransactions()

        _ = try await session.buyProduct(identifier: "vibra.track.the_new_abnormal.01")

        var ids: [String] = []
        for await case .verified(let transaction) in Transaction.currentEntitlements {
            ids.append(transaction.productID)
        }
        #expect(ids.contains("vibra.track.the_new_abnormal.01"))
    }
}
```

El ejemplo es ilustrativo y no se ha ejecutado.

Cuidados:

- El entorno de pruebas es **único y compartido** por todas las instancias de `SKTestSession`: estas pruebas deben ir en serie (`.serialized`).
- **Necesitan una app anfitriona.** En el paquete `Store`, sin anfitrión, fallan con `SKInternalErrorDomain Code=3` (`.notEntitled`). Deben vivir en un destino de pruebas alojado en la app.

### 5.4 Cómo se prueba Vibra

`StoreKitGateway` es un protocolo que aísla a StoreKit. Las reglas (cuándo finalizar, reintentos, idempotencia, restauración, cancelación) se prueban con dobles, sin la tienda.

### 5.5 Evidencia propia

Tomada del código y de las notas de cierre del Sprint 2 (6 de diciembre, Xcode 26.6, Simulador de iPhone 17 Pro). Los tipos de transacción y la renovación acelerada se documentan además con capturas propias de Manage Transactions (transacciones del 6 y del 13 de diciembre) y de la hoja de compra (15 de diciembre). No se repitieron ejecuciones al redactar este documento.

| Comprobación | Estado |
|---|---|
| Carga de los productos con precios en PEN (12 en ese momento) | Verificado en Simulador (VIBR2-1121) |
| Compras y suscripción contra el backend desplegado | Verificado a mano en Simulador |
| Cancelar desde Cuenta actualiza el estado | Verificado a mano en Simulador |
| «Mis compras» lista las compras | Verificado a mano en Simulador |
| Lógica del paquete `Store` con dobles | Verificado: la suite de `Store` pasó al cierre |
| Pruebas con `SKTestSession` ([`StoreKitSessionTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/StoreKitSessionTests.swift)) | **Escritas pero desactivadas** (`.disabled`): falta la app anfitriona |
| Ask to Buy | **Por verificar** |
| Doble compra | **Por verificar** a mano |
| Restauración de compras | **Por verificar** a mano |
| Errores sin conexión | **Por verificar** a mano |
| Cambio de los candados en las listas tras comprar | **Por verificar** a mano |
| Si Xcode repite IDs de transacción tras borrar las transacciones | **Por verificar** |
| Renovación automática cada 30 segundos | Verificado en Simulador (13 de diciembre, captura abajo) |
| Hoja de compra de StoreKit para una pista bloqueada | Verificado en Simulador (15 de diciembre, captura abajo) |

<img src="assets/storekit-purchase-sheet.png" alt="Hoja de compra de StoreKit sobre el muro de pago de Vibra, para la pista It Doesn't Matter a PEN 3.40" width="360">

*Hoja de compra, iPhone 17 Pro (Simulador, iOS 26.5), 15 de diciembre de 2026.* En la captura se ve que:

- Detrás está el **muro de pago de Vibra** («Contenido bloqueado»), que ofrece suscribirse, comprar la pista o escuchar la vista previa de 30 segundos.
- Delante está la **hoja del sistema** que abre `Product.purchase()`: la app no la dibuja. Muestra *It Doesn't Matter* (`vibra.track.dancing_undercover.1_08`), PEN 3.40 y *One-time charge*, por ser un no consumible.
- El encabezado *Xcode* y el aviso *For testing purposes only* confirman que es el entorno local, sin cobro.

![Manage Transactions en Xcode con la compra de una pista, la primera compra del plan mensual y sus primeras renovaciones](assets/storekit-first-transactions.png)

*Debug > StoreKit > Manage Transactions, iPhone 17 Pro (Simulador), transacciones del 6 de diciembre de 2026.* En la captura se ve que:

- La transacción 0 es la compra de un **no consumible**: la pista 03, *Brooklyn Bridge to Chorus*, por PEN 3.40. Queda como *Purchased*, sin fecha de caducidad ni renovaciones.
- La transacción 1 es la **primera compra del plan mensual** (12:41:23 p. m.).
- Desde la 2, cada renovación llega unos 30 segundos después de la anterior y lleva **Original Transaction ID: 1**, que apunta a esa primera compra.

![Manage Transactions en Xcode con las renovaciones del plan mensual de Vibra, una cada 30 segundos](assets/storekit-manage-transactions.png)

*Debug > StoreKit > Manage Transactions, iPhone 17 Pro (Simulador), 13 de diciembre de 2026.* En la captura se ve que:

- Cada renovación de `vibra.plan.monthly` es una **transacción nueva con su propio ID** (189 a 202 en las filas visibles), separada unos 30 segundos de la anterior.
- Todas conservan el mismo **Original Transaction ID** (1), que identifica la suscripción desde su primera compra.
- La última (202) se compró a las 1:10:40 p. m. y caducó a la 1:11:10 p. m., 30 segundos después. Xcode indica que ya no se renovará (*Subscription will not renew when expired*).
- El producto pertenece al grupo «Vibra Premium», con storefront Perú y precio PEN 16.90, como en `Vibra.storekit`.

## 6. Guía 3.1.1 de App Review

Texto consultado el 2026-12-15, en la versión de las guías actualizada el **16 de octubre de 2026**.

### 6.1 Qué exige

> If you want to unlock features or functionality within your app, (by way of example: subscriptions, in-game currencies, game levels, access to premium content, or unlocking a full version), you must use in-app purchase. Apps may not use their own mechanisms to unlock content or functionality, such as license keys, augmented reality markers, QR codes, cryptocurrencies and cryptocurrency wallets, etc.

Es decir: **el contenido o la funcionalidad digital que se desbloquea dentro de la app se vende con In-App Purchase.** La misma guía pide un mecanismo para restaurar las compras restaurables:

> […] you should make sure you have a restore mechanism for any restorable in-app purchases.

### 6.2 Excepciones relevantes

| Caso | Qué permite |
|---|---|
| Storefront de Estados Unidos (3.1.1(a)) | Botones, enlaces externos y otras llamadas a la acción hacia otros métodos de compra, sin necesitar entitlement |
| Otras regiones concretas (3.1.1(a)) | Enlaces con un *StoreKit External Purchase Link Entitlement* o, donde se permita, un *Music Streaming Services Entitlement*, limitados a ciertos storefronts y plataformas |
| Resto de storefronts (3.1.1(a)) | Prohibido dirigir al usuario a otros métodos de compra desde la app o sus metadatos |
| Apps «reader», que incluyen música (3.1.3(a)) | Dar acceso a contenido o suscripciones adquiridos previamente. Pueden solicitar el *External Link Account Entitlement* para enlazar a su web de gestión de cuenta (no hace falta en EE. UU.) |

Para suscripciones aplica además **3.1.2**: valor continuo, periodo mínimo de siete días, funcionamiento en todos los dispositivos del usuario e información clara de qué se recibe por el precio antes de suscribirse.

### 6.3 Qué significaría para Vibra

Vibra no se va a publicar, así que no pasa por App Review. Si se publicara:

| Requisito | Estado en Vibra |
|---|---|
| Vender suscripción, álbumes y pistas con In-App Purchase | Ya usa StoreKit 2 |
| Mecanismo de restauración | Implementado (`PurchaseService.restorePurchases()`); por verificar a mano |
| Periodo de suscripción de al menos 7 días | Cumplen los planes mensual y anual; la renovación cada 30 s es solo del entorno local |
| Verificación real de compras | **Faltaría**: JWS verificado en servidor, App Store Server API y notificaciones V2 |
| Reembolsos | **Faltaría**: hoy no se gestionan |
| Cancelación coherente con Apple | **Faltaría**: ver la sección 8 |
| Derechos sobre la música | **Faltaría**: el catálogo no tiene licencia para distribuirse (guía 5.2, propiedad intelectual) |

## 7. Dónde está en el código

Fuentes en [`vibra-ios/Packages/Store/Sources/Store/`](../../vibra-ios/Packages/Store/Sources/Store/).

| Concepto | Archivo | Pruebas |
|---|---|---|
| Llamadas a StoreKit 2 y lectura de `VerificationResult` | [`StoreKitGateway.swift`](../../vibra-ios/Packages/Store/Sources/Store/StoreKitGateway.swift) | [`StoreKitSessionTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/StoreKitSessionTests.swift) (desactivadas) |
| Compra, restauración, `Transaction.updates`, reintentos | [`PurchaseService.swift`](../../vibra-ios/Packages/Store/Sources/Store/PurchaseService.swift) | [`PurchaseServiceTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/PurchaseServiceTests.swift) |
| Envío al backend y cuándo llamar a `finish()` | [`TransactionRegistrar.swift`](../../vibra-ios/Packages/Store/Sources/Store/TransactionRegistrar.swift) | [`TransactionRegistrarTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/TransactionRegistrarTests.swift) |
| `Idempotency-Key` persistente | [`IdempotencyLedger.swift`](../../vibra-ios/Packages/Store/Sources/Store/IdempotencyLedger.swift) | [`IdempotencyLedgerTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/IdempotencyLedgerTests.swift) |
| Detección de la renovación desactivada | [`RenewalMonitor.swift`](../../vibra-ios/Packages/Store/Sources/Store/RenewalMonitor.swift) | [`RenewalMonitorTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/RenewalMonitorTests.swift) |
| Derechos compartidos en la app | [`EntitlementsStore.swift`](../../vibra-ios/Packages/Store/Sources/Store/EntitlementsStore.swift) | [`EntitlementsStoreTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/EntitlementsStoreTests.swift) |
| Operaciones de facturación para las pantallas | [`StoreBillingRepository.swift`](../../vibra-ios/Packages/Store/Sources/Store/StoreBillingRepository.swift) | [`StoreBillingRepositoryTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/StoreBillingRepositoryTests.swift) |
| Arranque de la escucha | [`AppEnvironment.swift`](../../vibra-ios/Vibra/AppEnvironment.swift) | |
| Productos, precios y renovación acelerada | [`Vibra.storekit`](../../vibra-ios/Vibra.storekit) | [`StoreKitFileTests`](../../vibra-ios/Packages/Store/Tests/StoreTests/StoreKitFileTests.swift) |

## 8. Limitaciones y por verificar

- El backend confía en el cliente en modo demo; no verifica el JWS.
- **Cancelar desde Vibra avisa al backend pero no detiene la renovación en StoreKit.** Solo el usuario puede desactivarla, desde la hoja de gestión de suscripciones de Apple (`AppStore.showManageSubscriptions(in:)`). El camino inverso sí está cubierto: si la renovación se desactiva en StoreKit, `RenewalMonitor` se lo comunica al backend.
- No se gestionan reembolsos. Una transacción revocada se finaliza en la app y no se envía.
- Las pruebas con `SKTestSession` no corren hasta tener un destino de pruebas con app anfitriona.
- El resto de comprobaciones pendientes está en la tabla 5.5.

## 9. Fuentes

Consultadas el 2026-12-15:

- [In-App Purchase (StoreKit)](https://developer.apple.com/documentation/storekit/in-app-purchase)
- [Choosing a StoreKit API for In-App Purchases](https://developer.apple.com/documentation/storekit/choosing-a-storekit-api-for-in-app-purchases)
- [Original API for In-App Purchase](https://developer.apple.com/documentation/storekit/original-api-for-in-app-purchase)
- [`Transaction`](https://developer.apple.com/documentation/storekit/transaction)
- [`VerificationResult`](https://developer.apple.com/documentation/storekit/verificationresult)
- [`Product.ProductType`](https://developer.apple.com/documentation/storekit/product/producttype)
- [`SKTestSession`](https://developer.apple.com/documentation/storekittest/sktestsession)
- [Setting up StoreKit Testing in Xcode](https://developer.apple.com/documentation/xcode/setting-up-storekit-testing-in-xcode)
- [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) (actualizadas el 16 de octubre de 2026)

Referencias adicionales de Apple, no releídas para este documento (los detalles que dependen de ellas, como nombres de métodos secundarios, conviene contrastarlos si se van a usar en código):

- [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- [App Store Server Notifications](https://developer.apple.com/documentation/appstoreservernotifications)
- [Testing In-App Purchases in Xcode](https://developer.apple.com/documentation/xcode/testing-in-app-purchases-in-xcode)
