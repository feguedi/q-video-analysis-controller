# 04 · Diseño de software (detallado)

> **SWEBOK v4 — KA Software Design.** Versión 0.2 · 2026-12-04. Complementa `03-arquitectura.md`.

## 1. Estructura de código propuesta

```
CMakeLists.txt                 # raíz único
cmake/                         # módulos Find*, QtAVPlayer, opciones de plataforma
libs/QtAVPlayer/               # terceros (existente)
src/
  core/        Command, CommandBus, ModeManager, SpeedPolicy, FrameClock,
               AptitudeEvaluator, entidades (Project, MediaItem, Segment, Tag)
  ports/       IGamepadSource, IMediaBackend, IMediaToolchain, IRepository,
               IWindowAspectLock, ISettingsStore, IPlatformPaths
  adapters/
    sdl/       SdlGamepad
    media/     QtAVPlayerBackend, LibavProbe, FfmpegProcessToolchain
    storage/   SqliteRepository, JsonProfileStore, QSettingsStore
    platform/  win/ linux/ macos/  (AspectLock, Paths)
  app/         controladores QObject, JobManager, registro de tipos QML, main.cpp
qml/           Main.qml, views/ (Projects, Player, StartMenu, Settings, Convert), components/, Theme.qml
profiles/      xbox360.json (+ futuros)
tests/         unit/ integration/ fixtures/ (videos de prueba)
docs/
```
`VideoPlayer/` y `ui/` actuales se absorben (`VideoPlayer/main.cpp` → `QtAVPlayerBackend` + `PlayerController`; `ui/` → `app/` + `qml/`).

## 2. Diseño de clases principales (resumen)

```mermaid
classDiagram
  class CommandBus { +dispatch(Command) }
  class ModeManager { +mode() +push(Mode) +pop() }
  class InputMapper { +map(LogicalEvent, Mode, Profile) Command }
  class IGamepadSource { <<interface>> +events() +deviceType() }
  class PlayerController { +speed +position +frame +playing +muted +loop }
  class IMediaBackend { <<interface>> +open() +play() +pause() +seekFrame(n) +setRate(r) +frameRate() }
  class SpeedPolicy { +compute(lt, rt) SpeedState }
  class SegmentController { +markIn() +markOut() +toggleLoop() }
  class JobManager { +enqueue(Job) +cancel(id) }
  class IMediaToolchain { <<interface>> +probe() +transcode() +cut() +writeTags() }
  class IRepository { <<interface>> }
  IGamepadSource --> InputMapper
  InputMapper --> CommandBus
  CommandBus --> ModeManager
  CommandBus --> PlayerController
  CommandBus --> SegmentController
  PlayerController --> IMediaBackend
  PlayerController --> SpeedPolicy
  JobManager --> IMediaToolchain
  SegmentController --> IRepository
```

## 3. Máquinas de estado

### 3.1 Estado de un elemento multimedia al abrirlo
```mermaid
stateDiagram-v2
  [*] --> Cargando
  Cargando --> Analizando: archivo accesible
  Cargando --> Error: no existe / ilegible
  Analizando --> Listo: apto (o análisis en caché)
  Analizando --> RequiereConversion: no apto
  RequiereConversion --> Convirtiendo: usuario acepta (A)
  RequiereConversion --> ModoLimitado: usuario rechaza
  Convirtiendo --> Listo: copia creada y enlazada
  Convirtiendo --> RequiereConversion: cancelado
  Convirtiendo --> Error: falla
  Listo --> [*]
  ModoLimitado --> [*]
```

### 3.2 Reproducción
```mermaid
stateDiagram-v2
  [*] --> Pausado
  Pausado --> Reproduciendo1x: A
  Reproduciendo1x --> Pausado: A
  Pausado --> Gatillo: trigger > umbral (solo uno)
  Reproduciendo1x --> Gatillo: trigger > umbral
  Gatillo --> Pausado: soltar / extremo del video / mando desconectado
  Gatillo --> Bloqueado: ambos gatillos > umbral
  Bloqueado --> Pausado: se suelta alguno
  Pausado --> Pausado: D-pad (paso de cuadro)
  Pausado --> Bucle: L3 con segmento válido
  Bucle --> Pausado: L3 / cambio de elemento
```
**Invariantes:** (1) desconexión del mando ⇒ `Pausado`; (2) `muted = (rate ≠ 1.0)`; (3) en `Bloqueado` no se modifican velocidad ni posición.

## 4. Algoritmos clave

### 4.1 `SpeedPolicy`: gatillos → velocidad (función pura)
Parámetros (por perfil, configurables): `deadzone d = 0.05`, `release = 0.03` (histéresis), `vMinFps = 4` (**cuadros/s absolutos**), `vMax = 2.0×` (relativo al nativo), `curva = exponencial`.

```
entrada: lt, rt ∈ [0,1]; fps = frame rate del video
si lt > d y rt > d:  → estado = BLOQUEADO, velocidad = 0           (RF-09)
sino:
   x = max(lt, rt);  dir = (rt ≥ lt) ? +1 : -1
   si x < release (o < d sin estar ya activo): → PAUSA, velocidad = 0   (RF-08)
   vMin = min(vMinFps / fps, vMax)         // p. ej. 4/30 = 0.133×; 4/60 = 0.067×
   t = clamp((x − d) / (1 − d), 0, 1)
   v = vMin · (vMax / vMin)^t              // exponencial: más recorrido útil en cámara lenta
   → velocidad = dir · v
```
- Mínimo **siempre 4 cuadros/s**; máximo **2× nativo** (60 cuadros/s efectivos en 30 fps, 120 en 60 fps). Si `fps < 4`, `vMin = vMax` se limita a la velocidad nativa.
- Función determinista ⇒ **tests unitarios** con tablas de valores (por fps).

### 4.2 Ejecución de la velocidad (`VelocityDriver`) y caché de retroceso
| Régimen | Estrategia |
|---|---|
| Adelante, `v ≥ 0.5×` | `IMediaBackend::setRate(v)` (reproducción nativa; audio silenciado si `v ≠ 1`). |
| Adelante, `v < 0.5×` | Temporizador de cuadros: cada `1 / (fps·v)` s avanza un cuadro (a 4 cuadros/s = 250 ms). **A validar en F1.** |
| Atrás (cualquier `v`) | `ReverseStepper` + `FrameCache`: ver abajo. Solo para videos **aptos**. |
| Extremos | Al llegar al cuadro 0 (atrás) o al último (adelante): **detener** y exigir soltar el gatillo (RF-10). |

**`FrameCache` (retroceso):**
1. Para mostrar el cuadro `n` hacia atrás, el sistema localiza el cuadro clave `K ≤ n` y decodifica hacia adelante `K…n` hacia la caché (decodificación **por GOP**).
2. Mientras se retrocede, sirve cuadros `n−1, n−2…` desde la caché; al acercarse al inicio del GOP (`K`), **precarga el GOP anterior** en un hilo de decodificación.
3. Tamaño: ≥ 2 GOP; presupuesto por defecto 256 MB (1080p ≈ 3 MB/cuadro en NV12 ⇒ ~85 cuadros; 4K ≈ 12 MB/cuadro ⇒ ~21 cuadros, que con N = 12 son ≈ 1.7 GOP, por lo que el sistema subirá el presupuesto o reducirá N automáticamente). Política LRU por GOP.
4. El temporizador usa un reloj monótono y **descarta cuadros acumulados** (sin "ponerse al día").
5. Sin GOP corto (video no apto/ModoLimitado) el retroceso se desactiva o usa `seek` por cuadro con avisos de rendimiento.

### 4.3 `AptitudeEvaluator` (RF-02/03)
1. `LibavProbe` lee el contenedor: flujo de video principal, códec, perfil, `avg_frame_rate`, duración, `nb_frames`.
2. Recorre **paquetes** (no decodifica): cuenta `AV_PKT_FLAG_KEY`, calcula el **intervalo máximo y medio entre cuadros clave**, detecta B-frames/VFR y construye el **índice de cuadros** (pts ordenados) para `FrameClock`.
3. **Apto** si el códec es decodificable y `maxGop ≤ N` (por defecto **12**). Resultado guardado en BD (`media.is_apt`, `media.max_gop`, `media.analysis_version`) junto a la huella del archivo.
4. Archivos largos: el recorrido corre como job con progreso. Videos con B-frames se aceptan si cumplen `maxGop ≤ N` (la caché decodifica el GOP completo); la conversión sí los elimina.

### 4.4 Conversión a H.264 con GOP corto (RF-04)
Plantilla (argumentos como lista, sin shell; `N` = GOP objetivo, 12 por defecto):
```
ffmpeg -hide_banner -nostdin -y -i <origen>
  -map 0:v:0 -map 0:a? -c:v libx264 -preset veryfast -crf 18
  -g N -keyint_min N -sc_threshold 0 -bf 0 -pix_fmt yuv420p
  -c:a aac -b:a 192k -movflags +faststart
  -progress pipe:1 <destino>.part.mp4
```
Al terminar: validar con la sonda (intervalo máximo entre cuadros clave ≤ N, mismo número de cuadros ±0, duración ±1 cuadro) → renombrar `.part.mp4` → `<nombre>_analisis.mp4` (atómico). Audio AAC ya existente: `-c:a copy`. HEVC de origen se decodifica y se recodifica a H.264 (RC-06). El codificador se obtiene de un **perfil de codificación** para poder cambiarlo (ADR-008). Con GOP = 12 el archivo suele ocupar del orden de 1–2× el original (estimación, medir en F3).

### 4.5 Exportar clip (RF-31/32)
- Si **In y Out coinciden con cuadros clave** del origen: `-ss <In> -to <Out> -c copy` (sin pérdida).
- Si no: se **recodifica** el clip en H.264 (mismos parámetros que 4.4) para garantizar cuadro exacto. Optimización posible: *smart cut* (recodificar solo el GOP inicial y final) — post-MVP.
- Metadatos: `-metadata title=… -metadata comment=… -metadata keywords=…` (campos soportados según contenedor); fuente de verdad en SQLite.

### 4.6 Zoom y pan (`ViewportController`)
- `zoom ∈ [1×, 16×]`, velocidad de zoom ∝ inclinación del stick derecho (curva cuadrática, zona muerta 0.1).
- `pan` con stick izquierdo, velocidad ∝ inclinación y **inversamente proporcional** al zoom; clamping para no salir del cuadro. Se aplica a una `Item` contenedora con `clip: true`.
- `R3` restablece. Estado de vista **no** se guarda en MVP.

### 4.7 Bloqueo de proporción 16:9 (RF-61)
`IWindowAspectLock::attach(QWindow*, ratio=16/9, minSize)`:
- **Windows:** filtro de eventos nativo (`WM_SIZING`) que corrige el rectángulo propuesto según el borde que se arrastra; `WM_GETMINMAXINFO` para el mínimo.
- **macOS:** `NSWindow.contentAspectRatio` (Objective-C++).
- **Linux/X11:** *size hints* con aspecto mín/máx. **Wayland:** sin soporte → *letterbox* interno.
- **Respaldo universal:** el contenido (`Item` escenario) siempre se ajusta a 16:9 centrado con bandas, de modo que nunca se deforme aunque el SO no obligue.
En pantalla completa se desactiva el bloqueo y se usa letterbox.

### 4.8 Entrada y modos
Flujo: SDL evento → `GamepadSource` normaliza (zona muerta de sticks radial 0.15, gatillos 0–1, D-pad con repetición 400 ms/80 ms) → `InputMapper` consulta `ModeManager.mode()` + perfil activo → `Command` → `CommandBus`. Los gatillos y sticks se envían como **comandos continuos** (`SetTrigger`, `SetPan`, `SetZoom`) a ~60 Hz tras coalescer; los botones como comandos discretos. Detección de tipo: `SDL_GetGamepadType()` ⇒ clave de perfil (`xbox360`, `xboxone`, `ps4`, `ps5`, `generic`).

## 5. Modelo de datos (SQLite)

```sql
PRAGMA journal_mode = WAL; PRAGMA foreign_keys = ON;

CREATE TABLE schema_version (version INTEGER NOT NULL);

CREATE TABLE project (
  id INTEGER PRIMARY KEY, name TEXT NOT NULL, created_at TEXT NOT NULL, updated_at TEXT NOT NULL,
  last_opened_at TEXT
);

CREATE TABLE media (
  id INTEGER PRIMARY KEY,
  kind TEXT NOT NULL CHECK (kind IN ('source','analysis','clip')),
  path TEXT NOT NULL, rel_path TEXT, fingerprint TEXT NOT NULL,   -- tamaño + hash parcial
  codec TEXT, width INTEGER, height INTEGER, fps_num INTEGER, fps_den INTEGER,
  duration_ms INTEGER, frame_count INTEGER,
  max_gop INTEGER, is_apt INTEGER, analysis_version INTEGER,
  derived_from INTEGER REFERENCES media(id) ON DELETE SET NULL,   -- copia→original / clip→video
  missing INTEGER NOT NULL DEFAULT 0, created_at TEXT NOT NULL
);

CREATE TABLE project_item (
  project_id INTEGER NOT NULL REFERENCES project(id) ON DELETE CASCADE,
  media_id   INTEGER NOT NULL REFERENCES media(id),
  position   INTEGER NOT NULL,
  PRIMARY KEY (project_id, media_id)
);

CREATE TABLE segment (
  id INTEGER PRIMARY KEY, media_id INTEGER NOT NULL REFERENCES media(id) ON DELETE CASCADE,
  start_frame INTEGER NOT NULL, end_frame INTEGER NOT NULL,
  start_ms INTEGER NOT NULL, end_ms INTEGER NOT NULL,
  title TEXT, note TEXT, loop_enabled INTEGER NOT NULL DEFAULT 0, created_at TEXT NOT NULL,
  CHECK (start_frame <= end_frame)
);

CREATE TABLE tag (id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE COLLATE NOCASE);
CREATE TABLE segment_tag (segment_id INTEGER REFERENCES segment(id) ON DELETE CASCADE,
                          tag_id INTEGER REFERENCES tag(id) ON DELETE CASCADE, PRIMARY KEY(segment_id, tag_id));
CREATE TABLE media_tag   (media_id INTEGER REFERENCES media(id) ON DELETE CASCADE,
                          tag_id INTEGER REFERENCES tag(id) ON DELETE CASCADE, PRIMARY KEY(media_id, tag_id));

CREATE TABLE controller_profile (id INTEGER PRIMARY KEY, device_type TEXT NOT NULL UNIQUE,
                                 json_path TEXT NOT NULL, active INTEGER NOT NULL DEFAULT 1);
CREATE TABLE setting (key TEXT PRIMARY KEY, value TEXT NOT NULL);
```
- Índices: `media(fingerprint)`, `segment(media_id)`, `project_item(project_id, position)`.
- Tabla `frame_index` opcional (BLOB comprimido de pts por `media_id`) o archivo de caché si el tamaño lo exige.
- Migraciones: scripts `NNN_descripcion.sql` ejecutados en transacción según `schema_version` (RF-55). Copia de respaldo antes de migrar.

## 6. Diseño de la UI (QML)

- `Window` con `minimumWidth/Height` (960×540) y `AspectLock`; contenido en `Item { id: stage }` de 16:9.
- `StackView` con las cinco vistas: `DashboardView`, `ImportView` (Importar/Convertir), `PlayerView`, `SettingsView`, `HelpView`; superposiciones: `StartMenu`, `ConvertDialog`, `TagDialog`, `ExportDialog`, `ConfirmDialog`.
- **Navegación por foco:** cada vista es un `FocusScope`; `KeyNavigation`/`Keys` reciben **teclas sintéticas** que el `InputMapper` inyecta cuando el modo es *Menú/Lista* (D-pad → flechas, A → Enter, B → Escape). Así los `Controls` estándar funcionan con el mando sin reimplementarlos.
- `Theme.qml` (singleton) solo centraliza tamaños de fuente y espaciados; colores/estilo = valores por defecto de Qt.
- **Barra de ayuda** (`ButtonHintBar`): lee del perfil activo las acciones del modo actual y muestra el icono según el tipo de mando.
- `PlayerView`: `VideoOutput` → contenedor de zoom/pan → capa de línea de tiempo (posición, segmentos) → HUD (velocidad, cuadro, tiempo) que se oculta tras inactividad.
- Textos con `qsTr`; archivos `.ts` por idioma: **`es_MX` (principal) y `en`**; selector en Ajustes.

## 7. Perfil de mando (JSON, versionado)

```json
{
  "schema": 1,
  "deviceType": "xbox360",
  "name": "Xbox 360 — predeterminado",
  "analog": { "deadzoneStick": 0.15, "deadzoneTrigger": 0.05, "releaseTrigger": 0.03,
              "vMinFps": 4, "vMax": 2.0, "curve": "exponential", "zoomSpeed": 1.0, "panSpeed": 1.0 },
  "modes": {
    "player": {
      "A": "togglePlay", "X": "markIn", "Y": "markOut", "L3": "toggleLoop", "R3": "resetView",
      "LB": "prevItem", "RB": "nextItem", "DpadLeft": "stepBack", "DpadRight": "stepForward",
      "DpadUp": "volumeUp", "DpadDown": "volumeDown", "Start": "openMenu", "Back": "toggleFullscreen", "B": "back",
      "LT": "scrubBackward", "RT": "scrubForward", "LeftStick": "pan", "RightStickY": "zoom"
    },
    "menu": { "A": "accept", "B": "cancel", "DpadUp": "focusUp", "DpadDown": "focusDown" }
  }
}
```

## 8. Manejo de errores y registro
- Errores **recuperables** (archivo faltante, conversión cancelada): diálogo con opciones.
- Errores **no recuperables**: mensaje + registro; nunca se pierde el estado del proyecto (guardado transaccional continuo).
- Registro con `QLoggingCategory` (`player`, `input`, `media`, `db`, `ui`) → archivo rotativo en AppData.
- Procesos externos: código de salida y *stderr* capturados y resumidos al usuario.

## 9. Seguridad de diseño
- Nombres de archivo del usuario nunca se interpolan en comandos: se pasan como argumentos (`QProcess::start(program, args)`).
- Validar que origen ≠ destino y que el destino no sobrescribe sin confirmar.
- Sin red por defecto; sin telemetría.
