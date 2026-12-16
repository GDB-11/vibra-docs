# Investigación: App Intents

PBI VIBR2-1174 · Tarea VIBR2-1175 · Sprint 3 · Redactado el 2026-12-15

## 1. Resumen

App Intents permite que la app **declare en Swift qué sabe hacer y qué contenido tiene**, para que el sistema lo use sin pasar por la interfaz de la app. Son tres piezas:

| Pieza | Responde a | Analogía | En Vibra |
|---|---|---|---|
| `AppIntent` | ¿Qué puede **hacer** la app? | Un verbo | Reproducir, pausar, reproducir una canción, abrir una canción |
| `AppEntity` | ¿**Sobre qué** puede hacerlo? | Un sustantivo | `TrackEntity`: una canción del catálogo |
| `AppShortcutsProvider` | ¿**Cómo se pide** sin configurar nada? | Las frases | Tres atajos con frases en español |

Se escriben una vez y los consumen tres superficies: **Siri** (por voz), **Atajos** (como acciones) y **Spotlight** (como resultados de búsqueda).

App Intents no reproduce nada por sí mismo. Cada intent termina llamando al mismo [`PlaybackService`](../../vibra-ios/Packages/Playback/Sources/Playback/PlaybackService.swift) que usan las pantallas.

Estado en Vibra: **implementado, compila y sus pruebas automatizadas pasan, pero la ejecución de punta a punta no se pudo comprobar en el Simulador** (sección 7).

## 2. `AppIntent`

### 2.1 Qué es

Un tipo que adopta `AppIntent` describe una acción (iOS 16+). Tiene cuatro partes:

| Parte | Para qué | Ejemplo en `PlayTrackIntent` |
|---|---|---|
| `title`, `description` | Cómo se presenta en Atajos | `"Reproducir canción"` |
| `@Parameter` | Los datos que necesita. Si falta alguno, el sistema lo infiere o se lo pregunta al usuario **antes** de llamar a `perform()` | `track: TrackEntity` |
| `parameterSummary` | La frase con huecos que se ve en el editor de Atajos | `Reproducir [canción]` |
| `perform()` | Lo que hace. Devuelve un resultado, que puede incluir un diálogo que Siri lee | `"Suena {título}."` |

Versión reducida del intent de Vibra:

```swift
struct PlayTrackIntent: AudioPlaybackIntent {
    static let title: LocalizedStringResource = "Reproducir canción"

    @Parameter(title: "Canción")
    var track: TrackEntity

    @Dependency private var environment: AppEnvironment

    @MainActor
    func perform() async throws -> some IntentResult & ProvidesDialog {
        try await environment.requireSession()
        let selected = try await environment.track(for: track)
        let outcome = await PlaybackCommands(playback: environment.playback).play(selected)
        await PlaybackSurfaces.sync(with: environment.playback.nowPlaying)
        return .result(dialog: try outcome.dialog())
    }
}
```

### 2.2 Protocolos especializados

Hay protocolos que heredan de `AppIntent` y le dicen al sistema **qué clase** de acción es. Vibra usa dos:

| Protocolo | Qué le dice al sistema | Disponible | Intents de Vibra |
|---|---|---|---|
| `AudioPlaybackIntent` | Que la acción reproduce, pausa o cambia el audio, para que evite diálogos u otras experiencias que puedan interrumpirlo | iOS 17+ | `PlayIntent`, `PauseIntent`, `PlayTrackIntent` |
| `OpenIntent` | Que la acción abre un elemento concreto (`target`). **El sistema trae la app a primer plano**, y Spotlight puede rellenar `target` con la entidad que el usuario encontró | iOS 16+ | `OpenTrackIntent` |

La diferencia se nota en el uso: pedirle a Siri una canción no debería sacar al usuario de lo que está haciendo; tocar una canción en Spotlight sí debería llevarlo a Vibra.

### 2.3 Los intents de Vibra

| Intent | Parámetro | Exige sesión | Abre la app | Respuesta |
|---|---|---|---|---|
| `PlayIntent` | Ninguno | Sí | No | Reanuda la canción abierta. Si no hay ninguna, lo dice |
| `PauseIntent` | Ninguno | No | No | «En pausa.», o avisa de que no hay ninguna canción abierta |
| `PlayTrackIntent` | `TrackEntity` | Sí | No | Suena la pista, suena la vista previa, o avisa de que no hay acceso |
| `OpenTrackIntent` | `TrackEntity` | Sí | Sí | Sin diálogo: hace lo mismo que tocar la canción en una lista |

### 2.4 Cómo llega un intent al reproductor

El sistema es quien crea el intent, así que no se le pueden pasar dependencias por el inicializador. App Intents lo resuelve con `@Dependency`: la app **registra** el objeto y el intent **lo pide**.

Vibra registra su `AppEnvironment` en `VibraApp.init()`, **y no en una vista**, porque un atajo puede arrancar la app sin que se muestre ninguna pantalla.

```mermaid
sequenceDiagram
    participant S as Siri o Atajos
    participant I as PlayTrackIntent
    participant Q as TrackEntityQuery
    participant C as PlaybackCommands
    participant P as PlaybackService
    participant B as Backend
    S->>Q: ¿qué canción es este ID?
    Q-->>S: TrackEntity
    S->>I: perform()
    I->>I: ¿hay sesión?
    I->>C: play(track)
    C->>P: play + waitUntilLoaded
    P->>B: GET /v1/tracks/{id}/stream
    alt 200
        B-->>P: URL firmada
        C-->>I: .playing
    else 403 con previewUrl
        B-->>P: vista previa
        C->>P: play(isPreview: true)
        C-->>I: .preview
    else 403 sin previewUrl
        C-->>I: .locked
    end
    I->>I: sincroniza widget y Live Activity
    I-->>S: diálogo en texto o voz
```

Tres decisiones de diseño que se ven en el diagrama:

- **El intent espera el resultado.** En una pantalla, pulsar reproducir puede ser «disparar y olvidar», porque la interfaz se actualizará sola. Siri necesita saber qué decir, así que [`PlaybackCommands`](../../vibra-ios/Packages/Playback/Sources/Playback/PlaybackCommands.swift) espera a que termine la carga y devuelve un `Outcome`.
- **El acceso lo decide el backend** ([decisión 009](../decisions/009-entitlements-backend.md)). El intent no comprueba suscripciones ni compras: pide la pista y cuenta lo que respondió. Ante un bloqueo pone la vista previa, sin abrir el muro de pago.
- **El widget y la Live Activity se sincronizan a mano** ([`PlaybackSurfaces`](../../vibra-ios/Vibra/Intents/PlaybackSurfaces.swift)). Normalmente lo hacen tareas de `RootView`, que no se ejecutan si no hay interfaz.

## 3. `AppEntity`

### 3.1 Qué es

Un tipo que representa **un objeto de la app que el sistema puede nombrar, mostrar y guardar**. Necesita:

| Requisito | Para qué | En `TrackEntity` |
|---|---|---|
| `id` estable | Atajos guarda el identificador, no el objeto | El UUID público de la API, como `String` |
| `typeDisplayRepresentation` | Cómo se llama el tipo | «Canción» |
| `displayRepresentation` | Cómo se ve cada instancia | Título, y debajo «artista — álbum» |
| `defaultQuery` | Cómo encontrar instancias | `TrackEntityQuery` |

`TrackEntity` **no es** el modelo `Track` de `Domain`. Es una proyección con cuatro campos de texto, lo justo para mostrarla. Así `Domain` sigue sin dependencias y no necesita importar AppIntents.

### 3.2 La consulta

La entidad describe el dato; la **consulta** sabe traerlo. `TrackEntityQuery` adopta `EntityStringQuery`, que añade la búsqueda por texto a las dos operaciones básicas:

| Método | Cuándo lo llama el sistema | Qué hace Vibra |
|---|---|---|
| `entities(for:)` | Tiene IDs guardados y necesita los objetos, por ejemplo al ejecutar un atajo creado hace días | Pide cada pista al backend. Las que ya no existen se omiten, como pide Apple |
| `suggestedEntities()` | Va a mostrar un selector y quiere opciones iniciales | Pide la lista de pistas, hasta 10 páginas |
| `entities(matching:)` | El usuario escribió o dijo un texto | Filtra esa misma lista por título o artista, con `localizedStandardContains` (sin distinguir mayúsculas ni tildes) |

Sin sesión, `entities(for:)` y `suggestedEntities()` devuelven una lista vacía.

### 3.3 `IndexedEntity`

`TrackEntity` adopta además `IndexedEntity` (iOS 18+), que es lo que permite **donar la entidad al índice de Spotlight** (sección 5.3).

## 4. `AppShortcutsProvider`

### 4.1 Qué es

Un intent por sí solo es una pieza para que el usuario monte su propio atajo. `AppShortcutsProvider` los convierte en **App Shortcuts**: atajos ya montados, disponibles desde que se instala la app, sin que el usuario configure nada.

Cada `AppShortcut` une un intent con sus frases, un título corto y un SF Symbol.

### 4.2 Los de Vibra

| Atajo | Frases en español | Frases en inglés |
|---|---|---|
| Reproducir | «Reproducir en Vibra», «Reanudar Vibra», «Continuar la música en Vibra» | «Play Vibra», «Resume Vibra», «Continue the music in Vibra» |
| Pausar | «Pausar Vibra», «Pausar la música en Vibra» | «Pause Vibra», «Pause the music in Vibra» |
| Reproducir canción | «Reproducir una canción en Vibra», «Reproducir *{canción}* en Vibra», «Pon *{canción}* en Vibra» | «Play a song in Vibra», «Play *{song}* in Vibra», «Put on *{song}* in Vibra» |

Las frases en español están en [`VibraShortcuts.swift`](../../vibra-ios/Vibra/Intents/VibraShortcuts.swift) y sus traducciones en [`AppShortcuts.xcstrings`](../../vibra-ios/Vibra/AppShortcuts.xcstrings). `OpenTrackIntent` no tiene atajo: existe para Spotlight.

### 4.3 Reglas de las frases

- **Toda frase incluye el nombre de la app**, con el token `\(.applicationName)`. Es lo que distingue «pon X en Vibra» de «pon X» en otra app de música.
- **Una frase puede llevar un parámetro**, como `\(\.$track)`. Los valores que Siri puede reconocer ahí salen de la consulta de la entidad.
- **Cuando esos valores cambian hay que avisar**, con `updateAppShortcutParameters()`. Vibra lo llama cada vez que rehace el índice: al iniciar sesión y al cerrarla.

## 5. Integración con Siri, Atajos y Spotlight

### 5.1 Comparación

| | Siri | Atajos | Spotlight |
|---|---|---|---|
| Cómo lo usa la persona | Dice una frase | Toca un atajo o lo combina con otras acciones | Escribe el nombre de una canción |
| Qué pieza lo habilita | `AppShortcutsProvider` | `AppIntent` (acciones) y `AppShortcutsProvider` (atajos listos) | `IndexedEntity` + `OpenIntent` |
| De dónde salen las canciones | Consulta + `updateAppShortcutParameters()` | `suggestedEntities()` y `entities(matching:)` | Del índice de Core Spotlight, **rellenado de antemano por la app** |
| Qué se ejecuta | `perform()` del intent | `perform()` del intent | `perform()` de `OpenTrackIntent` |
| ¿Abre la app? | No | No | Sí |
| Cómo ve el resultado | Diálogo hablado | Diálogo en pantalla | La app, sonando |

### 5.2 Siri y Atajos: se resuelve al momento

No hay que publicar los intents en ningún servidor. **El compilador extrae la información** de los tipos al compilar, y el sistema la lee de la app instalada. Los datos (qué canciones hay) se piden cuando hacen falta, a través de la consulta.

### 5.3 Spotlight: se indexa por adelantado

Spotlight funciona al revés: no le pregunta a la app mientras el usuario escribe. **La app tiene que haber entregado antes las entidades** al índice. Eso obliga a gestionar su ciclo de vida, que en Vibra va ligado a la sesión ([`TrackSpotlightIndex`](../../vibra-ios/Vibra/Intents/TrackSpotlightIndex.swift)):

```mermaid
stateDiagram-v2
    [*] --> Vacio
    Vacio --> Indexado: entra a la app con sesión / indexAppEntities
    Indexado --> Indexado: nueva entrada con sesión / borrar y volver a indexar
    Indexado --> Vacio: cierre de sesión o sesión caducada / deleteAppEntities
```

- Se indexa **solo con sesión iniciada** y se borra al cerrarla o si caducó con la app cerrada.
- Si falla la descarga del catálogo, **se conserva el índice anterior**.
- Si falla Core Spotlight, la app sigue igual: la búsqueda del sistema es un extra.

## 6. Dónde está en el código

Revisado en el commit `a7f7a91` de `vibra-ios`.

| Concepto | Archivo |
|---|---|
| Los cuatro intents y sus errores | [`PlaybackIntents.swift`](../../vibra-ios/Vibra/Intents/PlaybackIntents.swift) |
| `AppEntity`, `IndexedEntity` y la consulta | [`TrackEntity.swift`](../../vibra-ios/Vibra/Intents/TrackEntity.swift) |
| `AppShortcutsProvider` y frases en español | [`VibraShortcuts.swift`](../../vibra-ios/Vibra/Intents/VibraShortcuts.swift) |
| Frases en inglés | [`AppShortcuts.xcstrings`](../../vibra-ios/Vibra/AppShortcuts.xcstrings) |
| Índice de Spotlight | [`TrackSpotlightIndex.swift`](../../vibra-ios/Vibra/Intents/TrackSpotlightIndex.swift) |
| Cuándo se indexa y se borra | [`RootView.swift`](../../vibra-ios/Vibra/RootView.swift) |
| Registro de la dependencia | [`VibraApp.swift`](../../vibra-ios/Vibra/VibraApp.swift) |
| Sincronización del widget y la Live Activity | [`PlaybackSurfaces.swift`](../../vibra-ios/Vibra/Intents/PlaybackSurfaces.swift) |
| Órdenes que esperan el resultado | [`PlaybackCommands.swift`](../../vibra-ios/Packages/Playback/Sources/Playback/PlaybackCommands.swift) |
| Pruebas | [`PlaybackCommandsTests.swift`](../../vibra-ios/Packages/Playback/Tests/PlaybackTests/PlaybackCommandsTests.swift) |

## 7. Limitaciones encontradas en el Simulador

Pruebas propias del **12 de diciembre de 2026, Simulador con iOS 26.5**, registradas en el [README de `vibra-ios`](../../vibra-ios/README.md#atajos-siri-y-spotlight).

### 7.1 Los atajos aparecen, pero no se ejecutan

- **Qué se hizo:** instalar Vibra en el Simulador, abrir la app Atajos y ejecutar uno de sus atajos.
- **Qué se esperaba:** que se llamara a `perform()`.
- **Qué pasó:** los tres atajos aparecen, pero al ejecutarlos sale `Unable to run App Shortcut` y la consola muestra:

  ```text
  Attempted to fetch Auto Shortcuts, but couldn't find the AppShortcutsProvider
  ```

- **Causa probable:** un fallo del Simulador y no de Vibra. Hay un [informe en los foros de Apple](https://developer.apple.com/forums/thread/836585) (junio de 2026, FB23504349) con el mismo error y el mismo mensaje de consola, **reproducido con el proyecto de ejemplo de Apple**, en los simuladores de iOS 26.5 a 27.0 beta 2. Al consultarlo no tenía respuesta visible de Apple.

### 7.2 Spotlight no indexa

- **Qué se esperaba:** encontrar las canciones en Spotlight tras iniciar sesión.
- **Qué pasó:** el indexado falla con `CSIndexErrorDomain -1000`, identificado como *índice no disponible*, y las canciones no aparecen. Sin índice tampoco se puede llegar a `OpenTrackIntent`.
- **Alcance:** Apple documenta el caso `indexUnavailableError` («The indexer is unavailable»), aunque su página no publica los valores numéricos. No se determinó la causa, ni se comprobó en otra versión del Simulador o en un dispositivo.

### 7.3 Qué se pudo comprobar y qué no

| Comprobación | Estado |
|---|---|
| El código compila | Verificado |
| Lógica de reproducir, vista previa, bloqueo, fallo, pausar y reanudar | Verificado con pruebas automatizadas, con dobles (`PlaybackCommandsTests`) |
| Los tres atajos aparecen en la app Atajos | Verificado en Simulador |
| Ejecutar un atajo desde la app Atajos | **Bloqueado en el Simulador** (7.1) |
| Encontrar una canción en Spotlight y abrirla | **Bloqueado en el Simulador** (7.2) |
| Invocar las frases con Siri | **Por verificar** |
| Ejecutar un atajo con la app cerrada (arranque en segundo plano) | **Por verificar** |
| Live Activity creada desde un atajo | **Por verificar** |

Las pruebas automatizadas cubren `PlaybackCommands`. **No cubren** los intents en sí, `TrackEntityQuery`, `TrackSpotlightIndex` ni la integración con el sistema.

### 7.4 Qué implica

- **Para la demo:** no conviene depender de ejecutar un atajo en vivo en el Simulador de iOS 26.5. Lo que sí se puede enseñar es que los atajos aparecen en la app Atajos, el código y las pruebas.
- **Para cerrar lo pendiente:** el paso siguiente es repetir las pruebas en un iPhone físico o en un Simulador con un runtime no afectado.

## 8. Otras limitaciones del diseño

Deducidas leyendo el código; no se han observado en ejecución.

- **«Reproducir» no recupera la última canción.** Reanuda la que está abierta en `PlaybackService`, que vive en memoria. Si el sistema arranca la app para atender el atajo, no hay ninguna y la respuesta es «No hay ninguna canción abierta en Vibra».
- **Solo se indexan y sugieren las primeras 10 páginas** de la lista de pistas (`allTracks(maxPages: 10)`). Con un catálogo mayor, el resto no aparecería en Spotlight ni en el selector.
- **La búsqueda de la consulta filtra en el dispositivo** esa misma lista. El comentario del código dice que el backend aún no tiene búsqueda, pero `GET /v1/search` se añadió en este sprint: `entities(matching:)` podría usarla y quitar el límite para este caso.
- **El índice no sigue los cambios del catálogo en tiempo real.** Una canción ingerida con la app abierta no llega a Spotlight hasta la siguiente vez que se rehace el índice.
- **Los controles del widget y de la Live Activity no usan estos intents.** Siguen siendo solo visuales (ver [WidgetKit y ActivityKit](widgetkit-activitykit.md), sección 8).

## 9. Fuentes

Documentación de Apple, consultada el 2026-12-15:

- [`AppIntent`](https://developer.apple.com/documentation/appintents/appintent)
- [`AppEntity`](https://developer.apple.com/documentation/appintents/appentity)
- [`EntityQuery`](https://developer.apple.com/documentation/appintents/entityquery) y [`EntityStringQuery`](https://developer.apple.com/documentation/appintents/entitystringquery)
- [`IndexedEntity`](https://developer.apple.com/documentation/appintents/indexedentity)
- [App Shortcuts](https://developer.apple.com/documentation/appintents/app-shortcuts), [`AppShortcutsProvider`](https://developer.apple.com/documentation/appintents/appshortcutsprovider) y [`AppShortcut`](https://developer.apple.com/documentation/appintents/appshortcut)
- [`AudioPlaybackIntent`](https://developer.apple.com/documentation/appintents/audioplaybackintent)
- [`OpenIntent`](https://developer.apple.com/documentation/appintents/openintent)
- [`AppDependency`](https://developer.apple.com/documentation/appintents/appdependency)
- [`CSIndexError.Code`](https://developer.apple.com/documentation/corespotlight/csindexerror/code)

Apple Developer Forums:

- [Unable to run App Shortcut: App Shortcuts cannot run on iOS Simulator 26.5 through 27.0 beta 2](https://developer.apple.com/forums/thread/836585)

La regla de incluir el nombre de la app en cada frase y el papel de `updateAppShortcutParameters()` son conocimiento general de la plataforma; las páginas consultadas no los describen.
