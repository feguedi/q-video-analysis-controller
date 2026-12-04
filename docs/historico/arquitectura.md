# Arquitectura — q-video-analysis-controller

> Estado del documento: análisis del repositorio al commit `9b3fa27` (rama `master` + trabajo en curso).
> Idioma: español. Este documento tiene dos partes: **(A) lo que existe hoy** y **(B) la arquitectura objetivo propuesta**.
>
> ⚠️ **Decisiones posteriores** (ver [`decisiones.md`](decisiones.md)): Qt 6.8 LTS + MinGW; SDL para el mando (con perfil por tipo de mando); "keyframes" = **segmentos In/Out** (reemplaza a `MarkerModel`); persistencia en **SQLite** (reemplaza al JSON sidecar de `ProjectStore`); nuevos módulos **Transcoder/ClipExporter** y **Playlist**; control de velocidad analógico por gatillos con retroceso emulado; teclado físico para texto; escenario 16:9 con letterbox. La sección B.7 (keyframes) y el mapa de la B.5 quedan superados por esas decisiones.

## 0. Objetivo del producto

Software de escritorio en **Qt** para **analizar videos** (keyframes/marcadores, zoom in/out, avance cuadro a cuadro, velocidad variable) cuya **interfaz completa se opera con un mando** de consola (Xbox 360/One/Series, PlayStation DualShock/DualSense y clones con el mapa estándar). Teclado y ratón son secundarios. Inspirado en el proyecto en Rust de Oliver Braunsdorf (según `README.md`).

Sin sistema de diseño propio: se usa el estilo por defecto de Qt (ver §B.6).

---

# A. Estado actual (lo que existe hoy)

## A.1 Estructura del repositorio

```
q-video-analysis-controller/
├── q-video-analysis-controller.pro   # qmake: TEMPLATE = subdirs, VACÍO (no lista subproyectos)
├── LICENSE                           # GPL v3
├── README.md                         # 1 línea
├── ui/                               # Plantilla de Qt Creator (Hello World), CMake
│   ├── CMakeLists.txt
│   ├── main.cpp                      # QQmlApplicationEngine + QTranslator (es_MX)
│   ├── main.qml                      # Window 640x480 "Hello World"
│   ├── qml.qrc
│   └── ui_es_MX.ts                   # traducciones vacías
├── VideoPlayer/                      # Copia del ejemplo "qml player" de QtAVPlayer
│   ├── CMakeLists.txt
│   ├── main.cpp                      # reproductor + overlay de FPS
│   ├── main.qml                      # VideoOutput + monitor de FPS
│   └── qml.qrc
└── libs/QtAVPlayer/                  # Librería de terceros vendida (código fuente, ~95 archivos)
    └── QtAVPlayer.cmake              # módulo CMake para compilarla dentro del proyecto
```

## A.2 Componentes

### `libs/QtAVPlayer` (terceros, no tocar)
Reproductor basado en **FFmpeg** (libavcodec/format/filter/…) con integración a Qt. Piezas relevantes para este proyecto:

| Capacidad | API en `qavplayer.h` | Uso previsto |
|---|---|---|
| Abrir archivo/URL | `setSource()` | Cargar clip |
| Reproducir/pausar | `play()`, `pause()`, `stop()` | Transporte |
| Saltar a posición | `seek(qint64 ms)`, `isSeekable()` | Keyframes, scrubbing |
| Cuadro a cuadro | `stepForward()`, `stepBackward()` | Análisis fino |
| Velocidad | `setSpeed(qreal)` | Cámara lenta / rápida |
| Posición/duración | `position()`, `durationChanged` | Línea de tiempo |
| Filtros FFmpeg | `setFilter()`, `setFilters()` | Posible zoom/crop por filtro (ver §B.4) |
| Frames decodificados | señal `videoFrame(QAVVideoFrame)` | Pintar y/o analizar |
| Aceleración HW | D3D11 (Windows), VideoToolbox, VAAPI, VDPAU, MediaCodec | Rendimiento 4K |

Dependencias nativas: FFmpeg (`avdevice avcodec avfilter avformat avutil swresample swscale`) vía `find_library`. Opción `QT_AVPLAYER_MULTIMEDIA` (OFF por defecto) habilita `QAVAudioOutput`.

### `VideoPlayer/` (prototipo funcional de reproducción)
- `main.cpp` conecta `QAVPlayer::videoFrame` → `QVideoSink` de un `VideoOutput` QML (Qt 6: `QQuickVideoOutput` de `MultimediaQuickPrivate`), y `audioFrame` → `QAVAudioOutput`.
- Acepta ruta/URL por `argv[1]` y filtro FFmpeg por `argv[2]`; por defecto descarga un video de muestra de archive.org.
- `main.qml` solo muestra el `VideoOutput` y un cuadro con FPS de video y de QML.
- **No tiene** lógica de keyframes, zoom, UI ni entrada de mando. Toda la lógica vive en una función `main()` monolítica con lambdas.

### `ui/` (plantilla vacía)
Ventana "Hello World" generada por Qt Creator, con carga de traducciones `ui_<locale>`. Aún no está conectada con `VideoPlayer`.

## A.3 Hallazgos y problemas detectados

Estos puntos deben resolverse antes de construir encima:

1. **`VideoPlayer/CMakeLists.txt` probablemente no enlaza**: define `set(SOURCES ${QtAVPlayer_SOURCES} main.cpp)` pero `qt_add_executable` usa `PROJECT_SOURCES` (solo `main.cpp` + `qml.qrc`). Las fuentes de QtAVPlayer no entran al ejecutable. *(No se compiló en este análisis; es lectura del CMake.)*
2. **Audio deshabilitado por defecto**: `main.cpp` incluye `qavaudiooutput.h` y usa `QAVAudioOutput`, pero esa clase solo se compila con `-DQT_AVPLAYER_MULTIMEDIA=ON`.
3. **QML mezcla versiones**: `import QtMultimedia 5.12` / `QtQuick 2.5` con código C++ que soporta Qt 6. En Qt 6 conviene `import QtMultimedia` sin versión. Decidir **Qt 6 únicamente** simplifica mucho (ver pregunta P1).
4. **Dos ejecutables independientes** (`ui` y `VideoPlayer`) sin proyecto raíz: el `.pro` raíz está vacío y no hay `CMakeLists.txt` raíz. Mezcla qmake y CMake.
5. **`WIN32_EXECUTABLE TRUE`** en `VideoPlayer`: no abre consola; los `qDebug()` no se ven en Windows sin redirigirlos.
6. **Descarga de red por defecto** si no se pasa argumento — no deseable en una app final.
7. **Licencias**: el proyecto es GPL v3; QtAVPlayer y FFmpeg tienen sus propias licencias (verificar compatibilidad y qué módulos de FFmpeg se enlazan antes de distribuir binarios).
8. **FFmpeg no está vendido ni gestionado**: hay que instalarlo/localizarlo en cada máquina (en Windows: vcpkg, MSYS2 o binarios "shared" de BtbN/gyan).

---

# B. Arquitectura objetivo (propuesta)

## B.1 Principios

1. **Mando primero**: toda acción es un *comando* abstracto; el mando, teclado y ratón son solo *fuentes* que producen comandos. Ninguna vista llama directamente al hardware.
2. **Navegación por foco**: la UI debe ser recorrible con D-pad/stick; todo elemento interactivo es enfocable y el foco es siempre visible.
3. **Separación núcleo / UI**: el núcleo (reproducción, marcadores, entrada) no conoce QML; la UI solo enlaza propiedades y envía comandos.
4. **Qt 6 + C++17 + QML (Qt Quick)**, CMake único en la raíz.

## B.2 Vista de capas

```
┌──────────────────────────────────────────────────────────────┐
│  UI (QML / Qt Quick Controls, estilo por defecto)            │
│  Pantallas: Biblioteca · Analizador · Marcadores · Ajustes   │
│  FocusScope + KeyNavigation, overlay de ayuda de botones     │
└───────────────▲──────────────────────────────┬───────────────┘
        propiedades/señales                    │ comandos
┌───────────────┴──────────────────────────────▼───────────────┐
│  Aplicación (C++ / QObject expuestos a QML)                  │
│  CommandBus ── ModeManager (contexto de entrada)             │
│  PlayerController · ViewportController · MarkerModel         │
│  ProjectStore (guardar/cargar sesión)                        │
└───────▲───────────────────▲───────────────────────▲──────────┘
        │                   │                       │
┌───────┴────────┐ ┌────────┴─────────┐ ┌───────────┴──────────┐
│ Entrada        │ │ Reproducción     │ │ Persistencia         │
│ InputManager   │ │ MediaBackend     │ │ JSON por video       │
│  ├ GamepadSrc  │ │  └ QtAVPlayer    │ │ (sidecar .qvac.json) │
│  ├ KeyboardSrc │ │    (FFmpeg)      │ │ QSettings (ajustes)  │
│  └ MouseSrc    │ │ VideoSink→QML    │ │                      │
└────────────────┘ └──────────────────┘ └──────────────────────┘
```

## B.3 Módulos y responsabilidades

| Módulo | Responsabilidad | Notas |
|---|---|---|
| `input/GamepadSource` | Leer mando y emitir eventos normalizados (botones, ejes con zona muerta, gatillos analógicos 0–1). | Ver §B.5 |
| `input/InputMapper` | Traducir evento + **modo activo** → `Command` usando un perfil de mapeo (JSON editable). | Un perfil por defecto; remapeo posterior. |
| `app/CommandBus` | Distribuye `Command` (`TogglePlay`, `StepFrame(+1/-1)`, `SeekRelative(ms)`, `AddMarker`, `ZoomBy(f)`, `Pan(dx,dy)`, `NextMarker`, …). | Único punto de entrada para acciones. Testeable sin mando. |
| `app/ModeManager` | Contexto: **Analizador**, **Menú/Diálogo**, **Lista de marcadores**, **Biblioteca**. El mismo botón hace cosas distintas según el modo. | Máquina de estados simple. |
| `player/PlayerController` | Envuelve `QAVPlayer`: estado, posición, duración, velocidad, step, seek; expone propiedades a QML. | Aísla la dependencia de QtAVPlayer (`MediaBackend`). |
| `player/FrameClock` | Convierte tiempo ↔ número de cuadro usando `frameRate`. | Necesario para cuadro exacto. |
| `viewport/ViewportController` | Zoom (escala), pan (desplazamiento), límites, "ajustar a ventana", "100 %". | Ver §B.4 |
| `markers/MarkerModel` | `QAbstractListModel` de marcadores: tiempo, cuadro, etiqueta, nota, color. Navegar siguiente/anterior. | "Keyframe" del usuario = **marcador**; ver §B.7 sobre keyframes del códec. |
| `storage/ProjectStore` | Serializa marcadores/vista por video en JSON junto al archivo o en AppData. | |
| `ui/*.qml` | Pantallas y componentes. | Estilo Qt por defecto. |

## B.4 Zoom y pan: decisión de diseño

Dos opciones:

- **(Recomendada) Transformación en la vista QML**: el `VideoOutput` se escala/traslada con `Item.scale` / `transform` (o un `ShaderEffect`) dentro de un contenedor con `clip: true`. Es barato, suave y analógico (el stick/gatillo controla el factor en continuo). Limitación: el zoom amplía la resolución ya decodificada (no hay más detalle que el del video, lo normal en análisis).
- Filtro FFmpeg `crop/scale` vía `setFilter()`: recalcula el grafo de filtros en cada cambio; más pesado y menos fluido. Útil solo para exportar recortes.

## B.5 Entrada con mando (punto técnico crítico)

`QGamepad` (Qt Gamepad) **existe solo en Qt 5 y fue retirado de Qt 6**. Opciones:

| Opción | Pros | Contras |
|---|---|---|
| **SDL2/SDL3 (`SDL_GameController`)** *(recomendada)* | Base de datos de mapeos estándar: Xbox 360/One/Series, DualShock 4, DualSense, Switch Pro y muchos clones aparecen con el **mismo layout lógico**. Hot-plug, rumble, multiplataforma, LED/giroscopio si se quisiera. | Dependencia extra (se usa solo el subsistema de gamepad). |
| XInput / Windows.Gaming.Input | Nativo en Windows. | Solo Xbox (PlayStation no); no multiplataforma. |
| Qt Gamepad (Qt 5) | Integración Qt. | Obsoleto, no existe en Qt 6. |

Se normaliza a un layout **lógico** (nombres tipo Xbox; PlayStation es equivalente):

| Lógico | Xbox | PlayStation |
|---|---|---|
| A / B / X / Y | A / B / X / Y | ✕ / ○ / □ / △ |
| LB / RB | LB / RB | L1 / R1 |
| LT / RT (analógicos) | LT / RT | L2 / R2 |
| LS / RS (stick + clic) | L3 / R3 | L3 / R3 |
| D-pad | D-pad | D-pad |
| Start / Back | Menú / Vista | Options / Share-Touchpad |

El hilo de lectura corre a ~120–250 Hz con *polling* y emite señales Qt hacia el hilo principal. Se aplican: zona muerta radial, curva de respuesta (lineal/cuadrática), *debounce*, repetición automática en D-pad y **detección de "mantener pulsado"** (para combos y modos).

La propuesta concreta de mapeo está en [`casos-de-uso.md`](casos-de-uso.md#mapa-de-controles-propuesto).

## B.6 UI

- **Qt Quick + Qt Quick Controls 2, estilo por defecto** (sin tema propio). Se centraliza el tamaño de fuente y espaciado en un único `Singleton` QML (`Theme.qml`) para poder cambiarlo luego sin refactor.
- Diseño pensado para **distancia de sofá/10-foot**: texto grande, objetivos de foco grandes, contraste alto, anillo de foco siempre visible.
- Barra inferior de **ayuda contextual** con iconos de botón (texto "A: Reproducir  X: Marcador …") que cambia con el modo. Mostrar nombres Xbox o PlayStation según el mando detectado.
- Navegación: D-pad/stick izquierdo mueven foco; A acepta; B atrás; todo diálogo se cierra con B.
- Entrada de texto (nombrar un marcador) sin teclado: selector de **etiquetas predefinidas** + teclado en pantalla simple operable con mando (o usar el teclado físico si existe).
- Internacionalización: `ui_es_MX.ts` ya existe como base; idioma por defecto es-MX.

## B.7 "Keyframes": aclaración conceptual

Se distinguen dos cosas:

1. **Marcadores del usuario** (lo que probablemente se quiere): puntos en el tiempo con etiqueta/nota, creados por el analista. Núcleo del producto.
2. **I-frames/keyframes del códec**: cuadros independientes del stream. Útiles para *seek rápido*: `seek()` cae en el keyframe más cercano; `stepBackward` en videos con GOP largo puede ser costoso. Se tratará como optimización de rendimiento, no como funcionalidad de usuario (ver pregunta P4).

## B.8 Estructura de carpetas propuesta

```
CMakeLists.txt                # raíz único (add_subdirectory)
cmake/                        # módulos (FindSDL, QtAVPlayer)
libs/QtAVPlayer/              # existente
src/
  core/        (Command, CommandBus, ModeManager)
  input/       (GamepadSource, InputMapper, perfiles JSON)
  player/      (PlayerController, FrameClock, MediaBackend)
  viewport/    (ViewportController)
  markers/     (MarkerModel, ProjectStore)
  app/         (main.cpp, registro de tipos QML)
qml/           (pantallas y componentes, Theme.qml)
tests/         (Qt Test: Mapper, FrameClock, MarkerModel, ModeManager)
docs/
```

`ui/` y `VideoPlayer/` se absorben: `VideoPlayer/main.cpp` se convierte en `PlayerController`; `ui/` pasa a ser `src/app` + `qml/`.

## B.9 Riesgos técnicos

| Riesgo | Mitigación |
|---|---|
| `stepBackward` lento o inexacto en GOP largo | Prototipo temprano (Hito 1); caché de cuadros recientes o re-seek al keyframe anterior y decodificar hasta el cuadro. |
| Sincronización A/V al cambiar velocidad | Silenciar audio fuera de 1×, o filtro `atempo` de FFmpeg. |
| Instalación de FFmpeg en Windows | Documentar y automatizar (vcpkg/script) en el Hito 0. |
| Mandos "clon" con mapa no estándar | SDL permite cargar mapeos propios; pantalla de diagnóstico de mando en Ajustes. |
| Dependencia de `MultimediaQuickPrivate` (API privada de Qt) | Fijar versión de Qt; alternativa: render propio con `QQuickPaintedItem`/`QSGTexture`. |
| Licencias (GPL v3 + FFmpeg + QtAVPlayer) | Revisión antes de distribuir. |
