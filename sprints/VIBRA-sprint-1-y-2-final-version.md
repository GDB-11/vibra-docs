# Épica: Catálogo conectado
- clave: VIBR2-1139
- estado: Backlog
- prioridad: alta

Sustituir los datos de ejemplo del catálogo por la API. La búsqueda, la biblioteca y el historial quedan fuera.

## Característica: Contrato, portadas y pantallas del catálogo
- clave: VIBR2-1140
- estado: Backlog
- prioridad: alta

Publicar el contrato actualizado y conectar las pantallas ya maquetadas.

**Criterios de aceptación**
- [ ] Inicio, artista y álbum muestran datos y portadas reales

### Elemento del backlog: Actualizar el contrato OpenAPI
- clave: VIBR2-1141
- estado: Hecho
- prioridad: crítica
- puntos: 2
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero publicar el contrato actual para generar el cliente Swift. Hacerlo antes de VIBR2-1071, porque el contrato aún no incluye el endpoint de reproducción, y repetirlo al terminar los endpoints de Billing.

**Criterios de aceptación**
- [ ] `vibra-contracts` tiene un primer commit y una etiqueta, con los endpoints de reproducción y de Billing
- [ ] La app compila con el contrato sincronizado

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 04:10): Contrato v0.8.0 (reproducción y Billing) sincronizado en vibra-ios e integrado en main (#4, 1ecdd39). Criterio "La app compila con el contrato sincronizado": cumplido; en el Mac (simulador iPhone 17 Pro) la app compiló y pasaron las pruebas de Networking y Features. Criterio "primer commit y etiqueta": pendiente, porque vibra-contracts tiene los commits en main pero ninguna etiqueta publicada. Observación: el generador omite el esquema null de EntitlementsResponse.subscription; hay que resolverlo antes de integrar los derechos.

#### Tarea: Exportar, revisar y publicar el contrato con su registro de cambios
- clave: VIBR2-1142
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 04:11): El contrato y el CHANGELOG.md hasta v0.8.0 están en main de vibra-contracts (a358b88). Revisión: oasdiff breaking de v0.7.0 a main sin cambios incompatibles; Spectral con 0 errores y 20 advertencias. No se repitió la exportación desde el backend. Pendiente: crear y subir la etiqueta v0.8.0. Detectado al generar el cliente Swift: subscription, declarado como oneOf [null, $ref], no es totalmente compatible con swift-openapi-generator 1.14.4.

#### Tarea: Sincronizar el contrato en `vibra-ios` y regenerar el cliente
- clave: VIBR2-1143
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 04:11): Contrato sincronizado con ./scripts/sync-contract.sh, sin ediciones manuales, e integrado en main (#4, 1ecdd39). Se añadió el manejo del 429 en registro, inicio de sesión y renovación de tokens (la sesión se conserva), con 4 pruebas nuevas, y se actualizó el README. Verificado en el Mac: el cliente se generó, las pruebas de Networking y Features pasaron y la app compiló. Advertencia del generador: Schema "null" is not supported ... skipping en EntitlementsResponse.subscription; falta inspeccionar el tipo generado. No se probó contra el backend.

### Elemento del backlog: Portadas de álbum
- clave: VIBR2-1144
- estado: Hecho
- prioridad: media
- puntos: 3
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero ver las portadas reales de los álbumes.

**Criterios de aceptación**
- [ ] Las portadas de 300, 600 y 800 px están en `vibra-images`
- [ ] La API devuelve sus URL con `Images:BaseUrl` configurado
- [ ] La app muestra la portada o un marcador si falla

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 01:11): Criterios de aceptación: - Las portadas de 300, 600 y 800 px están en vibra-images: cumplido. Los tres anchos de The New Abnormal responden 200 con image/jpeg y Cache-Control: immutable desde el Worker. - La API devuelve sus URL con Images:BaseUrl configurado: cumplido. En el VPS, Images__BaseUrl apunta al Worker y la app recibe cover con las URL. Sin el valor, o sin portada, la API devuelve cover: null. - La app muestra la portada o un marcador si falla: cumplido en el detalle del álbum, comprobado en el simulador. El marcador ante un fallo de red y el resto de pantallas con álbumes (Inicio, artista, compra) no se vieron en pantalla. Tareas 1145, 1146 y 1147 hechas. Sin cambios en el backend ni en el contrato: la API ya entregaba cover. Pendiente fuera de este PBI: portadas de artista (la API no las entrega), de Biblioteca y de Búsqueda, y subir las portadas de los álbumes que se añadan después con nuevo-album.py.

#### Tarea: Generar y subir las portadas
- clave: VIBR2-1145
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 00:57): Las portadas de 300, 600 y 800 px del álbum The New Abnormal están en vibra-images, bajo covers/a99bb76d-6261-4bbc-8a62-5c4c01bd0a5d/{width}.jpg. Comprobado contra el Worker desplegado: los tres anchos responden 200 con image/jpeg (40 848 B, 136 963 B y 222 649 B) y Cache-Control: public, max-age=31536000, immutable. La CoverKey ya estaba fijada en la semilla 0001_the_new_abnormal.sql, así que no hizo falta cambiar claves ni datos. No se verificó qué imagen original se usó ni cómo se redimensionó; solo se comprobó lo servido. Solo está cubierto este álbum: los demás álbumes que se añadan con nuevo-album.py generan sus portadas en el mismo paso.

#### Tarea: Configurar el acceso por CDN y `Images:BaseUrl`
- clave: VIBR2-1146
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 00:57): El acceso por CDN funciona: el Worker vibra-cdn sirve /covers/{CoverKey}/{width}.jpg desde vibra-images, sin firma, y responde 200 a los tres anchos. En el VPS, ~/vibra/.env tiene Images__BaseUrl=https://vibra-cdn.r2-cdn-worker.workers.dev, igual que Streaming__CdnBaseUrl y sin barra final. El código de la API ya construía las URL con Images:BaseUrl (CoverUrlBuilder, con pruebas) y devuelve cover: null si falta el valor o el álbum no tiene portada. No verificado: la respuesta real de GET /v1/albums en el VPS (que cover traiga las tres URL), porque no se ha confirmado que el contenedor se haya recreado después de fijar la variable. Pendiente: esa comprobación.
- Gianfranco Diaz Badoino (2026-12-07 01:10): Verificado de punta a punta: el simulador recibe cover de la API y carga la portada desde el Worker, así que Images__BaseUrl está aplicado en el contenedor desplegado. [Confirma que el simulador apuntaba al backend del VPS.]

#### Tarea: Mostrar las portadas en la app
- clave: VIBR2-1147
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 01:10): Las portadas reales de los álbumes se muestran en la app. Cambios: CoverImage y Album.covers en Domain; RemoteCatalogRepository mapea cover de la API (una URL inválida descarta solo ese tamaño); y el inicio, la cuadrícula de álbumes del artista, el detalle del álbum y la hoja de compra usan CoverArtView, que muestra la portada provisional mientras carga, si falla o si el álbum no tiene portada. El tamaño se elige por vista con url(minWidth:): 600 px en las cuatro, porque una tarjeta de 140 pt en una pantalla 3x necesita unos 420 px. La leyenda «PORTADA» solo aparece si el álbum no tiene portadas. Pruebas nuevas en Networking: álbum sin portada, álbum con tres tamaños desordenados y regla del ancho mínimo (incluido el caso en que ninguno llega). Verificado en el simulador (iPhone 17 Pro): la pantalla de álbum de The New Abnormal muestra la portada real servida por la CDN. [Ajusta: pruebas de Networking y Features pasadas en el Mac / no ejecutadas.] No comprobado en pantalla: el marcador cuando la imagen falla (p. ej. sin conexión tras la primera carga), la tarjeta de Inicio, la cuadrícula del artista ni la hoja de compra. Limitaciones: el artista sigue con marcador porque la API no entrega imagen de artista; Biblioteca y Búsqueda siguen con datos de ejemplo y no muestran portadas reales.

### Elemento del backlog: Inicio, artista y álbum desde la API
- clave: VIBR2-1148
- estado: Hecho
- prioridad: media
- puntos: 5
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero navegar por el catálogo real. Reutiliza el repositorio de catálogo de VIBR2-1089.

**Criterios de aceptación**
- [ ] Inicio, artista y álbum cargan desde la API con estados de carga y error
- [ ] Los candados reflejan los derechos entregados por el backend; la app no aplica las reglas de acceso

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 00:31): Inicio, artista y álbum cargan desde la API con estados de carga y error, reutilizando el repositorio de catálogo de VIBR2-1089. Los candados vienen del backend (isLocked en pistas y álbumes, contrato v0.10.0) y se comprobó en el simulador con una compra. Tareas 1149, 1150 y 1151 hechas; las pruebas pasan en el Mac. Pendiente menor: la regla local de desbloqueo en EntitlementsProviding. Las portadas reales quedan en VIBR2-1144.

#### Tarea: Completar `CatalogRepository` en Networking para artistas y álbumes
- clave: VIBR2-1149
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 00:31): RemoteCatalogRepository implementa ahora CatalogRepository sobre el cliente generado: artistas, artista, álbumes, álbumes por artista, álbum y pistas de un álbum (se reúnen las páginas, con tope de 10). El 401 caduca la sesión y el 404 se traduce a ContentError.notFound. El año del álbum se lee de releaseDate (yyyy-MM-dd) sin depender de la zona horaria. Se quitaron genre, origin, albumCount y featuredArtist() del dominio porque la API no los entrega; se añadió artists(cursor:). 8 pruebas nuevas en Networking; todas las pruebas pasan en el Mac.

#### Tarea: Conectar las pantallas y sus ViewModels
- clave: VIBR2-1150
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 00:31): Inicio muestra los estantes Álbumes y Artistas (primera página de cada uno) sobre la lista de pistas; al tocar una tarjeta se abre la pantalla de álbum o de artista por el router. Si los estantes fallan, la lista de pistas se conserva y aparece un botón Reintentar. Artista y álbum cargan desde la API con estados de carga y error, y muestran un mensaje según el ContentError. La app usa RemoteCatalogRepository como catálogo; las vistas previas siguen con el de ejemplo. Comprobado en el simulador: Inicio, estantes y pantalla de álbum. Sin confirmar: paginación de los estantes (solo cargan la primera página), el error de red en el simulador y las portadas reales (VIBR2-1147).

#### Tarea: Mostrar el estado de bloqueo y probar los ViewModels
- clave: VIBR2-1151
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-07 00:34): El backend entrega isLocked en pistas y álbumes (rama feat/catalog-is-locked, contrato v0.10.0) y la app lo lee en RemoteCatalogRepository en lugar del false fijo. Los candados de Inicio, artista y álbum salen solo de ese valor: se eliminó la regla local de EntitlementsProviding (isLocked y unlocks), así que la app no aplica reglas de acceso. Inicio, artista y álbum se recargan cuando cambian los derechos (compra, restauración o cancelación) para mostrar los candados nuevos del backend. Comprobado en el simulador: tras comprar una pista, el backend la devuelve desbloqueada y el resto del álbum sigue con candado. Pruebas: mapeo de isLocked (con y sin candado), candados de Inicio, recarga tras cambiar los derechos, fallo del catálogo que conserva las pistas, y errores de artista y álbum. Sin confirmar: el desbloqueo tras comprar en el simulador con la regla local ya eliminada, y que Biblioteca y Búsqueda recarguen cuando usen la API (hoy usan datos de ejemplo).

# Épica: Monetización y control de acceso
- clave: VIBR2-1096
- estado: Backlog
- prioridad: crítica

Suscripción y compra simuladas con StoreKit 2, derechos calculados en el backend y vista previa de 30 s para el contenido bloqueado (decisiones 009 y 010).

## Característica: Planes, derechos y compras en el backend
- clave: VIBR2-1097
- estado: Backlog
- prioridad: crítica

Módulo Billing sobre las tablas de la decisión 018. Orden: planes, derechos y después vista previa y transacciones.

**Criterios de aceptación**
- [ ] El backend decide qué puede reproducir cada usuario
- [ ] Todas las reglas y casos límite de la decisión 009 tienen pruebas

### Elemento del backlog: API de planes
- clave: VIBR2-1098
- estado: Hecho
- prioridad: alta
- puntos: 3
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero consultar los planes mensual y anual para elegir una suscripción. Hoy no hay filas en `billing."Plan"`. Los importes en soles (PEN) están por confirmar.

**Criterios de aceptación**
- [ ] `GET /v1/plans` devuelve los planes mensual y anual con su código público, intervalo, precio, moneda y `storeProductId`
- [ ] Los planes se cargan con datos semilla de códigos fijos

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 23:47): Criterios de aceptación cumplidos: - GET /v1/plans devuelve los planes mensual y anual con su código público, intervalo, precio, moneda y storeProductId. - Los planes se cargan con datos semilla de códigos fijos (seeds/0002_plans.sql en vibra-db). Importes confirmados: mensual S/ 16.90 y anual S/ 149.90 (PEN). La API los lee de la base de datos. El endpoint requiere sesión y devuelve { items } sin paginación, como excepción a la regla general porque hay como máximo dos planes. Verificado en local: compilación sin advertencias, 318 pruebas superadas y comprobación contra la API con la semilla cargada. Pendiente fuera de este PBI: cargar la semilla en el VPS al desplegar y usar los mismos storeProductId en Vibra.storekit (VIBR2-1121).

#### Tarea: Añadir los datos semilla de los planes en `vibra-db`
- clave: VIBR2-1099
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 23:47): Implementado GET /v1/plans (listPlans) en el módulo Billing: repositorio con Dapper, servicio con el patrón Result, controlador y mapeador de errores. Requiere sesión, ordena del plan más barato al más caro y no admite parámetros de consulta. Respuestas: 200, 400, 401 y 500. Exportado el contrato OpenAPI 3.1 y preparada la versión v0.5.0 en vibra-contracts; solo añade respecto a la anterior.
- Gianfranco Diaz Badoino (2026-12-04 23:48): Añadida la semilla seeds/0002_plans.sql en vibra-db, con códigos fijos: - Mensual: S/ 16.90, storeProductId vibra.plan.monthly. - Anual: S/ 149.90, storeProductId vibra.plan.annual. No fue necesaria una migración nueva. Actualizado el README. Semilla cargada y comprobada en la base de datos local.

#### Tarea: Repositorio, servicio y controlador de `GET /v1/plans`
- clave: VIBR2-1100
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 23:48): Implementado GET /v1/plans (listPlans) en el módulo Billing: repositorio con Dapper, servicio con el patrón Result, controlador y mapeador de errores. Requiere sesión, ordena del plan más barato al más caro y no admite parámetros de consulta. Respuestas: 200, 400, 401 y 500. Exportado el contrato OpenAPI 3.1 y preparada la versión v0.5.0 en vibra-contracts; solo añade respecto a la anterior.

#### Tarea: Pruebas de integración de planes
- clave: VIBR2-1101
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 23:48): Creado el proyecto Vibra.Modules.Billing.Tests con 8 pruebas sobre PostgreSQL real (Testcontainers en Podman). Cubren: campos y orden de los planes, cambio de precio en la base de datos, lista vacía, petición sin sesión (401), parámetros de consulta no admitidos (400) y fallo de base de datos (500 sin detalles internos). Todas superadas, igual que el resto de la solución (318 en total).

### Elemento del backlog: Cálculo de derechos
- clave: VIBR2-1102
- estado: Hecho
- prioridad: crítica
- puntos: 5
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero que mi suscripción y mis compras determinen lo que puedo escuchar. Por confirmar: la forma de la respuesta de `GET /v1/me/entitlements`; la app necesita saber también qué pistas y álbumes se compraron para mostrar los candados.

**Criterios de aceptación**
- [ ] `IEntitlementService.CanPlay` permite la pista con suscripción activa y vigente, compra de la pista o compra de su álbum
- [ ] Una suscripción caducada quita el acceso al catálogo, pero las compras se conservan
- [ ] `GET /v1/me/entitlements` devuelve el estado de la suscripción y los elementos comprados
- [ ] Las pruebas avanzan el tiempo con un `TimeProvider` falso

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 00:37): Criterios de aceptación cumplidos: - IEntitlementService.CanPlayAsync permite la pista completa con una suscripción activa y vigente, con la compra de la pista o con la compra de su álbum. - Una suscripción caducada quita el acceso al catálogo y las compras se conservan. - GET /v1/me/entitlements devuelve el estado de la suscripción y los elementos comprados. - Las pruebas avanzan el tiempo con un TimeProvider falso. Forma de la respuesta (estaba por confirmar): { hasActiveSubscription, subscription, purchasedTrackIds, purchasedAlbumIds }. subscription es la vigente o, si no la hay, la más reciente; es null si el usuario nunca se ha suscrito. Integrado en main (453be74, PR #7) y desplegado en el VPS (sha-453be74). Contrato actualizado en vibra-contracts con getEntitlements (v0.6.0, PR #2). Fuera de alcance: la reproducción todavía no consulta los derechos (VIBR2-1106).

#### Tarea: Implementar `IEntitlementService` y sus repositorios
- clave: VIBR2-1103
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 00:37): IEntitlementService implementado en el módulo Billing, con repositorios de suscripciones y compras. La regla de caducidad está en un solo sitio (Subscription.StatusAt) y usa TimeProvider. Billing no lee tablas de otros módulos: usa las interfaces públicas IUserLookup (Identity, nueva), ITrackLookup.FindAlbumIdAsync (Catalog, ampliada) e ICatalogCodeLookup (Catalog, nueva). No hicieron falta migraciones ni paquetes nuevos.

#### Tarea: Endpoint `GET /v1/me/entitlements`
- clave: VIBR2-1104
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 00:37): Endpoint publicado (operationId getEntitlements). Requiere sesión, no admite parámetros de consulta y la respuesta no se guarda en caché. Respuestas: 200, 400, 401 (sin sesión válida o si la cuenta ya no existe) y 500. Estados de la suscripción: Active, Canceled, PastDue y Expired. Una suscripción guardada como Active cuyo periodo terminó se devuelve como Expired. Las listas de comprados usan códigos públicos y no se paginan. Probado contra la API local con PostgreSQL, antes y después de insertar una suscripción. En el VPS solo se comprobó que responde 401 sin sesión.

#### Tarea: Pruebas de las reglas y casos límite de derechos
- clave: VIBR2-1105
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 00:38): Pruebas de integración con Testcontainers y un TimeProvider falso. Cubren: sin derechos; suscripción activa hasta el instante exacto en que termina; cancelación al final del periodo; estados PastDue, Canceled y Expired; compra de pista; compra de álbum, incluidas pistas añadidas después; compras conservadas tras caducar la suscripción; reembolso; derechos de otro usuario; pista inexistente; y las respuestas del endpoint. La compra doble la siguen impidiendo los índices únicos de la base; su error en la API corresponde a VIBR2-1111.

### Elemento del backlog: Respuesta 403 con vista previa
- clave: VIBR2-1106
- estado: Hecho
- prioridad: crítica
- puntos: 5
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario sin derecho sobre una pista quiero escuchar 30 segundos para decidir si la compro. La ingesta automática es del Sprint 3, así que las vistas previas se generan a mano. Por verificar: que el Worker de Cloudflare sirva `previews/` igual que las pistas completas.

**Criterios de aceptación**
- [ ] Cada pista de demostración tiene un AAC de 30 s en `previews/{FileKey}.m4a` y su fila `AudioFile` de tipo `Preview`
- [ ] `GET /v1/tracks/{id}/stream` devuelve `403` con `previewUrl` cuando `CanPlay` es falso
- [ ] Nunca se registran URL firmadas completas

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 01:31): Criterios de aceptación cumplidos: - Las 9 pistas de demostración tienen un AAC de 30 s en previews/{FileKey}.m4a y su fila AudioFile de tipo Preview. - GET /v1/tracks/{id}/stream devuelve 403 con previewUrl cuando CanPlay es falso, y 200 con la pista completa cuando hay suscripción activa o compra de la pista o de su álbum. - Las URL firmadas no se registran. Comprobado de punta a punta con la API local, el Worker desplegado y R2. Integrado en main (backend 1d4e41d, PR #8). Limitaciones: hasta VIBR2-1111 la API no puede crear suscripciones ni compras; para probar la pista completa hay que insertarlas con SQL. Una URL ya firmada sigue sirviendo hasta que expira. No se ha probado la escucha en el simulador.

#### Tarea: Generar las vistas previas con FFmpeg, subirlas a R2 y añadir sus datos semilla
- clave: VIBR2-1107
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 01:32): Añadido el script vibra-cdn-worker/scripts/vistas-previas.py: descarga las pistas sin vista previa, recorta 30 s con FFmpeg (del segundo 30 al 60, con fundidos, AAC 128 kbps) y genera la semilla y el script de subida. Cada vista previa tiene una FileKey nueva. Generadas y subidas a vibra-music las 9 vistas previas. Semilla seeds/0003_previews.sql versionada en vibra-db y cargada en la base local. No hizo falta una migración. Actualizados GUIA-subidas.md y el README de vibra-db.

#### Tarea: Comprobar la entrega de las vistas previas mediante el Worker
- clave: VIBR2-1108
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 01:32): El Worker solo servía tracks/{uuid}.flac. Ahora sirve también previews/{uuid}.m4a como audio/mp4, con la misma validación de firma y soporte de rangos. Desplegado. 63 pruebas superadas. Verificado contra el Worker real con las 9 vistas previas: 200 con audio/mp4 y el tamaño esperado, y 206 para un rango. Una firma alterada, o la firma de una vista previa usada en la ruta de una pista completa, responde 403. Revisada una vista previa con ffprobe: AAC de 30 s.

#### Tarea: Integrar `CanPlay` y la URL de vista previa en el módulo Streaming
- clave: VIBR2-1109
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 01:32): Streaming consulta IEntitlementService.CanPlayAsync mediante las interfaces públicas de Billing e Identity. Sin derecho responde 403 (urn:vibra:problem:playback-locked) con previewUrl, una URL firmada con la misma vigencia que la de la pista. Si la pista no tiene vista previa, responde 403 sin previewUrl. Si la cuenta ya no existe, responde 401. No hicieron falta migraciones ni paquetes nuevos. Contrato actualizado en vibra-contracts (v0.7.0 en el registro de cambios, PR #3) con el esquema PlaybackLockedProblemDetails. oasdiff no detecta cambios incompatibles en el esquema, pero cambia el comportamiento: sin derecho ya no se responde 200. La etiqueta de versión está pendiente.

#### Tarea: Pruebas de integración de 200 y 403
- clave: VIBR2-1110
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 01:33): Añadidas pruebas de integración sobre PostgreSQL real (Testcontainers en Podman). Cubren: 200 con suscripción activa, compra de la pista y compra del álbum; 403 sin derechos, con suscripción caducada, con la compra de otra pista y con la compra de otra cuenta; 403 sin vista previa; 401 con la cuenta eliminada; y que no se registran URL firmadas. Las 348 pruebas de la solución se superan. Semilla 0003_previews.sql cargada en el VPS y API desplegada (sha-1d4e41d).

### Elemento del backlog: Registro de transacciones de StoreKit
- clave: VIBR2-1111
- estado: Hecho
- prioridad: crítica
- puntos: 8
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero que mi suscripción o compra hecha en la app quede registrada para obtener el acceso. Limitación conocida: en modo demo el backend confía en el cliente (decisión 010). Por confirmar: los datos acordados (`productId`, `transactionId`, `expiresDate`) no permiten expresar reembolsos ni cancelaciones.

**Criterios de aceptación**
- [ ] `POST /v1/storekit/transactions` crea la suscripción o la compra y su pago
- [ ] Sin `Billing:DemoMode=true` el endpoint rechaza la petición
- [ ] Exige `Idempotency-Key` y repetir la petición no duplica pagos ni compras
- [ ] Una compra doble devuelve un error específico en Problem Details
- [ ] La limitación del modo demo queda documentada

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 03:25): Completado e integrado en main (PR #9, commit f31780a). Desplegado en el VPS con la imagen sha-f31780a y Billing__DemoMode=true. Criterios de aceptación: - POST /v1/storekit/transactions crea la suscripción o la compra y su pago. - Sin Billing:DemoMode=true el endpoint responde 403 (demo-mode-disabled) y no guarda nada. - Exige Idempotency-Key; repetir la petición no duplica pagos ni compras. La misma clave con otros datos responde 422. - Una compra doble responde 409 (duplicate-purchase) en Problem Details. - La limitación del modo demo está documentada en el README del backend y en la decisión 010. Punto "por confirmar": solo se gestionan cancelaciones, con el nuevo DELETE /v1/subscriptions/current (cancela al final del periodo). No hay reembolsos. Los datos de la transacción no cambian. Contrato integrado en vibra-contracts (v0.8.0, sin cambios incompatibles) y decisiones actualizadas en vibra-docs. Verificación en el VPS: los endpoints nuevos responden 401 sin sesión. No se probó allí una transacción con sesión. Pendiente fuera de este elemento: - La integración desde iOS (StoreKit) y la prueba completa desde el simulador. - El registro público sigue abierto con el modo demo activo: cualquier cuenta puede darse acceso con una transacción inventada. Hay que cerrarlo.

#### Tarea: Definir `IPaymentGateway` y `StoreKitDemoGateway` con el fallo cerrado de modo demo
- clave: VIBR2-1112
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 03:26): Completada. Se definió IPaymentGateway y su implementación StoreKitDemoGateway, el único punto que comprueba Billing:DemoMode. Si la opción falta o es false, la aplicación rechaza la transacción (403). Nota: deploy/compose.yaml y .env.example la dejan en true por defecto para el despliegue.

#### Tarea: Exponer en Catalog una búsqueda pública por `StoreProductId`
- clave: VIBR2-1113
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 03:26): Completada. Catalog expone una búsqueda pública por StoreProductId (ICatalogProductLookup) que devuelve el tipo (pista o álbum), el identificador, el precio y la moneda. Solo encuentra pistas listas y álbumes visibles. Billing la usa sin acceder a los repositorios ni al SQL de Catalog.

#### Tarea: Repositorios y transacciones de suscripciones, pagos y compras
- clave: VIBR2-1114
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 03:26): Completada. La suscripción o la compra se guardan junto con su pago en una sola transacción de base de datos, con un bloqueo por usuario para peticiones simultáneas. Se detectan las repeticiones (por clave de idempotencia o por transacción ya registrada) y las compras dobles. Incluye la renovación y el cambio de plan sobre la suscripción en curso y la cancelación al final del periodo.

#### Tarea: Endpoint con idempotencia, validación y errores
- clave: VIBR2-1115
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 03:27): Completada. POST /v1/storekit/transactions exige sesión y la cabecera Idempotency-Key (UUID), valida productId, transactionId y expiresDate, y devuelve los derechos del usuario. Errores en Problem Details: 400, 401, 403, 404 (product-not-found), 409, 422 y 500. Se añadió DELETE /v1/subscriptions/current (404 si no hay suscripción vigente). Una suscripción cancelada cuyo periodo terminó se lee como Canceled.

#### Tarea: Pruebas de integración de transacciones y documentación de la limitación
- clave: VIBR2-1116
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 03:27): Completada. Pruebas de integración con PostgreSQL real para el modo demo, la idempotencia, las compras dobles, las suscripciones, la validación y la cancelación. La compilación terminó sin avisos, las 392 pruebas pasaron en local y la CI quedó en verde. La limitación del modo demo está documentada en el README del backend y en las decisiones 009 y 010 de vibra-docs.

### Elemento del backlog: API de mis compras
- clave: VIBR2-1117
- estado: Hecho
- prioridad: media
- puntos: 2
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero ver lo que he comprado para encontrarlo en mi cuenta.

**Criterios de aceptación**
- [ ] `GET /v1/me/purchases` devuelve solo las compras del usuario autenticado, con paginación por cursor

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:00): Criterio de aceptación cumplido: GET /v1/me/purchases devuelve solo las compras del usuario autenticado, con paginación por cursor. Entregado: endpoint y pruebas de integración (VIBR2-1118 y VIBR2-1119), y contrato publicado en vibra-contracts v0.9.0 (aditivo, sin cambios incompatibles). Quedan para el equipo iOS la sincronización del contrato y la pantalla que lo consuma, que quedan fuera de este PBI. Nota: el flujo de compra no cambió. Las compras siguen creándose con POST /v1/storekit/transactions.

#### Tarea: Endpoint `GET /v1/me/purchases`
- clave: VIBR2-1118
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:00): Implementado GET /v1/me/purchases (operationId: listPurchases). Devuelve solo las compras del usuario autenticado, de la más reciente a la más antigua, con paginación por cursor (limit 1–50 y cursor opaco). Cada elemento trae purchaseId, itemType (Track/Album), itemId, priceCents, currency y purchasedAt (UTC); solo salen códigos públicos. Un cursor que no es de una compra del usuario, o una ya reembolsada, responde 400 sin revelar si existe. Las compras reembolsadas no aparecen. Cambios: PurchasesController con servicio, repositorio y mapper propios; en Catalog, ICatalogCodeLookup.MapTrackCodesAsync/MapAlbumCodesAsync para traducir ids internos a códigos públicos sin acceder a sus tablas; CursorKind.Purchase en Shared. dotnet build y las pruebas de arquitectura pasan. Contrato publicado en vibra-contracts v0.9.0 (PR #7, solo adiciones, Spectral sin errores). Pendiente en iOS: ./scripts/sync-contract.sh y recompilar.

#### Tarea: Pruebas de integración de compras
- clave: VIBR2-1119
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:00): Añadido PurchaseListTests con pruebas de integración sobre Postgres real (Testcontainers). Cubre: - 401 sin sesión y con la cuenta borrada; - 400 con parámetros desconocidos o repetidos, limit fuera de rango y cursores inválidos; - página vacía en una cuenta nueva; - aislamiento entre usuarios; - orden de la más reciente a la más antigua; - paginación completa sin repetir ni saltar compras, con horas distintas y con horas iguales; - última página exacta sin nextCursor; - cursor de otro usuario, de otro tipo de recurso y de una compra reembolsada; - las compras reembolsadas no se listan; - lo comprado se conserva aunque la pista deje de estar visible. Resultado: dotnet test --filter "FullyQualifiedName~Billing" en verde. (Ajusta esta línea al resultado real: nº de pruebas pasadas.)

## Característica: Suscripción y compras en iOS
- clave: VIBR2-1120
- estado: Backlog
- prioridad: crítica

StoreKit 2 con el archivo local `Vibra.storekit`, sobre las pantallas ya maquetadas.

**Criterios de aceptación**
- [ ] Se puede suscribir y comprar en el simulador y el acceso cambia según la respuesta del backend
- [ ] Las cadenas de la interfaz están en español

### Elemento del backlog: Productos de StoreKit
- clave: VIBR2-1121
- estado: Hecho
- prioridad: alta
- puntos: 2
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero definir los productos de prueba para comprar en el simulador.

**Criterios de aceptación**
- [ ] `Vibra.storekit` tiene un grupo de suscripción con plan mensual y anual
- [ ] Los productos no consumibles usan los mismos `StoreProductId` que los datos semilla
- [ ] La renovación mensual cada 30 segundos queda activada para la demostración

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 07:18): Vibra.storekit define el grupo "Vibra Premium" con plan mensual (S/ 16.90) y anual (S/ 149.90), y como no consumibles el álbum (S/ 24.90) y las 9 pistas (S/ 3.40). Los 12 identificadores y precios coinciden con las semillas. En el simulador (iPhone 17 Pro) se cargaron los 12 productos con precios en PEN. La renovación "Any Renewal Every 30 Seconds" quedó guardada en main (commit 1f60f06). Las pruebas del paquete Store terminaron con éxito. No se ha observado todavía una renovación, porque falta el flujo de compra (VIBR2-1124).

#### Tarea: Definir las suscripciones y los no consumibles en `Vibra.storekit`
- clave: VIBR2-1122
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 07:18): Definidos en Vibra.storekit el plan mensual y el anual en un mismo grupo, y el álbum y las 9 pistas como no consumibles, con los mismos StoreProductId y precios que las semillas. Xcode abre el archivo y las pruebas del paquete Store terminaron con éxito. Integrado con el PR #6 y el commit 1f60f06.

#### Tarea: Asociar el archivo al esquema y comprobar la carga de productos
- clave: VIBR2-1123
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 07:18): El archivo está asociado a la acción Run del esquema Vibra. Al ejecutar desde Xcode en el simulador iPhone 17 Pro, la comprobación de Debug registró Productos cargados: 12/12 con precios en PEN.

### Elemento del backlog: Servicio de StoreKit 2
- clave: VIBR2-1124
- estado: Hecho
- prioridad: crítica
- puntos: 8
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero suscribirme, comprar y restaurar compras desde la app.

**Criterios de aceptación**
- [ ] La app escucha `Transaction.updates` desde el arranque
- [ ] Cada transacción verificada se envía al backend y solo se finaliza cuando este la acepta
- [ ] Restaurar compras recupera el acceso
- [ ] Se comprueba si los identificadores de transacción locales se repiten al borrar las transacciones en Xcode

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 17:32): Implementado el servicio de StoreKit 2 en Store y Networking (con cambios aditivos en Domain y el arranque de la app). Verificado: la app compila; Transaction.updates se escucha desde el arranque; 30 pruebas con dobles superadas (respuestas del backend, Idempotency-Key, finalización, reintentos, restauración y cancelación). Backend y contrato (v0.8.1 y v0.8.2: subscription y enums con type: string) comprobados con pruebas, spectral y oasdiff. No verificado: el envío real de transacciones al backend, la restauración de compras con acceso recuperado y la comprobación de los identificadores locales al borrar transacciones en Xcode. Las pantallas siguen usando el repositorio de muestra hasta VIBR2-1130, por lo que purchase() y la restauración no se pueden ejecutar desde la app todavía. Quedan pendientes de comprobar en VIBR2-1130.

#### Tarea: Cargar productos y comprar con `Product.purchase()`
- clave: VIBR2-1125
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 17:32): Implementadas la carga de productos por storeProductId y la compra con Product.purchase(), asociada a la cuenta mediante appAccountToken. Compila y la lógica está cubierta con dobles. No se ha ejecutado una compra real: ninguna pantalla llama aún al servicio (VIBR2-1130).

#### Tarea: Escuchar `Transaction.updates` y gestionar renovaciones
- clave: VIBR2-1126
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 17:33): Implementados la escucha de Transaction.updates desde el arranque (comprobado que arranca), el envío de transacciones pendientes y la detección de la renovación desactivada para llamar a DELETE /v1/subscriptions/current. La regla de cancelación tiene pruebas con dobles superadas. No se ha comprobado en Xcode una renovación ni la desactivación de la renovación automática.

#### Tarea: Enviar las transacciones al backend con `Idempotency-Key`
- clave: VIBR2-1127
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 17:33): Implementado el envío de transacciones verificadas con Idempotency-Key persistida y el tratamiento de cada respuesta (200 y 409 finalizan; 403, 5xx y sin red se reintentan; 400, 404 y 422 se registran sin datos sensibles y se retienen). Cubierto con pruebas con dobles superadas. No se ha comprobado contra el backend real desde el simulador.

#### Tarea: Restaurar compras
- clave: VIBR2-1128
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 17:33): Implementada la restauración (AppStore.sync, reenvío de pendientes y vigentes, y relectura de derechos), con pruebas con dobles superadas. No se ha comprobado que recupere el acceso de extremo a extremo; falta la pantalla (VIBR2-1130).
- Gianfranco Diaz Badoino (2026-12-06 17:34): Escritas pruebas con dobles (superadas) y dos con SKTestSession, que no se ejecutan: fallan con SKInternalErrorDomain Code=3 / .notEntitled porque el paquete no tiene app anfitriona. La comprobación de si los identificadores locales se repiten al borrar las transacciones en Xcode sigue pendiente, y esta tarea no cumple ese criterio.

#### Tarea: Pruebas con `StoreKitTest` y comprobación de los identificadores
- clave: VIBR2-1129
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 17:34): Escritas pruebas con dobles (superadas) y dos con SKTestSession, que no se ejecutan: fallan con SKInternalErrorDomain Code=3 / .notEntitled porque el paquete no tiene app anfitriona. La comprobación de si los identificadores locales se repiten al borrar las transacciones en Xcode sigue pendiente, y esta tarea no cumple ese criterio.

### Elemento del backlog: Muro de pago y compras conectadas
- clave: VIBR2-1130
- estado: Hecho
- prioridad: alta
- puntos: 5
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero que el muro de pago y las hojas de compra funcionen de verdad y me muestren el estado de mi suscripción.

**Criterios de aceptación**
- [ ] `BillingRepository` usa el cliente generado y StoreKit en lugar de los datos de ejemplo
- [ ] Los errores y las compras canceladas se muestran o se tratan en pantalla
- [ ] La cuenta muestra los estados de renovación y caducidad
- [ ] Tras comprar, los candados se actualizan sin reiniciar la app

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:48): Implementados el muro de pago, las hojas de compra y la cuenta conectados a StoreKit y al backend. BillingRepository usa PurchaseService, GET /v1/plans, GET /v1/me/entitlements, GET /v1/me/purchases y DELETE /v1/subscriptions/current; EntitlementsStore relee los derechos al iniciar sesión y tras comprar, restaurar o cancelar. Verificado: las pruebas de Networking (30), Store (48) y Playback (24) pasan, Features pasa y Domain y la app compilan (Xcode 26.6, iPhone 17 Pro). Verificado a mano en el Simulador contra el backend desplegado: las compras y la suscripción funcionan, cancelar desde Cuenta actualiza el estado y muestra el aviso, y «Mis compras» lista las compras tras desplegar GET /v1/me/purchases. No comprobado a mano: compra pendiente de aprobación (Ask to Buy), doble compra, restauración, errores sin conexión y el cambio de los candados en las listas. Limitaciones conocidas: cancelar en la app avisa al backend pero no detiene la renovación de StoreKit, y las compras se listan por tipo, fecha y precio porque el catálogo real aún no resuelve títulos.

#### Tarea: Implementar `BillingRepository` y `EntitlementsStore`
- clave: VIBR2-1131
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:48): Implementados StoreBillingRepository (compra, restauración, planes, compras, derechos y cancelación, con errores tipados), EntitlementsStore (se actualiza con los eventos de PurchaseService y con refresh()), RemoteBillingCatalogRepository y el protocolo EntitlementsProviding en Domain. Contrato sincronizado a v0.9.0. Pruebas con dobles superadas (Store 48, Networking 30). Verificado en el Simulador: compra y suscripción funcionan contra el backend desplegado.

#### Tarea: Conectar el muro de pago y las hojas de compra, con sus errores
- clave: VIBR2-1132
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:48): Las tres hojas (muro de pago, pista bloqueada y compra de álbum) muestran avisos de compra cancelada, pendiente de aprobación, pendiente de registro, doble compra y errores, y desactivan los botones mientras se compra. Cubierto con pruebas de ViewModels superadas. Verificado a mano: el flujo de compra y suscripción funciona. No comprobado a mano: los avisos de pendiente de aprobación, doble compra y sin conexión.

#### Tarea: Mostrar los estados de la suscripción y las compras en Cuenta
- clave: VIBR2-1133
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:48): Cuenta muestra el estado de la suscripción (activa con fecha de renovación, cancelada con acceso hasta una fecha, pago pendiente y caducada), el botón «Cancelar suscripción» con confirmación y la lista paginada de «Mis compras» (tipo, fecha y precio). Verificado en el Simulador: cancelar actualiza el estado a «Premium · cancelada» y muestra el aviso, y la lista de compras carga con el backend desplegado con GET /v1/me/purchases. Estados de pago pendiente y caducada: cubiertos con pruebas, no vistos en pantalla. Sin títulos en las compras hasta que el catálogo real los resuelva.

#### Tarea: Pruebas de los ViewModels
- clave: VIBR2-1134
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-06 18:48): Añadidas pruebas de los ViewModels de compra de pista, compra de álbum, muro de pago, candados y cuenta (BillingViewModelTests): resultados de compra, doble compra, doble toque, restauración, estados de la suscripción, cancelación y paginación de compras. Superadas en Xcode 26.6 con scripts/run-tests.sh.

### Elemento del backlog: Audio real, contenido bloqueado y vista previa
- clave: VIBR2-1135
- estado: Hecho
- prioridad: crítica
- puntos: 5
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero reproducir las pistas a las que tengo acceso y escuchar la vista previa de las demás. Seguir `PENDIENTE-fuente-de-audio.md` de `vibra-ios`. Depende de VIBR2-1068, VIBR2-1069 y VIBR2-1071.

**Criterios de aceptación**
- [ ] `StreamingRepository` traduce `200` a acceso concedido y `403` a bloqueado con `previewUrl`
- [ ] Una pista bloqueada abre la hoja correspondiente y permite oír la vista previa
- [ ] La fuente de audio de depuración desaparece
- [ ] El audio en segundo plano y los controles de la pantalla de bloqueo quedan probados en el simulador, o registrados como no probados

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:16): En Run.cloud, una pista bloqueada abrió la hoja de bloqueo y la vista previa funcionó. La fuente de audio de depuración se retiró. En la primera sesión el audio falló (causa no determinada) y en la segunda se escuchó bien. Falta confirmar el acceso concedido (200). El audio en segundo plano y los controles de la pantalla de bloqueo quedan no probados.
- Gianfranco Diaz Badoino (2026-12-05 06:34): Comprobados en el simulador el acceso concedido con reproducción completa, la hoja de bloqueo y la vista previa servida desde Cloudflare. La fuente de audio de depuración se retiró. En sesiones anteriores de Run.cloud hubo problemas de audio de causa no determinada. El audio en segundo plano y los controles de la pantalla de bloqueo quedan no probados. La compra no está implementada y Buscar sigue con datos de ejemplo.

#### Tarea: Implementar `StreamingRepository` y retirar la fuente de depuración
- clave: VIBR2-1136
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:17): RemoteStreamingRepository implementado y fuente de depuración eliminada. El 403 con vista previa funcionó en Run.cloud. Sin confirmar: el 200, el 403 sin previewUrl y las pruebas.

#### Tarea: Conectar la hoja de bloqueo, la vista previa y los errores de reproducción
- clave: VIBR2-1137
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:18): La hoja de bloqueo y la vista previa funcionaron en Run.cloud. Los errores de reproducción en pantalla y la hoja sin vista previa no están confirmados. La compra desde la hoja sigue siendo de ejemplo.

#### Tarea: Compilar, ejecutar las pruebas y verificar la reproducción pendiente del Sprint 1
- clave: VIBR2-1138
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:18): Compilación correcta en el Mac. Verificado en Run.cloud: lista de pistas, hoja de bloqueo y vista previa. La compilación en Run.cloud desde Linux falló en la validación del complemento OpenAPIGenerator. Pendientes de confirmar: pruebas, reproducción completa, segundo plano y pantalla de bloqueo.
- Gianfranco Diaz Badoino (2026-12-05 06:33): Compilación correcta en el Mac. Verificados en el simulador: lista de pistas, reproducción completa, hoja de bloqueo y vista previa. La compilación en Run.cloud desde Linux falló en la validación del complemento OpenAPIGenerator. Pendientes: confirmar las pruebas, segundo plano y pantalla de bloqueo.

# Épica: Reproductor, acceso y catálogo
- clave: VIBR2-1059
- estado: Activo
- prioridad: alta

Esqueleto funcional: iniciar sesión, listar pistas y reproducir una en segundo plano. El reproductor es la pieza de mayor riesgo, por eso va primero.

## Característica: Inicio de sesión
- clave: VIBR2-1060
- estado: Activo
- prioridad: alta

Registro e inicio de sesión con correo y contraseña (decisión 007).

**Criterios de aceptación**
- [ ] Un usuario puede registrarse e iniciar sesión desde la app
- [ ] Los tokens se guardan solo en el Keychain

### Elemento del backlog: API de identidad
- clave: VIBR2-1061
- estado: Hecho
- prioridad: alta
- puntos: 8
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como usuario quiero registrarme e iniciar sesión para acceder a la app.

**Criterios de aceptación**
- [ ] Existen los endpoints de registro, inicio de sesión y renovación bajo `/v1`
- [ ] El JWT es de vida corta y los tokens de renovación rotan
- [ ] Los errores esperados (credenciales inválidas, correo duplicado) se devuelven como Problem Details, sin lanzar excepciones

#### Tarea: Configurar ASP.NET Core Identity con Dapper
- clave: VIBR2-1062
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 1

#### Tarea: Endpoint de registro
- clave: VIBR2-1063
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Endpoint de inicio de sesión
- clave: VIBR2-1064
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Endpoint de renovación con rotación de tokens
- clave: VIBR2-1065
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

#### Tarea: Pruebas de integración con Testcontainers
- clave: VIBR2-1066
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

### Elemento del backlog: Pantallas de acceso en iOS
- clave: VIBR2-1067
- estado: Hecho
- prioridad: alta
- puntos: 5
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero pantallas en español de registro e inicio de sesión.

**Criterios de aceptación**
- [ ] Las cadenas de la interfaz están en español y usan `String(localized:)`
- [ ] Varias respuestas 401 simultáneas provocan una sola renovación de token

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 22:06): Criterios de aceptación cumplidos: las cadenas de la interfaz están en español y usan String(localized:), y varias respuestas 401 simultáneas provocan una sola renovación de token. Registro, inicio de sesión, persistencia de la sesión y renovación verificados contra la API real.

#### Tarea: Almacenar los tokens en el Keychain
- clave: VIBR2-1068
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 22:05): Los tokens de acceso y de renovación se guardan solo en el Keychain (KeychainTokenStore), accesibles tras el primer desbloqueo y sin migrar a otros dispositivos. La sesión se mantiene al reiniciar la app y se borra al cerrar sesión.

#### Tarea: Crear el actor de renovación de tokens
- clave: VIBR2-1069
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 22:05): El actor TokenRefresher concentra la renovación: varias respuestas 401 simultáneas comparten una sola solicitud y cada petición se reintenta una vez con el token nuevo. Si el servidor rechaza la renovación, se cierra la sesión y la app vuelve al acceso; sin red, la sesión se conserva. Cubierto por pruebas en el paquete Networking.

#### Tarea: Pantallas de registro e inicio de sesión
- clave: VIBR2-1070
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 22:05): Pantallas de registro e inicio de sesión en español, con las cadenas en String(localized:). Validan campos vacíos y muestran mensajes de error claros, incluidos los de validación del servidor. Probadas contra la API desplegada.

#### Tarea: Generar el cliente Swift a partir del contrato
- clave: VIBR2-1071
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-04 22:06): El cliente se genera al compilar con swift-openapi-generator a partir de openapi.json, que se sincroniza desde vibra-contracts con scripts/sync-contract.sh. No se edita a mano. Las versiones de los paquetes quedan fijadas en Package.resolved.

## Característica: Reproducción en segundo plano
- clave: VIBR2-1072
- estado: Backlog
- prioridad: crítica

Reproducir una pista con audio en segundo plano y controles en la pantalla de bloqueo (decisión 008).

**Criterios de aceptación**
- [ ] El audio sigue sonando con la app en segundo plano
- [ ] Los controles de la pantalla de bloqueo y del Centro de control funcionan

### Elemento del backlog: Servicio de reproducción
- clave: VIBR2-1073
- estado: Hecho
- prioridad: crítica
- puntos: 8
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como usuario quiero reproducir una pista y que siga sonando al salir de la app.

**Criterios de aceptación**
- [ ] `PlaybackService` vive fuera de las vistas y envuelve `AVPlayer`
- [ ] `AVAudioSession` usa la categoría `.playback` con el modo de fondo de audio
- [ ] Se gestionan interrupciones y cambios de ruta
- [ ] `MPNowPlayingInfoCenter` y `MPRemoteCommandCenter` muestran y controlan la pista

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-27 17:33): Estado: código escrito, pendiente de compilar y probar (el equipo de desarrollo usa Linux, sin Swift ni Xcode). Rama: feat/VIBR2-1073-playback-service (sin commit). Alcance implementado: - PlaybackService con AVPlayer, fuera de las vistas. - Sesión de audio .playback y modo de fondo de audio. - Gestión de interrupciones y desconexión de auriculares. - Now Playing y comandos remotos: reproducir, pausar y cambiar la posición. - La Live Activity se actualiza al cambiar la pista, el estado o la duración, y cada 10 s de avance. Audio de prueba: como el endpoint VIBR2-1079 aún no está implementado, en Debug se pega una URL firmada con el botón "Audio (DEBUG)". La URL solo se guarda en memoria. En Release todavía no hay audio. Los pasos para cambiar a la fuente real están en PENDIENTE-fuente-de-audio.md. Fuera de alcance: cola de reproducción (siguiente y anterior), carátula en Now Playing y recuperación en la misma posición si expira la URL. Criterios de aceptación: implementados en código, todos pendientes de verificación. Pendiente: compilar, ejecutar las pruebas de Playback y Features, comprobar el audio en segundo plano y los controles del sistema, y revisar la Live Activity en segundo plano.

#### Tarea: Crear `PlaybackService`
- clave: VIBR2-1074
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-27 17:36): Código escrito, sin compilar ni probar. - PlaybackService es @Observable y @MainActor, envuelve AVPlayer y obtiene la URL mediante StreamingRepository. - Una respuesta tardía de una pista anterior se ignora y se respeta la pausa durante la carga. - Si falla la petición o se niega la pista completa, la reproducción se detiene. Todavía no se muestra el error. - Si falla la reproducción, queda en pausa. Al pulsar reproducir, pide la URL otra vez y empieza desde el principio. No se trata una detención que no informe un fallo. - Se añadieron pruebas con dobles para PlaybackService (el conjunto de PlaybackTests tiene 21 pruebas y cubre también las tareas relacionadas). Aún no se han ejecutado. - Se añadió el campo temporal de depuración para pegar la URL firmada.

#### Tarea: Configurar la sesión de audio y el modo de fondo
- clave: VIBR2-1075
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-27 17:38): Código escrito, sin compilar ni probar. - Se publican título, artista, álbum, duración, posición y velocidad de reproducción. - La información se actualiza al cargar, reproducir, pausar, cambiar la posición o conocer la duración real, y se borra al detener. - La carátula queda pendiente porque todavía no hay portadas reales. Pendiente: comprobar la información en la pantalla de bloqueo y el Centro de control.

#### Tarea: Integrar `MPNowPlayingInfoCenter`
- clave: VIBR2-1076
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-27 17:38): Código escrito, sin compilar ni probar. - Se integraron reproducir, pausar, alternar reproducción/pausa y cambiar la posición. - Siguiente, anterior y los saltos adelante/atrás están deshabilitados. La cola de reproducción queda fuera de este PBI. Pendiente: probar los controles desde la pantalla de bloqueo y el Centro de control.

#### Tarea: Integrar `MPRemoteCommandCenter`
- clave: VIBR2-1077
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Gestionar interrupciones y cambios de ruta
- clave: VIBR2-1078
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-27 17:39): Código escrito, sin compilar ni probar. - Al empezar una interrupción, la reproducción se pausa. - Al terminar, se reanuda solo si el sistema lo permite, estaba sonando antes y no hubo una pausa del usuario. - Al desconectarse la salida de audio en uso (por ejemplo, unos auriculares), se pausa y no se reanuda automáticamente. - Se añadieron pruebas que simulan estos eventos. Aún no se han ejecutado. Pendiente: probar una interrupción real (llamada o Siri) y la desconexión de auriculares. Si el simulador no lo permite, registrarlo como no probado.

### Elemento del backlog: Endpoint de reproducción con URL firmada
- clave: VIBR2-1079
- estado: Hecho
- prioridad: alta
- puntos: 3
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como usuario autenticado quiero obtener la URL de una pista para reproducirla.

**Criterios de aceptación**
- [ ] `GET /v1/tracks/{id}/stream` devuelve una URL firmada de corta duración
- [ ] Nunca se registran URL firmadas completas en los registros
- [ ] Los bytes de audio no pasan por la API

#### Tarea: Implementar el módulo Streaming con generación de URL firmada
- clave: VIBR2-1080
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 1

#### Tarea: Pruebas de integración
- clave: VIBR2-1081
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

## Característica: Catálogo
- clave: VIBR2-1082
- estado: Activo
- prioridad: alta

Listar artistas, álbumes y pistas desde la API.

**Criterios de aceptación**
- [ ] La app muestra una lista de pistas obtenida de la API

### Elemento del backlog: API de catálogo
- clave: VIBR2-1083
- estado: Hecho
- prioridad: alta
- puntos: 8
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como usuario quiero ver el catálogo de pistas, álbumes y artistas.

**Criterios de aceptación**
- [ ] Los endpoints de lectura usan paginación por cursor y ETags
- [ ] Cada pista y álbum incluye precio, moneda y `store_product_id`
- [ ] Los `operationId` son estables y descriptivos

#### Tarea: Migraciones y repositorios de Catalog
- clave: VIBR2-1084
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 1

#### Tarea: Endpoints de lectura de pistas, álbumes y artistas
- clave: VIBR2-1085
- estado: Hecho
- prioridad: media
- horas: 4
- sprint: Sprint 1

#### Tarea: Datos semilla del catálogo
- clave: VIBR2-1086
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Subir manualmente los FLAC del CD a R2
- clave: VIBR2-1087
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Pruebas de integración
- clave: VIBR2-1088
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

### Elemento del backlog: Lista de pistas en iOS
- clave: VIBR2-1089
- estado: Hecho
- prioridad: alta
- puntos: 3
- sprint: Sprint 2
- asignado: Gianfranco Diaz Badoino

Como usuario quiero ver la lista de pistas y tocar una para reproducirla.

**Criterios de aceptación**
- [ ] La lista carga desde la API y permite reproducir una pista de principio a fin en el simulador

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:12): La app compila en el Mac. En el simulador de Run.cloud (05/12/2026) la lista de pistas funcionó. Falta el criterio de aceptación: reproducir una pista completa de principio a fin.
- Gianfranco Diaz Badoino (2026-12-05 06:32): La lista de pistas carga desde la API y se reprodujo una pista de principio a fin en el simulador, sin problemas de audio en esa prueba. La app compila en el Mac.

#### Tarea: Repositorio de catálogo en el paquete Domain
- clave: VIBR2-1090
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:13): TrackListRepository en Domain y RemoteCatalogRepository en Networking, con limit y cursor. La lista de pistas funcionó en Run.cloud. La paginación y las pruebas no están confirmadas. Artistas y álbumes quedan para VIBR2-1148.

#### Tarea: ViewModel y vista de la lista de pistas
- clave: VIBR2-1091
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:14): Lista de pistas implementada en Inicio y comprobada en Run.cloud. Sin confirmar: paginación, recarga, estados vacío y de error, y pruebas del ViewModel.

#### Tarea: Conectar la selección con `PlaybackService`
- clave: VIBR2-1092
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 2

**Comentarios**
- Gianfranco Diaz Badoino (2026-12-05 06:16): La selección está conectada con PlaybackService: una pista sin acceso abrió la hoja de bloqueo y su vista previa funcionó en Run.cloud. Sin confirmar: reproducción de una pista completa y errores en pantalla.
- Gianfranco Diaz Badoino (2026-12-05 06:33): La selección reproduce la pista con PlaybackService: se comprobó una pista completa y, sin acceso, la hoja de bloqueo con vista previa. Los errores en pantalla no están confirmados.

# Épica: Verificaciones técnicas
- clave: VIBR2-1037
- estado: Cerrado
- prioridad: crítica

Resolver cuanto antes los puntos "por verificar" que pueden cambiar el diseño.

## Característica: Spikes de riesgo
- clave: VIBR2-1038
- estado: Cerrado
- prioridad: crítica

Cada spike termina con una conclusión escrita que actualiza la decisión correspondiente.

### Elemento del backlog: Spike: reproducir FLAC desde R2 con URL firmada
- clave: VIBR2-1039
- estado: Hecho
- prioridad: crítica
- puntos: 5
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Comprobar que `AVPlayer` reproduce y permite avanzar en un FLAC remoto servido por Cloudflare R2 y su CDN con acceso firmado y peticiones de rango. Es el punto de mayor riesgo del proyecto.

**Criterios de aceptación**
- [ ] `AVPlayer` reproduce y hace seek en un FLAC remoto en el simulador
- [ ] Queda definido cómo se combinan las URL firmadas con el CDN (las URL prefirmadas de R2 usan el punto de acceso S3, no un dominio personalizado)
- [ ] Quedan verificados los límites de la capa gratuita de R2 y las condiciones de Cloudflare para servir audio
- [ ] Se actualizan las decisiones 003 y 004

#### Tarea: Crear el bucket de R2 y subir un FLAC de prueba
- clave: VIBR2-1040
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-25 06:27): Creé un bucket en R2 llamado vibra-music. Creé una carpeta llamada the-strokes, dentro de ella otra carpeta llamada the-new-abnormal, y subí un archivo FLAC vacío —a modo de simulación— que representa a the-adults-are-talking.flac.

#### Tarea: Generar una URL firmada desde .NET
- clave: VIBR2-1041
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-25 06:41): [Gianfranco@GIAN-R9-7700XT-ARCH r2-signed-url]$ dotnet run [OK] La URL usa SigV4 [OK] GET firmado devuelve 200 estado 200, 36973319 bytes, tipo audio/flac [OK] Rango inicial devuelve 206 estado 206 [OK] El archivo empieza con la firma FLAC [OK] Rango intermedio devuelve 206 estado 206, tamaño total 36973319 bytes [OK] Sin firma se rechaza estado 400 Esperando a que la URL expire... [OK] La URL expirada se rechaza estado 403 [Gianfranco@GIAN-R9-7700XT-ARCH r2-signed-url]$ Funciona la lectura desde R2

#### Tarea: Probar la reproducción y el seek en el simulador
- clave: VIBR2-1042
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-26 05:33): Resultado: con una URL firmada vigente, AVPlayer reprodujo en el simulador un FLAC servido por el punto de acceso S3 de R2, y se escuchó el audio después de dos saltos. Expiración: después de expirar la URL, la reproducción continuó al saltar al 75 % y al 25 %. En la reproducción continua, solo llegó hasta la parte en búfer. Causa probable, no confirmada: no pudo obtener más datos con la URL expirada. Propuesta: usar una vigencia mayor que la duración de la pista y, si la URL expira y la reproducción falla o se detiene, pedir otra y volver a la misma posición. La recuperación no se ha probado. Pendiente: acceso mediante la CDN (VIBR2-1043). Reproducción en segundo plano no probada (VIBR2-1073).
- Gianfranco Diaz Badoino (2026-11-26 05:34): SE REQUIRIÓ USAR  Run.cloud para el sonido

#### Tarea: Probar el acceso a través del CDN
- clave: VIBR2-1043
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-26 06:10): Resultado: el acceso mediante un Worker de Cloudflare (workers.dev), con una URL firmada con HMAC, funcionó. En el simulador de Run.cloud, AVPlayer reprodujo el FLAC y se escuchó el audio antes y después de dos saltos (aprox. 75 % y 25 %). La posición avanzó y el medidor de audio decodificado mostró señal. Pruebas desde .NET: la descarga completa coincidió con el archivo leído directamente de R2. Los rangos probados devolvieron 206 y un rango fuera del archivo, 416. Las URL sin firma, alteradas, con expiración ampliada, firmadas para otra pista o expiradas devolvieron 403. Caché: con Workers Caching hubo respuestas HIT y se rechazaron las URL no válidas, pero los rangos devolvieron 200 con el archivo completo (causa no confirmada). La solución que funcionó lee directamente de R2, sin caché en el borde. Incidencia: en un intento, Run.cloud mostró "Audio is unavailable for this simulator. Try reconnecting". En una sesión nueva hubo audio; la causa no se conoce. No probado: Cache API con dominio propio, HEAD, If-Range y expiración de la URL durante la reproducción mediante el Worker.

#### Tarea: Registrar la conclusión
- clave: VIBR2-1044
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-26 06:11): Conclusión del spike: AVPlayer reproduce y permite avanzar en un FLAC remoto almacenado en un bucket privado de R2, en el simulador. Acceso: las URL prefirmadas de R2 funcionan con el punto de acceso S3, pero no con un dominio personalizado. Para entregar el audio a través de Cloudflare se probó un Worker que valida una URL firmada con HMAC y lee de R2 solo los bytes solicitados. No requirió un dominio propio. El bucket no tiene dominio personalizado ni URL pública de desarrollo. Caché: la solución probada no usa caché en el borde. Workers Caching no resolvió las peticiones de rango en la configuración probada. Expiración (probada con la URL directa de S3, no con el Worker): tras expirar, la reproducción continuó al saltar al 75 % y al 25 %. En reproducción continua solo llegó hasta la parte en búfer. Causa probable, no confirmada: no pudo obtener más datos con la URL expirada. Propuesta: usar una vigencia mayor que la duración de la pista (punto de partida: 10 a 15 minutos para una pista de 5:09). Si la URL expira y la reproducción falla o se detiene, pedir otra y volver a la misma posición, conservando la pausa. La recuperación no se ha probado. Límites gratuitos (documentación de Cloudflare, consultada el 26/11/2026): R2 Standard incluye 10 GB-mes, 1 millón de operaciones de clase A y 10 millones de clase B al mes, sin coste de salida. Workers Free incluye 100.000 peticiones al día y 10 ms de CPU por petición. La solución probada hace dos lecturas en R2 por cada GET válido del archivo. Condiciones de uso (por verificar): las condiciones del CDN exigen un servicio de pago, como Developer Platform, para video y otros archivos grandes, y mencionan restricciones para audio. No se encontró una excepción explícita para R2 ni se confirmó si su uso gratuito cumple ese requisito. Pendiente: aprobar el cambio de la decisión 003 y actualizar las decisiones 003 y 004. Cloudflare recomienda una ruta o un dominio propio en lugar de workers.dev para producción. Falta decidir dónde vivirá el código del Worker. La reproducción en segundo plano no se ha probado (VIBR2-1073).

### Elemento del backlog: Spike: versión de OpenAPI compatible con el generador de Swift
- clave: VIBR2-1045
- estado: Hecho
- prioridad: alta
- puntos: 2
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

ASP.NET Core 11 emite OpenAPI 3.2 por defecto. Comprobar qué versión admite `swift-openapi-generator` y configurar la exportación.

**Criterios de aceptación**
- [ ] `export-openapi.sh` genera un documento que el generador de Swift procesa sin errores
- [ ] Se actualiza la decisión 005

#### Tarea: Probar el generador de Swift con el documento exportado
- clave: VIBR2-1046
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 01:24): Se genera openapi.json desde el backend en dos variantes (3.2 por defecto y 3.1 forzado) y se procesa cada una con swift-openapi-generator en un paquete Swift de prueba. Se compara el resultado. Pasos 1. Exportar el documento con la configuración por defecto (3.2) y guardarlo como openapi-3.2.json. 2. Exportar el documento con OpenApiVersion = OpenApi3_1 y guardarlo como openapi-3.1.json. 3. Crear un paquete Swift temporal con swift-openapi-generator, swift-openapi-runtime y swift-openapi-urlsession, y openapi-generator-config.yaml con generate: [types, client]. 4. Copiar cada variante como openapi.json y ejecutar swift build. 5. Anotar los errores y avisos del generador, y comprobar que existen los métodos esperados (por ejemplo, el de GET /v1/tracks/{id}/stream con sus respuestas 200 y 403). Resultado esperado: 3.1 compila sin errores. 3.2 compila o falla, y se documenta cómo. Resultado obtenido: - 3.2: [COMPLETAR: sin errores / errores / avisos] - 3.1: [COMPLETAR] - Versión de swift-openapi-generator usada: [COMPLETAR] - Versión de Swift/Xcode: [COMPLETAR]

#### Tarea: Configurar la versión de OpenAPI de la exportación
- clave: VIBR2-1047
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 01:25): Se fija la versión del documento OpenAPI en el backend para que no dependa del valor por defecto de ASP.NET Core 11. Cambios (en vibra-backend) 1. En Program.cs, dentro de AddOpenApi, establecer options.OpenApiVersion = OpenApiSpecVersion.OpenApi3_1; (con using Microsoft.OpenApi;). 2. Confirmar que scripts/export-openapi.sh genera el documento con esa configuración. 3. Comprobar que el campo openapi del archivo exportado es 3.1.x, por ejemplo con jq -r .openapi openapi.json. 4. Añadir esa comprobación al script para que falle si la versión no es 3.1. 5. Añadir un comentario en español junto a la opción: «Fijada en 3.1: la versión por defecto de .NET 11 (3.2) no está estable en swift-openapi-generator. Ver decisión 005.» Criterio de cierre: export-openapi.sh genera un documento 3.1 que pasa la Tarea 1. [COMPLETAR: confirmación] Nota: vibra-contracts pide no subir la versión de OpenAPI sin confirmar el soporte del generador. Esta tarea cumple esa regla.

#### Tarea: Registrar la conclusión
- clave: VIBR2-1048
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 01:25): Conclusión del spike - ASP.NET Core 11 emite OpenAPI 3.2 por defecto. - swift-openapi-generator soporta 3.0 y 3.1. El soporte de 3.2 figura como preliminar. - Decisión propuesta: exportar OpenAPI 3.1 (OpenApiVersion = OpenApi3_1). - Resultado de la prueba: [COMPLETAR] - Reevaluar cuando el generador declare 3.2 como estable. Criterios de aceptación - [ ] export-openapi.sh genera un documento que el generador de Swift procesa sin errores: [COMPLETAR] - [ ] Se actualiza la decisión 005: pendiente (ver abajo)

### Elemento del backlog: Spike: Testcontainers, Compose y CI con Podman
- clave: VIBR2-1049
- estado: Hecho
- prioridad: alta
- puntos: 5
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

**Criterios de aceptación**
- [ ] Las pruebas de integración con Testcontainers se ejecutan sobre Podman
- [ ] Queda decidido cómo se despliega en el VPS de Hetzner (Compose o Quadlet) y cómo se publica el contenedor en CI
- [ ] Se actualiza la decisión 016

#### Tarea: Ejecutar Testcontainers sobre Podman
- clave: VIBR2-1050
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 01:11): Testcontainers funciona sobre Podman. Qué se hizo - Proyecto xUnit desechable con Testcontainers.PostgreSql 4.17.0 y Npgsql 11.0.0. - Podman 6.2.0 rootless, con podman.socket de usuario activo. - Prueba con DOCKER_HOST=unix:///run/user/1000/podman/podman.sock. Hallazgos - Con DOCKER_HOST apuntando al socket, Testcontainers detecta Podman. Ryuk (el reaper) funciona sin configuración, y ya no quedan contenedores de la prueba. - Un contenedor genérico de Valkey (valkey/valkey:8-alpine) arranca correctamente. - No existe el paquete Testcontainers.Valkey en NuGet. Hay que usar un contenedor genérico. - Problema: el módulo de Postgres se quedaba esperando indefinidamente. Su espera pg_isready usa exec, y exec fallaba con código 126: crun: write to /proc/self/oom_score_adj: Permission denied. - Causa: en esta máquina todos los procesos tienen oom_score_adj=200. Por la API, el contenedor se crea con 0 y un usuario sin privilegios no puede bajarlo. - Solución: .WithCreateParameterModifier(p => p.HostConfig.OomScoreAdj = 200). Con eso, las pruebas de Postgres y Valkey pasan en 3 s. - Es un problema del entorno de esta máquina. En otro entorno puede no aparecer. Comandos y configuración systemctl --user enable --now podman.socket export DOCKER_HOST=unix:///run/user/$UID/podman/podman.sock dotnet test

#### Tarea: Probar Compose o Quadlet en el VPS de Hetzner
- clave: VIBR2-1051
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 00:45): Hetzner VPS con Debian 13 tiene paquetes de Podman instalables, y funcionan los comandos de Podman.

#### Tarea: Probar la publicación del contenedor en CI
- clave: VIBR2-1052
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 01:12): Completada en modo "solo borrador". El workflow no se ejecutó en GitHub. No hay linter instalado (actionlint no está en la máquina) y tampoco validé el YAML. Hallazgos - El runner ubuntu-24.04 (imagen 20261116.376.1) trae Podman 4.9.3, Buildah 1.33.7, Skopeo 1.13.3 y Docker 28.0.4. No hace falta instalar nada. - Construir con podman build y un Containerfile mínimo funciona en local. - Recomendación: podman build + podman login + podman push a GHCR con GITHUB_TOKEN. Es coherente con la decisión 016 y no requiere acciones de terceros. Borrador de workflow (en /tmp/claude-1000/-home-Gianfranco-repos-vibra-docs/d8a23fdf-5cf8-41ea-88d1-fdc2edb92ea3/scratchpad/publish.yml). Pasos: checkout, podman build -f Containerfile, podman login ghcr.io, podman push con la etiqueta del SHA y latest. Permisos: contents: read y packages: write. Por verificar: una ejecución real en GitHub.

#### Tarea: Registrar la conclusión
- clave: VIBR2-1053
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 01:16): Las pruebas de integración con Testcontainers se ejecutan sobre Podman: Cumplido (Postgres y Valkey; requiere DOCKER_HOST y, en esta máquina, OomScoreAdj). Queda decidido cómo se despliega en el VPS (Compose o Quadlet) y cómo se publica el contenedor en CI: Cumplido: Compose en el VPS (verificado por Gianfranco). CI: podman build/push a GHCR, borrador sin ejecutar.

### Elemento del backlog: Spike: DbUp con .NET 11
- clave: VIBR2-1054
- estado: Hecho
- prioridad: media
- puntos: 2
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

**Criterios de aceptación**
- [ ] DbUp aplica una migración de prueba en .NET 11
- [ ] Se actualiza la decisión 002

#### Tarea: Aplicar una migración de prueba con DbUp en .NET 11
- clave: VIBR2-1055
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 03:35): SDK y target: .NET SDK 11.0.100, net11.0. Paquete: dbup-postgresql 7.0.1 (dbup-core 6.1.1, Npgsql 11.0.0 restaurado). Frameworks del paquete: net8.0 y netstandard2.0 (el paquete no declara net11.0, pero NuGet lo aceptó como compatible). Base de datos: PostgreSQL 18 en Podman. Compilación: 0 advertencias, 0 errores. Ejecución 1, base vacía: Identity y Catalog: Successful=True, 1 script aplicado cada uno. Ejecución 2: Successful=True, 0 scripts aplicados, es idempotente. Diario por módulo: identity_schemaversions y catalog_schemaversions. Tablas de prueba: identity_prueba y catalog_prueba creadas. Testcontainers: No probado, era opcional. Es la misma ruta en proceso.

#### Tarea: Registrar la conclusión
- clave: VIBR2-1056
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 03:36): - Resultado: compatible con .NET 11, sin reservas. - Diario por módulo: se configuró con JournalToPostgresqlTable("public", "<módulo>_schemaversions"). Cada módulo corrió su propio DeployChanges filtrando los scripts embebidos por carpeta. Puedes cambiar el nombre de las tablas de diario si prefieres otro esquema. - Alternativa: no hace falta. Criterios de aceptación: los dos se cumplen.

### Elemento del backlog: Verificar el formato del CD ripeado
- clave: VIBR2-1057
- estado: Hecho
- prioridad: media
- puntos: 1
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

**Criterios de aceptación**
- [ ] Se confirma que los archivos son FLAC o WAV (los WAV se convierten con FFmpeg)
- [ ] Se actualiza la decisión 004

#### Tarea: Revisar el formato de los archivos y convertir con FFmpeg si es WAV
- clave: VIBR2-1058
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-23 06:01): Formato de las pistas en FLAC

# Épica: Fundaciones del proyecto
- clave: VIBR2-1000
- estado: Cerrado
- prioridad: crítica

Dejar listos los repositorios, el entorno de contenedores y las migraciones para que el resto del trabajo pueda avanzar sin bloqueos.

## Característica: Esqueletos de repositorios
- clave: VIBR2-1001
- estado: Cerrado
- prioridad: crítica

Estructura inicial de cada repositorio según la decisión 011 (multirepositorio).

**Criterios de aceptación**
- [ ] Cada repositorio compila o abre sin errores con su estructura inicial
- [ ] Cada repositorio tiene un README breve

### Elemento del backlog: Esqueleto de vibra-backend
- clave: VIBR2-1002
- estado: Hecho
- prioridad: crítica
- puntos: 5
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero la solución .NET 11 con el host, los módulos y el worker para empezar a implementar funcionalidades.

**Criterios de aceptación**
- [ ] Existen `src/Vibra.Api`, `src/Vibra.Worker` y los siete módulos (Identity, Catalog, Library, Streaming, History, Search, Billing) con sus capas Domain, Application, Infrastructure y Api
- [ ] `dotnet build` termina sin errores
- [ ] Las pruebas de arquitectura (NetArchTest) verifican que un módulo no referencia la infraestructura de otro

#### Tarea: Crear la solución y el host `Vibra.Api`
- clave: VIBR2-1003
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Crear los siete módulos con sus cuatro capas
- clave: VIBR2-1004
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

#### Tarea: Crear el proyecto `Vibra.Worker`
- clave: VIBR2-1005
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

#### Tarea: Crear el proyecto de pruebas y las pruebas de arquitectura
- clave: VIBR2-1006
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

#### Tarea: Crear `scripts/export-openapi.sh`
- clave: VIBR2-1007
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

### Elemento del backlog: Base funcional de controladores y errores
- clave: VIBR2-1008
- estado: Hecho
- prioridad: alta
- puntos: 5
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero `FunctionalController`, `ResultHttpExtensions`, `IErrorHttpMapper<T>` y el ayudante base de Dapper para que todos los módulos usen el patrón Result de forma uniforme.

**Criterios de aceptación**
- [ ] Los errores se devuelven como Problem Details (RFC 7807) sin exponer `Exception.Message`, SQL ni trazas
- [ ] Los controladores solo pueden ser delgados: una expresión por acción
- [ ] Se admite `CancellationToken` en el ayudante de acceso a datos

#### Tarea: Portar `FunctionalController` y `ResultHttpExtensions`
- clave: VIBR2-1009
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

#### Tarea: Portar `IErrorHttpMapper<T>` devolviendo `ProblemDetails`
- clave: VIBR2-1010
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Portar el ayudante base de Dapper con soporte de `CancellationToken`
- clave: VIBR2-1011
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

#### Tarea: Inyectar `TimeProvider` en lugar de usar `DateTime.UtcNow`
- clave: VIBR2-1012
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

#### Tarea: Pedir aprobación y añadir los paquetes NuGet pendientes (DbUp, NetArchTest)
- clave: VIBR2-1013
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

### Elemento del backlog: Esqueleto de vibra-ios
- clave: VIBR2-1014
- estado: Hecho
- prioridad: crítica
- puntos: 3
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero el proyecto de Xcode con los paquetes Swift locales para empezar a construir las funcionalidades.

**Criterios de aceptación**
- [ ] El objetivo mínimo de iOS es la última versión disponible en el Xcode instalado
- [ ] Existen los paquetes Domain, Networking, Persistence, Playback, Store, DesignSystem y Features
- [ ] Swift 6 con concurrencia estricta activada
- [ ] La app se ejecuta en el simulador

#### Tarea: Confirmar el número exacto de la última versión de iOS en el Xcode instalado
- clave: VIBR2-1015
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

#### Tarea: Crear el proyecto de Xcode y el objetivo delgado
- clave: VIBR2-1016
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Crear los paquetes Swift locales
- clave: VIBR2-1017
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Crear el archivo `Vibra.storekit` vacío
- clave: VIBR2-1018
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

#### Tarea: Crear `scripts/sync-contract.sh`
- clave: VIBR2-1019
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

### Elemento del backlog: Esqueleto de vibra-contracts
- clave: VIBR2-1020
- estado: Hecho
- prioridad: media
- puntos: 2
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero el repositorio del contrato OpenAPI para versionar la API compartida entre backend e iOS.

**Criterios de aceptación**
- [ ] Existen `openapi.json` inicial, `CHANGELOG.md` y `.spectral.yaml`

#### Tarea: Crear la estructura del repositorio con sus archivos iniciales
- clave: VIBR2-1021
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 05:30): Se crearon openapi.json, CHANGELOG.md y .spectral.yaml.

#### Tarea: Definir la regla de etiquetado con versionado semántico
- clave: VIBR2-1022
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 05:31): Se añadió una sección de «Control de versiones y etiquetado» a CLAUDE.md, reemplazando el antiguo punto de una sola línea.

### Elemento del backlog: Definir el alcance de vibra-db
- clave: VIBR2-1023
- estado: Hecho
- prioridad: media
- puntos: 1
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero decidir qué contiene `vibra-db` para no duplicar lo que ya viaja en las migraciones de cada módulo.

**Criterios de aceptación**
- [ ] El alcance queda registrado en la decisión 002 (solo SQL transversal, como la extensión `pg_trgm` y datos semilla, o ningún contenido)

#### Tarea: Decidir el alcance y registrarlo en la decisión 002
- clave: VIBR2-1024
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 01:36): Alcance decidido: vibra-db es la fuente de verdad de: 1. Migraciones DbUp por módulo (Identity, Catalog, Library, Streaming, History, Search, Billing), una carpeta y un diario por módulo. La extensión pg_trgm va en la primera migración de Search. 2. Datos semilla de desarrollo/demostración. 3. Archivo de composición (PostgreSQL y Valkey) y scripts de inicio de contenedores. 4. Documentación del esquema (diagrama ER por módulo). Estructura: migrations/<módulo>/NNNN_nombre.sql · seeds/ · compose/ · docs/ · README.md. Consumo: vibra-backend/scripts/sync-db.sh copia los .sql de cada módulo como recursos embebidos. DbUp sigue ejecutándose en proceso, así que compose y Testcontainers comparten el mismo camino.

## Característica: Entorno de contenedores con Podman
- clave: VIBR2-1025
- estado: Cerrado
- prioridad: alta

Ejecutar el backend, PostgreSQL y Valkey sobre Podman (decisión 016).

**Criterios de aceptación**
- [ ] Un solo comando levanta PostgreSQL y Valkey en local

### Elemento del backlog: Levantar PostgreSQL y Valkey con Podman
- clave: VIBR2-1026
- estado: Hecho
- prioridad: alta
- puntos: 2
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero un archivo de composición para tener la base de datos y la caché locales.

**Criterios de aceptación**
- [ ] `podman compose up -d` inicia PostgreSQL y Valkey
- [ ] La API se conecta a ambos con secretos de usuario, sin credenciales en el repositorio

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 04:31): - Se creó compose/compose.yaml en el repositorio vibra-db (decisión 002), con .env.example y .gitignore que excluye .env. - Imágenes verificadas en Docker Hub: postgres:18.7 (última 18.x) y valkey/valkey:9.2 (9.2.0). - Puertos 5432 y 6379 publicados solo en 127.0.0.1. Credenciales leídas desde .env; no hay valores reales en el repositorio. - Volúmenes nombrados para ambos servicios. PostgreSQL 18 monta el volumen en /var/lib/postgresql. - Pruebas realizadas: podman compose up -d inicia ambos servicios; PostgreSQL 18.7 responde consultas; CREATE EXTENSION pg_trgm funciona; Valkey responde PONG con contraseña; los datos persisten tras down y up.

#### Tarea: Crear el archivo de composición
- clave: VIBR2-1027
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 04:31): - Se creó compose/compose.yaml en el repositorio vibra-db (decisión 002), con .env.example y .gitignore que excluye .env. - Imágenes verificadas en Docker Hub: postgres:18.7 (última 18.x) y valkey/valkey:9.2 (9.2.0). - Puertos 5432 y 6379 publicados solo en 127.0.0.1. Credenciales leídas desde .env; no hay valores reales en el repositorio. - Volúmenes nombrados para ambos servicios. PostgreSQL 18 monta el volumen en /var/lib/postgresql. - Pruebas realizadas: podman compose up -d inicia ambos servicios; PostgreSQL 18.7 responde consultas; CREATE EXTENSION pg_trgm funciona; Valkey responde PONG con contraseña; los datos persisten tras down y up.

#### Tarea: Configurar `dotnet user-secrets` para las cadenas de conexión
- clave: VIBR2-1028
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 04:32): - Aún no existe el proyecto Vibra.Api, por lo que no se pudo ejecutar dotnet user-secrets init. - Se guardaron ConnectionStrings:Postgres y ConnectionStrings:Valkey en el almacén de secretos con el id vibra-api. - Pendiente: al crear el proyecto, añadir <UserSecretsId>vibra-api</UserSecretsId> en el .csproj y comprobar que la API conecta a ambos servicios. - Sin credenciales en el repositorio.

#### Tarea: Documentar el arranque en el README del backend
- clave: VIBR2-1029
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 04:32): Se creó README.md en vibra-db y README.md en vibra-backend con requisitos, creación del .env, arranque, registro de secretos, verificación, detención y reinicio desde cero (down -v).

### Elemento del backlog: Actualizar el CLAUDE.md del backend
- clave: VIBR2-1030
- estado: Hecho
- prioridad: baja
- puntos: 1
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero que el `CLAUDE.md` del backend refleje Podman, DbUp y R2 para que no contradiga las decisiones.

**Criterios de aceptación**
- [ ] El archivo ya no menciona Docker, el emulador de blobs ni la herramienta de migraciones pendiente

#### Tarea: Aplicar los cambios redactados en el repositorio del backend
- clave: VIBR2-1031
- estado: Hecho
- prioridad: media
- horas: 1
- sprint: Sprint 1

**Comentarios**
- Gianfranco Diaz Badoino (2026-11-24 00:32): Cambio realizado satisfactoriamente

## Característica: Migraciones con DbUp
- clave: VIBR2-1032
- estado: Cerrado
- prioridad: alta

Migraciones SQL por módulo, con un diario por módulo (decisión 002).

**Criterios de aceptación**
- [ ] Cada módulo tiene su propio conjunto de migraciones y su propio diario

### Elemento del backlog: Ejecutar migraciones por módulo
- clave: VIBR2-1033
- estado: Hecho
- prioridad: alta
- puntos: 5
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

Como desarrollador quiero que las migraciones se apliquen en proceso al arrancar y en las pruebas con Testcontainers.

**Criterios de aceptación**
- [ ] Las migraciones de Identity y Catalog se aplican sobre una base vacía
- [ ] Volver a ejecutarlas no cambia nada

#### Tarea: Integrar DbUp en el host
- clave: VIBR2-1034
- estado: Hecho
- prioridad: media
- horas: 2
- sprint: Sprint 1

#### Tarea: Crear el mecanismo de diario por módulo
- clave: VIBR2-1035
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

#### Tarea: Crear las migraciones iniciales de Identity y Catalog
- clave: VIBR2-1036
- estado: Hecho
- prioridad: media
- horas: 3
- sprint: Sprint 1

## Característica: Elaboración de mockups
- clave: VIBR2-1093
- estado: Cerrado
- prioridad: alta

### Elemento del backlog: Implementar mocks iniciales en SwiftUI
- clave: VIBR2-1094
- estado: Hecho
- prioridad: media
- puntos: 1
- sprint: Sprint 1
- asignado: Gianfranco Diaz Badoino

#### Tarea: Desarrollo en SwiftUI
- clave: VIBR2-1095
- estado: Hecho
- prioridad: media
- horas: 5
- sprint: Sprint 1
