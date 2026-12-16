# Investigación: WidgetKit y ActivityKit

PBI VIBR2-1172 · Tarea VIBR2-1173 · Sprint 3 · Redactado el 2026-12-15

## 1. Resumen

Vibra muestra lo que suena fuera de la app en dos sitios. Comparten extensión y vistas, pero funcionan de forma distinta:

| | Widget (WidgetKit) | Live Activity (ActivityKit) |
|---|---|---|
| Para qué | Información que se consulta de un vistazo, siempre presente | Algo que está ocurriendo ahora y tiene principio y fin |
| Dónde | Pantalla de inicio (Vibra: tamaño mediano) | Pantalla de bloqueo y Dynamic Island, entre otros |
| Quién lo pone | El usuario, desde la galería de widgets | La app, al empezar a sonar música |
| Cómo le llegan los datos | La extensión **los lee** cuando el sistema le pide una línea de tiempo | La app **se los entrega** con cada actualización |
| Qué limita | Un presupuesto diario de recargas | Duración máxima y tamaño de los datos |
| En Vibra | App Group + `WidgetCenter` | `Activity.update(_:)` en local, sin push |

Ni el widget ni la Live Activity ejecutan el reproductor. Son una representación del estado de [`PlaybackService`](../../vibra-ios/Packages/Playback/Sources/Playback/PlaybackService.swift), que vive en la app.

## 2. Presupuesto de actualización de widgets

### 2.1 Cómo se actualiza un widget

La extensión no está en ejecución continua, ni siquiera con el widget en pantalla. WidgetKit le pide una **línea de tiempo** (`Timeline`): una lista de entradas con fecha y una política que dice cuándo volver a preguntar.

| Política | Cuándo se pide otra línea de tiempo | Ejemplo |
|---|---|---|
| `.atEnd` | Al pasar la última entrada | Previsión del tiempo por horas |
| `.after(fecha)` | A partir de una fecha concreta | Bolsa: el lunes a la apertura |
| `.never` | Solo cuando la app lo pide con `WidgetCenter` | **Vibra**: el contenido cambia por lo que hace el usuario, no por la hora |

### 2.2 El presupuesto

Recargar cuesta batería, así que iOS reparte las recargas a lo largo del día:

- El presupuesto es **dinámico**. Depende, entre otras cosas, de cuánto se ve el widget, de cuándo fue la última recarga y de si la app está activa.
- Es **por cada widget** añadido, sobre una ventana de 24 horas que no tiene por qué empezar a medianoche.
- Para un widget que se mira a menudo, Apple da como referencia **40 a 70 recargas al día**, más o menos una cada 15 a 60 minutos. No es una garantía.
- Las entradas de una línea de tiempo deberían estar **separadas unos 5 minutos como mínimo**.
- Durante los primeros días el sistema aprende los hábitos del usuario y puede conceder más recargas de lo normal.

### 2.3 Qué recargas no descuentan

| Situación | ¿Descuenta? |
|---|---|
| La app está en primer plano | No |
| La app tiene una sesión de audio o de navegación activa | **No** |
| La app es la app actual de *Now Playing* | **No** |
| El widget ejecuta un App Intent (un botón, un interruptor) | No |
| Cambia el idioma, Dynamic Type o la accesibilidad | No |
| Una recarga en segundo plano sin ninguna de esas condiciones | Sí |

Esto favorece mucho a una app de música: mientras Vibra suena, **puede recargar su widget en cada cambio de pista sin gastar presupuesto**. Apple lo recomienda expresamente para mantener sincronizados los datos de lo que suena.

### 2.4 Qué hace Vibra

- La línea de tiempo tiene **una sola entrada y política `.never`** ([`NowPlayingWidget.swift`](../../vibra-ios/VibraWidgets/NowPlayingWidget.swift)). El widget nunca se despierta por su cuenta.
- La app pide la recarga con `reloadTimelines(ofKind:)` solo cuando cambia **la pista, el estado (suena o en pausa) o llega la portada**. El avance no forma parte de la clave de recarga (`WidgetRefreshKey` en [`RootView.swift`](../../vibra-ios/Vibra/RootView.swift)).
- Por eso **no hay barra de avance** en el widget: se quedaría congelada entre recargas. Si se quisiera una, no haría falta recargar más: SwiftUI puede animar el paso del tiempo dentro del widget con `ProgressView(timerInterval:)`.

## 3. Cómo se comparten datos entre la app y la extensión

### 3.1 El problema

La app y la extensión son **dos procesos distintos, cada uno con su sandbox**. Una variable, un singleton o `UserDefaults.standard` de la app no existen para la extensión.

### 3.2 La solución: App Group

Un App Group es un contenedor al que pueden acceder los dos. Se declara con el **mismo identificador en los entitlements de ambos targets**; en Vibra, `group.vibra.Vibra` ([app](../../vibra-ios/Vibra/Vibra.entitlements), [extensión](../../vibra-ios/VibraWidgets/VibraWidgets.entitlements)).

Ofrece dos formas de guardar, y Vibra usa las dos:

| Dato | Mecanismo | API | Componente |
|---|---|---|---|
| Título, artista, álbum, estado, clave de la portada | Preferencias compartidas (JSON pequeño) | `UserDefaults(suiteName:)` | [`NowPlayingStore`](../../vibra-ios/Packages/WidgetShared/Sources/WidgetShared/NowPlayingStore.swift) |
| Miniatura de la portada | Archivo en la carpeta compartida | `FileManager.containerURL(forSecurityApplicationGroupIdentifier:)` | [`ArtworkStore`](../../vibra-ios/Packages/WidgetShared/Sources/WidgetShared/ArtworkStore.swift) |

Los tipos que ambos lados codifican y decodifican viven en un paquete común, [`WidgetShared`](../../vibra-ios/Packages/WidgetShared/), para que no haya dos definiciones que se desincronicen.

### 3.3 El recorrido completo

```mermaid
sequenceDiagram
    participant P as PlaybackService
    participant A as App (RootView)
    participant G as App Group
    participant W as WidgetKit
    participant E as Extensión
    participant L as ActivityKit
    P->>A: cambia nowPlaying
    A->>G: descarga la portada y guarda la miniatura
    par Widget
        A->>G: NowPlayingStore.save(estado)
        A->>W: reloadTimelines(ofKind:)
        W->>E: getTimeline
        E->>G: NowPlayingStore.load() + ArtworkStore
        E-->>W: una entrada, política .never
    and Live Activity
        A->>L: request o update(ContentState)
        L->>E: dibujar con context.state
        E->>G: leer la miniatura por artworkKey
    end
```

Los dos caminos son distintos: el widget **tira** de los datos desde el App Group; la Live Activity **recibe** el estado por ActivityKit y solo acude al App Group para la imagen.

### 3.4 Detalles de diseño

- **Escribe la app, lee la extensión.** Hay un solo escritor.
- **La app descarga la portada**, la reduce a 180 px y la guarda como JPEG. La Live Activity no tiene acceso a la red, y las vistas de un widget no pueden esperar a una descarga (`AsyncImage` no sirve).
- **La miniatura se escribe en un archivo temporal y después se mueve**, para que la extensión nunca lea un archivo a medias.
- **Solo se conserva una miniatura**, la del álbum que suena. La clave es el ID del álbum, así que dos pistas del mismo disco no provocan otra descarga.
- **A la Live Activity se le pasa la clave, no la imagen**, por el límite de 4 KB (sección 4.1).
- **Tocar el widget o la Live Activity** abre `vibra://player`. La app solo atiende el enlace con sesión iniciada y una pista abierta.

## 4. Live Activities

### 4.1 Límites

| Límite | Valor | Qué implica para Vibra |
|---|---|---|
| Duración activa | **Hasta 8 horas.** Después el sistema la termina y la quita de la Dynamic Island | Sobra para una demo; una sesión de escucha de una jornada entera lo alcanzaría |
| Permanencia en la pantalla de bloqueo | Hasta **4 horas más** tras terminar (12 en total), salvo que se quite antes | Vibra la termina con `dismissalPolicy: .immediate`, así que desaparece al momento |
| Tamaño de los datos | **4 KB** entre datos estáticos y dinámicos, también en actualizaciones por push | El `ContentState` lleva textos cortos, números y la clave de la portada |
| Altura en la pantalla de bloqueo | Puede recortarse por encima de **160 puntos** | La tarjeta tiene que mantenerse compacta |
| Imágenes | No mayores que la presentación; si lo son, **puede no llegar a iniciarse** | Miniatura de 180 px |
| Red y ubicación | **Sin acceso** desde la Live Activity | Todo llega ya preparado por la app |
| Inicio | Desde la app **en primer plano**, salvo con `LiveActivityIntent` o push-to-start | Un atajo en segundo plano puede no conseguir crearla |
| Permiso | El usuario puede desactivarlas en Ajustes | Se comprueba `areActivitiesEnabled`; si no, la app sigue igual |
| Configuración | `NSSupportsLiveActivities = YES` en la app | Definido en el proyecto de Xcode |
| Presentaciones | Hay que dar todas: pantalla de bloqueo, compacta, mínima y expandida | Implementadas en [`NowPlayingLiveActivity.swift`](../../vibra-ios/VibraWidgets/NowPlayingLiveActivity.swift) |

### 4.2 Ciclo de vida en Vibra

```mermaid
stateDiagram-v2
    [*] --> SinActividad
    SinActividad --> Activa: empieza a sonar una pista / Activity.request
    Activa --> Activa: cambia pista, estado, duración, portada o tramo de 10 s / update
    Activa --> SinActividad: termina la pista, se detiene o se cierra sesión / end(.immediate)
```

La pausa **no** la termina: se actualiza con `isPlaying = false`. El avance se agrupa en tramos de 10 segundos (`LiveActivityRefreshKey`), así que una canción de 4 minutos genera unas 24 actualizaciones por avance y no 240.

## 5. Actualización local frente a actualización por push

| Aspecto | Local | Push (APNs) |
|---|---|---|
| Quién origina el cambio | La app, en el dispositivo | Un servidor |
| API | `Activity.update(_:)`, `Activity.end(_:dismissalPolicy:)` | Petición HTTP a APNs con `apns-push-type: liveactivity` |
| Cómo se solicita | `Activity.request(…, pushType: nil)` | `pushType: .token`, o un canal para difusión |
| ¿Tiene que estar corriendo la app? | **Sí**, en primer o segundo plano | **No** |
| ¿Puede iniciar la actividad? | Sí, con la app en primer plano | Sí, con un token *push-to-start* (iOS 17.2+) |
| Infraestructura | Ninguna | Capacidad Push Notifications, clave de APNs, servidor y gestión de tokens que rotan |
| Límite de frecuencia | No usa el presupuesto de push | Presupuesto por hora para prioridad 10; la prioridad 5 no cuenta. Si se supera, el sistema puede frenar las actualizaciones |
| Sin conexión | Funciona | No llega |
| Cuándo conviene | El dato **nace en el dispositivo** | El dato **nace en el servidor**: un pedido, un partido, un vuelo |

```mermaid
flowchart LR
    subgraph L["Local (Vibra)"]
        A1[PlaybackService] --> B1[App] -->|"Activity.update"| C1[Live Activity]
    end
    subgraph P["Push"]
        A2[Servidor] -->|"HTTP/2 + token"| B2[APNs] --> C2[Live Activity]
    end
```

### Por qué Vibra actualiza en local

- **El dato nace en el teléfono.** Qué suena, si está en pausa y por dónde va lo sabe `AVPlayer`. El backend no lo sabe, así que no tendría nada que enviar.
- **La app ya está corriendo cuando importa.** Con el modo de fondo `audio`, mientras suena música el proceso sigue vivo y puede llamar a `update`.
- **APNs está descartado** en el proyecto, porque exige una cuenta de pago de Apple ([decisión r03](../decisions/r03-apns-push.md)).

El push empezaría a tener sentido con algo como controlar desde el iPhone lo que suena en otro dispositivo.

## 6. Dónde está en el código

Revisado en el commit `a7f7a91` de `vibra-ios`.

| Concepto | Archivo |
|---|---|
| Widget, `TimelineProvider` y vistas | [`NowPlayingWidget.swift`](../../vibra-ios/VibraWidgets/NowPlayingWidget.swift) |
| Live Activity y Dynamic Island | [`NowPlayingLiveActivity.swift`](../../vibra-ios/VibraWidgets/NowPlayingLiveActivity.swift) |
| Vistas comunes a ambos | [`NowPlayingViews.swift`](../../vibra-ios/VibraWidgets/NowPlayingViews.swift) |
| `ActivityAttributes` y enlace profundo | [`NowPlayingAttributes.swift`](../../vibra-ios/Packages/WidgetShared/Sources/WidgetShared/NowPlayingAttributes.swift) |
| Datos en el App Group | [`NowPlayingStore.swift`](../../vibra-ios/Packages/WidgetShared/Sources/WidgetShared/NowPlayingStore.swift) |
| Miniatura en el App Group | [`ArtworkStore.swift`](../../vibra-ios/Packages/WidgetShared/Sources/WidgetShared/ArtworkStore.swift) |
| Recarga del widget | [`WidgetController.swift`](../../vibra-ios/Vibra/WidgetController.swift) |
| Inicio, actualización y fin de la Live Activity | [`LiveActivityController.swift`](../../vibra-ios/Vibra/LiveActivityController.swift) |
| Cuándo se sincroniza cada uno | [`RootView.swift`](../../vibra-ios/Vibra/RootView.swift) |
| Sincronización tras un atajo, sin UI | [`PlaybackSurfaces.swift`](../../vibra-ios/Vibra/Intents/PlaybackSurfaces.swift) |
| Pruebas | [`NowPlayingStoreTests.swift`](../../vibra-ios/Packages/WidgetShared/Tests/WidgetSharedTests/NowPlayingStoreTests.swift), [`ArtworkStoreTests.swift`](../../vibra-ios/Packages/WidgetShared/Tests/WidgetSharedTests/ArtworkStoreTests.swift) |

## 7. Evidencia propia

El widget (S3-02) y la Live Activity (S3-03) figuran como completados en el [checklist del Sprint 3](../sprints/sprint-3-checklist.md). Las comprobaciones marcadas como verificadas tienen captura propia del 15 de diciembre (iPhone 17 Pro, Simulador, iOS 26.5); del resto no se encontró un registro escrito.

| Comprobación | Estado |
|---|---|
| El widget muestra título, artista y estado, y cambia al pausar | Verificado en Simulador (15 de diciembre, capturas abajo) |
| El widget vuelve al estado vacío al terminar la pista | **Por verificar** (sin registro) |
| La portada real aparece en el widget y en la Live Activity | Verificado en Simulador (15 de diciembre, capturas abajo) |
| La Live Activity aparece en la pantalla de bloqueo y en la Dynamic Island | Verificado en Simulador (15 de diciembre, capturas abajo). De la Dynamic Island, solo la presentación compacta |
| La Live Activity desaparece al detener o cerrar sesión | **Por verificar** (sin registro) |
| Tocar el widget o la Live Activity abre el reproductor | **Por verificar** (sin registro) |
| Live Activity creada desde un atajo, en segundo plano | **Por verificar** (el README de `vibra-ios` la lista como sin verificar) |

<img src="assets/widget-reproduciendo.png" alt="Pantalla de inicio con el widget de Vibra en estado Reproduciendo y la Live Activity compacta en la Dynamic Island" width="360">

*Reproduciendo, 15 de diciembre de 2026.* En la captura se ve que:

- El widget muestra la portada real, *Brooklyn Bridge to Chorus*, el artista, el álbum y el estado **Reproduciendo**.
- La **Dynamic Island** muestra la Live Activity en su presentación compacta: la portada a la izquierda y una onda de audio a la derecha.

<img src="assets/widget-en-pausa.png" alt="Pantalla de inicio con el widget de Vibra en estado En pausa y el icono de pausa en la Dynamic Island" width="360">

*En pausa, 15 de diciembre de 2026.* En la captura se ve que:

- El widget se recargó con la misma pista: ahora dice **En pausa** y su botón muestra el icono de reproducir.
- La Live Activity no terminó al pausar: se actualizó, y la Dynamic Island cambió la onda por el icono de pausa.

<img src="assets/live-activity-pantalla-bloqueo.png" alt="Pantalla de bloqueo con la Live Activity de Vibra: portada, título, barra de avance y controles" width="360">

*Pantalla de bloqueo, 15 de diciembre de 2026.* En la captura se ve que:

- La Live Activity muestra la portada real, el título completo, el artista y el álbum.
- A diferencia del widget, tiene **barra de avance**, que la app actualiza por tramos de 10 segundos.
- Los controles de transporte son solo visuales (sección 8).

## 8. Limitaciones y por verificar

- **Los controles son solo visuales.** Los iconos de anterior, reproducir y siguiente no hacen nada. Para que respondan harían falta `Button(intent:)` y App Intents.
- **Posible caso tras el límite de 8 horas.** `LiveActivityController` solo crea una actividad si `Activity.activities` está vacío y no mira `activityState`. Si la lista incluye una actividad que el sistema ya terminó, la app intentaría actualizarla en lugar de crear otra. Deducido del código; por verificar.
- **Si el sistema cierra la app mientras suena**, nadie actualiza el widget ni termina la Live Activity hasta el siguiente arranque, cuando `RootView` los limpia. La actividad se crea con `staleDate: nil`, así que tampoco se marca como desactualizada.
- **El avance de la Live Activity va a saltos** de unos 10 segundos. `ProgressView(timerInterval:)` permitiría una barra continua con menos actualizaciones.
- **Solo hay tamaño mediano** (`.systemMedium`).

## 9. Fuentes

Documentación de Apple, consultada el 2026-12-15:

- [Keeping a widget up to date](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date) (presupuesto, excepciones, políticas)
- [`WidgetCenter`](https://developer.apple.com/documentation/widgetkit/widgetcenter)
- [Configuring app groups](https://developer.apple.com/documentation/xcode/configuring-app-groups)
- [Displaying live data with Live Activities](https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities) (duración, 4 KB, 160 puntos, imágenes, red)
- [`Activity`](https://developer.apple.com/documentation/activitykit/activity) (inicio en primer plano)
- [`ActivityAttributes`](https://developer.apple.com/documentation/activitykit/activityattributes)
- [Starting and updating Live Activities with ActivityKit push notifications](https://developer.apple.com/documentation/activitykit/starting-and-updating-live-activities-with-activitykit-push-notifications) (tokens, canales, prioridades)

La versión mínima de push-to-start (iOS 17.2) es conocimiento general de la plataforma; la página consultada solo indica que no está disponible en 17.1 y anteriores.
