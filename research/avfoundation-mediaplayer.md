# Investigación: AVFoundation y MediaPlayer

PBI VIBR2-1170 · Tarea VIBR2-1171 · Sprint 3 · Redactado el 2026-12-15

## 1. Resumen

Reproducir música en iOS reparte el trabajo entre cuatro piezas:

| Pieza | Framework | Responde a | En Vibra |
|---|---|---|---|
| `AVAudioSession` | AVFAudio | ¿Cómo convive mi audio con el resto del sistema? | Categoría `.playback`, interrupciones, cambios de ruta |
| `AVPlayer` + `AVPlayerItem` | AVFoundation | ¿Qué suena y en qué posición va? | FLAC remoto con URL firmada, FLAC descargado o vista previa AAC de 30 s |
| `MPNowPlayingInfoCenter` | MediaPlayer | ¿Qué muestra el sistema? | Título, artista, álbum, duración y posición |
| `MPRemoteCommandCenter` | MediaPlayer | ¿Qué hago cuando me controlan desde fuera? | Reproducir, pausar, alternar y mover la posición |

Las cuatro son de ámbito global o dependen de algo que lo es: hay una sesión de audio por app, un centro de Now Playing y un centro de comandos. Esa es la raíz de la decisión de tener **un solo reproductor, fuera de las vistas** (sección 5).

## 2. Ciclo de vida de `AVAudioSession`

### 2.1 Por qué hay que configurarla

Toda app de iOS nace con una sesión por defecto que no sirve para un reproductor de música:

| Situación | Sesión por defecto | Categoría `.playback` |
|---|---|---|
| Interruptor de silencio activado | El audio se silencia | Sigue sonando |
| Se bloquea la pantalla | El audio se silencia | Sigue sonando, **si** además `UIBackgroundModes` incluye `audio` |
| La app pasa a segundo plano | No sigue sonando | Sigue sonando, con la misma condición |
| Otra app está reproduciendo | La interrumpe | La interrumpe (no es mezclable, salvo con `.mixWithOthers`) |

Hacen falta **las dos cosas**: la categoría en código y el modo de fondo en el `Info.plist`. Vibra declara el modo en [`Vibra-Info.plist`](../../vibra-ios/Config/Vibra-Info.plist).

### 2.2 Estados

```mermaid
stateDiagram-v2
    [*] --> Inactiva
    Inactiva --> Activa: setCategory(.playback) + setActive(true)
    Activa --> Interrumpida: interruptionNotification .began
    Interrumpida --> Activa: .ended con .shouldResume + setActive(true)
    Interrumpida --> EnPausa: .ended sin .shouldResume
    EnPausa --> Activa: el usuario pulsa reproducir + setActive(true)
    Activa --> Inactiva: setActive(false, .notifyOthersOnDeactivation)
```

`EnPausa` no es un estado de la API: representa que la interrupción terminó y la app decide no sonar hasta que el usuario lo pida.

### 2.3 Cada fase en Vibra

| Fase | Qué pide iOS | Qué hace Vibra |
|---|---|---|
| Configurar y activar | Fijar la categoría. Apple recomienda **aplazar la activación hasta que vaya a sonar algo**, para no cortar antes de tiempo la música de otra app | `activate()` se llama cuando ya se tiene la URL, justo antes de cargar el audio. Abrir la app o navegar no corta nada |
| Sonar | Nada más | `AVPlayer` reproduce |
| Pausa del usuario | Nada obligatorio | Pausa el `AVPlayer`; la sesión sigue activa para poder reanudar desde la pantalla de bloqueo |
| Empieza una interrupción (llamada, Siri, alarma) | El sistema detiene el audio y avisa | Pasa a pausa y recuerda si estaba sonando |
| Termina la interrupción | El sistema sugiere, o no, reanudar con `.shouldResume`. El aviso de fin **puede no llegar** | Reanuda solo si se cumplen tres cosas: llegó `.shouldResume`, estaba sonando antes y el usuario no pausó entretanto |
| Reanudar | Volver a activar la sesión | `resume()` llama otra vez a `activate()` |
| Termina la pista | Nada obligatorio | Queda en pausa al final. **No** desactiva la sesión |
| Detener | `setActive(false)`; con `.notifyOthersOnDeactivation` las otras apps saben que pueden volver | `stop()` borra Now Playing, deshabilita los comandos y desactiva la sesión con esa opción |

### 2.4 Nota sobre iOS 27

Desde iOS 27, Apple modela las interrupciones con notificaciones nuevas de ciclo de vida (activación, desactivación con su motivo y sugerencia de reanudar) y las recomienda para código nuevo, porque no se desincronizan cuando falta el aviso de fin. Para apps que se despliegan en iOS 26 o anterior, indica observar `interruptionNotification`. Vibra tiene iOS 26.5 como mínimo, así que usa esta última; subir el mínimo a 27 sería el momento de migrar.

## 3. HLS frente a descarga progresiva

### 3.1 Cómo funciona cada una

- **Descarga progresiva:** un solo archivo por HTTP. `AVPlayer` empieza a sonar antes de tenerlo entero y pide con `Range: bytes=…` la parte que necesita, también al mover la posición. El servidor responde `206 Partial Content`.
- **HLS (HTTP Live Streaming):** el contenido se corta en segmentos cortos y se publica una lista `.m3u8` que los enumera. El reproductor lee la lista y pide los segmentos en orden; si hay varias calidades, cambia entre ellas según la red.

```mermaid
flowchart LR
    subgraph P["Descarga progresiva (Vibra)"]
        A1[AVPlayer] -->|"GET pista.flac<br>Range: bytes=a-b"| B1[Worker + R2]
        B1 -->|206 + bytes| A1
    end
    subgraph H["HLS"]
        A2[AVPlayer] -->|1. GET indice.m3u8| B2[CDN]
        B2 -->|lista de calidades y segmentos| A2
        A2 -->|2. GET seg0.m4s, seg1.m4s, …| B2
    end
```

### 3.2 Comparación

| Aspecto | Descarga progresiva | HLS |
|---|---|---|
| Preparar el contenido | Nada: se sube el `.flac` tal cual | Segmentar y generar listas. FLAC se admite, pero **debe ir en fMP4** |
| Archivos por pista | 1 | Muchos, más las listas |
| Requisito del servidor | Peticiones de rango | Servir archivos estáticos |
| Empezar a sonar | Depende del bitrate del archivo | Rápido, sobre todo con una variante ligera |
| Mover la posición | Otra petición de rango | Pedir el segmento correspondiente |
| Red inestable | Se queda esperando búfer | Puede bajar de calidad |
| Directos | No es adecuado | Sí |
| URL firmadas | Una firma por pista | Hay que autorizar la lista **y cada segmento** |
| Cifrado / DRM | No incluido | Contemplado (incluido FairPlay) |
| Descarga sin conexión | `URLSession` normal | `AVAssetDownloadURLSession` |

### 3.3 Por qué Vibra usa descarga progresiva

- El catálogo es pequeño y hay **una sola calidad** (FLAC para todos, [decisión 004](../decisions/004-audio-format-flac.md)), así que la principal ventaja de HLS, cambiar de calidad, no se aprovecharía.
- La firma queda simple: el backend entrega una URL por pista y el Worker valida esa URL ([decisión 003](../decisions/003-audio-storage-cdn.md)).
- La ingesta no necesita segmentar, y las descargas sin conexión son un archivo.
- El riesgo principal se comprobó pronto: `AVPlayer` reproduce y mueve la posición en un FLAC remoto con URL firmada (spike del 26 de noviembre).

El coste: un FLAC pesa mucho (el de prueba, de 5:09, ocupa unos 37 MB, alrededor de 960 kbps) y no hay calidad alternativa si la red empeora. Para una app publicada y usada con datos móviles, HLS con variantes AAC sería la opción razonable. En Vibra, HLS sigue como *Idea*.

## 4. Rutas de audio: AirPods y Bluetooth

### 4.1 Qué es una ruta

La ruta es el conjunto de entradas y salidas en uso: altavoz, auriculares con cable, AirPods, un parlante Bluetooth, AirPlay. **La elige el sistema** (o el usuario, desde el Centro de control); la app reproduce igual y se entera de los cambios. La ruta actual se lee en `AVAudioSession.sharedInstance().currentRoute`.

### 4.2 Perfiles de Bluetooth

| Perfil | Para qué | Calidad | Puerto en iOS |
|---|---|---|---|
| **A2DP** | Música. Solo salida | Estéreo, mayor ancho de banda | `.bluetoothA2DP` |
| **HFP** | Llamadas. Entrada y salida | Voz, bastante menor | `.bluetoothHFP` |
| **LE** | Dispositivos Bluetooth Low Energy | Depende del dispositivo | `.bluetoothLE` |

Con `.playback`, iOS enruta a A2DP automáticamente: **no hace falta ninguna opción** para sonar en AirPods o en un parlante. `.allowBluetoothA2DP` es para categorías que también graban (`.playAndRecord`).

Bluetooth recodifica el audio (normalmente a AAC en AirPods), así que **el FLAC no llega sin pérdida a unos AirPods por Bluetooth**. La app entrega lossless; el último tramo depende de la ruta.

### 4.3 Cambios de ruta

iOS publica `AVAudioSession.routeChangeNotification` con el motivo:

| Qué pasa | Motivo | Comportamiento esperado | En Vibra |
|---|---|---|---|
| Se conectan unos AirPods | `.newDeviceAvailable` | Seguir sonando, ahora en privado | No hace nada; el sistema redirige |
| Se desconectan, se quedan sin batería o salen de alcance | `.oldDeviceUnavailable` | **Pausar**, para no sonar de golpe por el altavoz | Pausa y no reanuda solo |
| Se reconectan | `.newDeviceAvailable` | No empezar a sonar por sí solo | No reanuda |
| Cambia la categoría u otra configuración | `.categoryChange`, `.routeConfigurationChange`, etc. | Normalmente nada | Se ignora |

`AVPlayer` ya se pausa por sí mismo al desconectar unos auriculares. Vibra observa igualmente la notificación porque su propio estado (`isPlaying`, botón, pantalla de bloqueo) tiene que quedar en pausa también.

### 4.4 Controles de los auriculares

Tocar el vástago de unos AirPods o el botón de unos auriculares no llega como evento de audio: llega por `MPRemoteCommandCenter`, igual que la pantalla de bloqueo. Por eso el mismo código atiende ambos. Siguiente y anterior están deshabilitados en Vibra porque todavía no hay cola de reproducción.

## 5. Por qué el reproductor vive fuera de las vistas

`PlaybackService` se crea una vez, en la raíz de composición ([`AppEnvironment.swift`](../../vibra-ios/Vibra/AppEnvironment.swift)), y se inyecta. Ninguna vista ni ViewModel posee un `AVPlayer`.

| Razón | Qué pasaría con el reproductor dentro de una vista |
|---|---|
| **Vidas distintas.** Una vista de SwiftUI es un valor que se recrea constantemente, y su `@State` desaparece cuando la vista sale de la jerarquía. Una canción dura minutos | Cambiar de pestaña o cerrar la pantalla del reproductor cortaría la música |
| **En segundo plano no hay pantalla.** La música sigue con la app minimizada o el teléfono bloqueado | La lógica de interrupciones y de comandos dependería de una vista que nadie está mostrando |
| **Los recursos del sistema son únicos.** Sesión de audio, Now Playing y comandos remotos son globales | Dos pantallas con su propio reproductor sonarían a la vez, se pisarían los metadatos y registrarían los comandos por duplicado |
| **Hay muchos clientes.** Mini reproductor, pantalla completa, listas, Live Activity, widget, Siri y Atajos | Cada uno tendría su copia del estado. Siri y Atajos pueden pedir música sin que se haya abierto ninguna pantalla ([`PlaybackCommands`](../../vibra-ios/Packages/Playback/Sources/Playback/PlaybackCommands.swift)) |
| **Regla de arquitectura.** Una feature no importa a otra ([decisión 008](../decisions/008-ios-mvvm-local-packages.md)) | Home, Search, Library y Player tendrían que conocerse entre sí para compartir la reproducción |
| **Se puede probar.** Motor, sesión, Now Playing y comandos entran como protocolos | Probar «al desconectar los auriculares se pausa» exigiría montar UI y usar `AVPlayer` de verdad |

El flujo queda en un solo sentido:

```mermaid
flowchart TD
    V["Vistas y ViewModels"] -->|intenciones: play, pausa| S["PlaybackService<br>(@MainActor, @Observable)"]
    R["Pantalla de bloqueo, Centro de control, AirPods"] -->|comandos remotos| S
    I["Llamadas, Siri, cambios de ruta"] -->|eventos de sesión| S
    S -->|cargar, play, pause, seek| P["AVPlayer"]
    S -->|metadatos| N["MPNowPlayingInfoCenter"]
    S -->|estado observable: nowPlaying, issue| V
```

## 6. Dónde está en el código

Fuentes en [`vibra-ios/Packages/Playback/Sources/Playback/`](../../vibra-ios/Packages/Playback/Sources/Playback/), revisadas en el commit `a7f7a91`.

| Concepto | Archivo |
|---|---|
| Reproductor único, intención del usuario, reacción a eventos | [`PlaybackService.swift`](../../vibra-ios/Packages/Playback/Sources/Playback/PlaybackService.swift) |
| Envoltorio de `AVPlayer` | [`AudioEngine.swift`](../../vibra-ios/Packages/Playback/Sources/Playback/AudioEngine.swift) |
| Categoría, activación, interrupciones y cambios de ruta | [`AudioSessionController.swift`](../../vibra-ios/Packages/Playback/Sources/Playback/AudioSessionController.swift) |
| `MPNowPlayingInfoCenter` | [`NowPlayingInfoPublisher.swift`](../../vibra-ios/Packages/Playback/Sources/Playback/NowPlayingInfoPublisher.swift) |
| `MPRemoteCommandCenter` | [`RemoteCommandController.swift`](../../vibra-ios/Packages/Playback/Sources/Playback/RemoteCommandController.swift) |
| Órdenes para Siri y Atajos | [`PlaybackCommands.swift`](../../vibra-ios/Packages/Playback/Sources/Playback/PlaybackCommands.swift) |
| Pruebas con dobles | [`PlaybackServiceTests.swift`](../../vibra-ios/Packages/Playback/Tests/PlaybackTests/PlaybackServiceTests.swift), [`PlaybackCommandsTests.swift`](../../vibra-ios/Packages/Playback/Tests/PlaybackTests/PlaybackCommandsTests.swift) |

## 7. Evidencia propia

Tomada de las notas de los Sprints 1 y 2 (26 de noviembre a 5 de diciembre) y de comprobaciones manuales confirmadas por el autor el 15 de diciembre. No se ejecutó nada al redactar este documento.

| Comprobación | Estado |
|---|---|
| FLAC remoto por URL prefirmada de R2, con dos saltos de posición | Verificado en Simulador (26 de noviembre) |
| FLAC remoto por el Worker de Cloudflare con firma HMAC, con saltos a ~75 % y ~25 % | Verificado en Simulador de Run.cloud (26 de noviembre) |
| Reproducción completa de una pista con acceso concedido por el backend | Verificado en Simulador (5 de diciembre) |
| Vista previa AAC de 30 s servida desde Cloudflare | Verificado en Simulador (5 de diciembre) |
| URL expirada durante la reproducción (URL directa de S3) | Observado: los saltos funcionaron; en reproducción continua solo llegó hasta lo que había en búfer |
| Audio en segundo plano | Verificado a mano por el autor, sin problemas (confirmado el 15 de diciembre) |
| Controles y metadatos en pantalla de bloqueo y Centro de control | Verificado a mano por el autor, sin problemas (confirmado el 15 de diciembre) |
| Interrupción real (llamada, Siri) | Verificado a mano por el autor, sin problemas (confirmado el 15 de diciembre). Hay además pruebas unitarias que simulan el evento |
| Desconexión de auriculares o AirPods | Verificado a mano por el autor, sin problemas (confirmado el 15 de diciembre). Hay además pruebas unitarias que simulan el evento |
| Salida por un parlante Bluetooth | Verificado a mano por el autor, sin problemas (confirmado el 15 de diciembre) |

## 8. Limitaciones y por verificar

- **No hay recuperación en la misma posición.** Si el elemento falla, por ejemplo por una URL expirada, se avisa y al pulsar reproducir se pide otra URL y la pista empieza desde el principio.
- **Una espera por falta de datos no se trata.** `AudioEngine` detecta el fin y el fallo del elemento, pero no observa `timeControlStatus`. La app puede mostrar «reproduciendo» sin que suene nada, y Now Playing seguiría publicado con velocidad 1. Deducido del código; el autor no encontró problemas al probarlo a mano.
- **No se observa `mediaServicesWereResetNotification`.** Si iOS reinicia sus servicios de audio, habría que recrear el reproductor y volver a configurar la sesión. Caso raro; el autor no encontró problemas al verificarlo.
- **Al terminar una pista la sesión sigue activa** hasta que se llama a `stop()`, así que la música de otra app que Vibra interrumpió no recibe el aviso para volver en ese momento.
- **No hay cola:** siguiente y anterior están deshabilitados.
- **Now Playing no incluye carátula** (`MPMediaItemPropertyArtwork`).
- **No hay selector de ruta dentro de la app** (`AVRoutePickerView`); se usa el del Centro de control.

## 9. Fuentes

Consultadas el 2026-12-15:

- [`AVAudioSession`](https://developer.apple.com/documentation/avfaudio/avaudiosession)
- [Categoría `.playback`](https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/playback)
- [Handling audio interruptions](https://developer.apple.com/documentation/avfaudio/handling-audio-interruptions)
- [Responding to audio route changes](https://developer.apple.com/documentation/avfaudio/responding-to-audio-route-changes)
- [`allowBluetoothA2DP`](https://developer.apple.com/documentation/avfaudio/avaudiosession/categoryoptions-swift.struct/allowbluetootha2dp)
- [`AVPlayer`](https://developer.apple.com/documentation/avfoundation/avplayer)
- [`AVAssetDownloadURLSession`](https://developer.apple.com/documentation/avfoundation/avassetdownloadurlsession)
- [HTTP Live Streaming](https://developer.apple.com/documentation/http-live-streaming)
- [HLS Authoring Specification for Apple Devices](https://developer.apple.com/documentation/http-live-streaming/hls-authoring-specification-for-apple-devices) (requisito 2.25: FLAC en fMP4)
- [`MPNowPlayingInfoCenter`](https://developer.apple.com/documentation/mediaplayer/mpnowplayinginfocenter)
- [`MPRemoteCommandCenter`](https://developer.apple.com/documentation/mediaplayer/mpremotecommandcenter)
- [`AVRoutePickerView`](https://developer.apple.com/documentation/avkit/avroutepickerview)

El detalle sobre el códec con el que se transmite a AirPods y el comportamiento ante `mediaServicesWereResetNotification` fueron verificados por el autor; no proceden de las páginas de Apple enlazadas arriba.
