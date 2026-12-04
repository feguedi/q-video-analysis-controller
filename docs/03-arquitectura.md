# 03 · Arquitectura de software

> **SWEBOK v4 — KA Software Architecture.** Versión 0.2 · 2026-12-04.
> Incluye el registro de decisiones de arquitectura (ADR) en §7.

## 1. Impulsores arquitectónicos

| Tipo | Impulsor | Origen |
|---|---|---|
| Funcional | Control analógico de velocidad en ambos sentidos, cuadro exacto, segmentos en bucle, exportar clips. | RF-05…RF-34 |
| Calidad | Latencia de entrada ≤ 50 ms; retroceso fluido; no perder el control si el mando falla. | RNF-01, 03, 10 |
| Calidad | **Portabilidad** Windows → Linux/macOS sin reescribir dominio. | RNF-11, RC-07 |
| Restricción | Qt 6.12 LTS, MinGW, QML, SDL3, SQLite, GPL v3, H.264. | RC-01…06 |
| Restricción | Mando como entrada primaria. | RC-08 |

## 2. Estilo arquitectónico
**Capas + núcleo hexagonal (puertos y adaptadores)** sobre Qt:
- El **dominio y la aplicación** (`core`) no conocen QML, SDL, FFmpeg ni SQLite directamente: usan **interfaces (puertos)**.
- SDL, QtAVPlayer, FFmpeg, SQLite y las APIs del SO se implementan como **adaptadores** intercambiables y simulables (*fakes*) para pruebas.
- La UI QML solo enlaza propiedades y emite **comandos**.
- Comunicación por **señales/slots** y un **bus de comandos** (patrón *Command*).

## 3. Vista lógica (contexto y módulos)

```mermaid
flowchart TB
  subgraph UI["Presentación (QML, estilo Qt por defecto)"]
    V1[Proyectos] --- V2[Reproductor] --- V3[Menú Start] --- V4[Ajustes] --- V5[Convertir]
  end
  subgraph APP["Aplicación (C++ / QObject expuestos a QML)"]
    CB[CommandBus]
    MM[ModeManager]
    PC[PlayerController]
    VC[ViewportController]
    SC[SegmentController]
    PJ[ProjectController]
    JM[JobManager]
  end
  subgraph DOM["Dominio"]
    SP[SpeedPolicy · curva de gatillo]
    FC[FrameClock]
    AM[AptitudeEvaluator]
    ENT[Entidades: Project, MediaItem, Segment, Tag]
  end
  subgraph PORTS["Puertos (interfaces)"]
    IG[IGamepadSource] 
    IM[IMediaBackend]
    IT[IMediaToolchain]
    IR[IRepository]
    IW[IWindowAspectLock]
    IS[ISettingsStore]
  end
  subgraph ADP["Adaptadores"]
    SDL[SdlGamepad]
    QAV[QtAVPlayerBackend]
    FF[FfmpegProcessToolchain + LibavProbe]
    SQL[SqliteRepository]
    WIN[Win32 / X11 / Cocoa AspectLock]
    QS[QSettings + JSON perfiles]
  end
  UI --> APP
  APP --> DOM
  APP --> PORTS
  PORTS --> ADP
  CB --> MM
  CB --> PC & VC & SC & PJ
  PC --> SP & FC
  JM --> IT
```

### Responsabilidades
| Módulo | Responsabilidad |
|---|---|
| `CommandBus` | Único punto de entrada de acciones (`TogglePlay`, `StepFrame`, `SetTrigger(side,value)`, `MarkIn`, `Zoom`, …). |
| `ModeManager` | Contexto de entrada activo: Proyectos, Reproductor, Menú, Diálogo, Ajustes. Decide qué mapa aplica. |
| `InputMapper` | Evento lógico + modo + perfil ⇒ `Command`. |
| `PlayerController` | Estado de reproducción, posición, velocidad, audio, bucle. Usa `IMediaBackend`. |
| `SpeedPolicy` | Función pura: presión de gatillos → velocidad/dirección/bloqueo (testeable sin hardware). |
| `FrameClock` | tiempo ↔ número de cuadro; VFR. |
| `FrameCache` | Caché de cuadros decodificados (anillo, presupuesto de memoria) para servir el retroceso dentro de un GOP; precarga del GOP anterior. |
| `AptitudeEvaluator` | Decide si un video es apto dada su estructura de cuadros. |
| `JobManager` | Cola de trabajos largos (analizar, convertir, exportar) con progreso/cancelación. |
| `SegmentController` | In/Out, bucle, selección, validaciones. |
| `ProjectController` | Proyectos, listas, relocalización. |
| `ViewportController` | Zoom y pan con límites. |

## 4. Vista de procesos e hilos

| Hilo/proceso | Contenido | Nota |
|---|---|---|
| **Hilo GUI (Qt)** | QML, controladores, `CommandBus`. | Nunca bloquear. |
| **Hilo de render** (Qt Quick scene graph) | Pintado del video (`QVideoSink`). | Interno de Qt. |
| **Hilos de QtAVPlayer** | Demux, decodificación. | Internos de la librería. |
| **Hilo de mando** | Polling SDL a 125–250 Hz → señales encoladas al hilo GUI. | SDL3 gamepad; coalescing de ejes. |
| **Hilo de base de datos** | Escrituras SQLite asíncronas. | Lecturas rápidas en GUI. |
| **Proceso `ffmpeg`** | Convertir/cortar. | `QProcess`; progreso por `-progress pipe:1`; aislado de la app. |

## 5. Vista de despliegue / plataformas

```
App (ejecutable Qt 6.12, MinGW)
 ├─ Qt6 DLL + plugins (QML, Multimedia, Sql[sqlite])
 ├─ QtAVPlayer (compilada dentro)  ── libav* (DLL FFmpeg)
 ├─ SDL3.dll
 ├─ ffmpeg.exe (empaquetado, mismo build que libav*)
 └─ datos de usuario: %APPDATA%/…  (SQLite, perfiles JSON, logs)
```

| Aspecto | Windows (MVP) | Linux | macOS |
|---|---|---|---|
| Decodificación HW | D3D11 | VAAPI / VDPAU | VideoToolbox |
| Bloqueo 16:9 | `WM_SIZING` vía filtro nativo | Sugerencias X11; **Wayland no lo permite** → letterbox | `NSWindow.contentAspectRatio` |
| Mando Xbox 360 | XInput/SDL | `xpad` | Requiere driver de terceros (otro mando recomendado) |
| Empaquetado | Instalador + `windeployqt` | AppImage/.deb | `.app` + `macdeployqt` |
| Datos | `%APPDATA%` | `~/.local/share` | `~/Library/Application Support` |

Todo acceso dependiente del SO queda detrás de un puerto (`IWindowAspectLock`, `IPlatformPaths`, `IGamepadSource`). El CMake detecta la plataforma y selecciona el adaptador; el **dominio no usa `#ifdef Q_OS_*`**.

## 6. Escenarios de calidad (ATAM resumido)

| Atributo | Escenario | Táctica arquitectónica |
|---|---|---|
| Latencia | El usuario presiona RT; el video avanza en ≤ 50 ms. | Hilo de mando dedicado; eventos coalescidos; `SpeedPolicy` pura; sin E/S en el hilo GUI. |
| Fluidez inversa | LT a presión mínima (4 cuadros/s); retroceso sostenido sin tirones. | Material de GOP corto; `FrameCache` con GOP decodificado por adelantado; `ReverseStepper` con temporizador; evaluación de aptitud al abrir. |
| Disponibilidad | Se desconecta el mando mientras se retrocede. | `IGamepadSource` emite `disconnected`; `PlayerController` fuerza pausa (invariante). |
| Integridad | Corte de luz durante una conversión. | Archivos temporales + renombrado atómico; BD en WAL; originales de solo lectura lógica. |
| Portabilidad | Compilar en Linux. | Puertos/adaptadores; CMake por plataforma; CI multiplataforma. |
| Modificabilidad | Agregar mando DualSense. | Perfil JSON nuevo; `IGamepadSource` ya normaliza. |
| Licenciamiento | Cambiar a FFmpeg LGPL. | `IMediaToolchain` abstrae codificador (ADR-008). |

## 7. Registro de decisiones de arquitectura (ADR)

| ADR | Decisión | Motivo / alternativas | Estado |
|---|---|---|---|
| 001 | **Qt 6.12 LTS (instalada: 6.12.1) + MinGW + QML + C++17**, CMake único. | Elección del cliente; se declara LTS según el cliente (confirmar en la política de soporte de Qt). Widgets descartado (el mando se lee en C++, no en UI). | Aceptada |
| 002 | **SDL3** para el mando, tras `IGamepadSource`. | `QGamepad` no existe en Qt 6; SDL da mapa lógico, hot-plug, tipo de mando (perfil automático). XInput solo cubre Xbox/Windows. | Aceptada |
| 003 | **SQLite** (Qt SQL) + perfiles JSON + `QSettings`. | Datos relacionales; transaccional; portable. | Aceptada |
| 004 | **Modelo `Segment` (In/Out)** en lugar de marcador puntual. | Requisito del cliente: bucle de jugadas. | Aceptada |
| 005 | **Sonda en proceso (libavformat, ya enlazada)** + **conversión/corte con `ffmpeg` como proceso empaquetado**. | Ver §7.1. | Aceptada |
| 006 | **Bloqueo de proporción 16:9 por plataforma** tras `IWindowAspectLock`, con *letterbox* de respaldo. | Qt no ofrece API portable; Wayland no soporta. | Aceptada |
| 007 | **Retroceso por caché de GOP**: se decodifica hacia adelante el GOP que contiene el cuadro, se guarda en `FrameCache` (≥ 2 GOP, presupuesto de memoria) y se sirve hacia atrás con un temporizador a la cadencia pedida. Requiere video **apto** (GOP corto). | QtAVPlayer no reproduce al revés; `setSpeed` es multiplicador positivo; all-intra descartado por el cliente (tamaño en disco). | Aceptada (a validar en F1) |
| 008 | **FFmpeg compilado con GPL** (libx264) mientras el proyecto sea GPL v3; codificador seleccionable para poder pasar a LGPL. | Ver `08-licencias…`. | Aceptada |
| 009 | **Entrada por comandos** (`CommandBus`); mando/teclado/ratón son fuentes. | Mando primero; pruebas sin hardware. | Aceptada |
| 010 | **Zoom/pan como transformación en QML**, no por filtro FFmpeg. | Fluido y analógico. | Aceptada |
| 011 | **Un solo `ffmpeg` para dev y release**, mismo build que `libav*`. | Evitar discrepancias de códecs. | Aceptada |
| 012 | **Instalador con Qt Installer Framework (QtIFW)** en las tres plataformas. | Decisión del cliente. | Aceptada |
| 013 | **Idiomas es-MX (principal) y en** con `.ts`/`qsTr`. | Decisión del cliente. | Aceptada |
| 014 | **GOP corto (N = 12 por defecto) + caché** como criterio de aptitud. | Decisión del cliente (reemplaza all-intra). | Aceptada |

### 7.1 ADR-005 en detalle: ¿integrar libav* o empaquetar `ffmpeg`?
Caso de uso dado por el cliente: *verificar en el primer intento de reproducción y convertir si hace falta*.

| Criterio | Integrar `libav*` para convertir | `ffmpeg` como proceso |
|---|---|---|
| Sondeo/verificación | Natural (ya enlazamos libavformat) | Exige parsear `ffprobe` |
| Progreso y cancelación | Código propio | `-progress pipe:1`, matar proceso |
| Estabilidad | Un fallo de códec tumba la app | **Aislado** del proceso principal |
| Complejidad | Alta (mux/encode/timestamps/filtros) | Baja (línea de comandos) |
| Corte sin recodificar, metadatos | Código propio | `-c copy`, `-metadata` |
| Licencia/tamaño | Mismas libs | +1 ejecutable (~80–130 MB según build) |

**Decisión:** *híbrido* — **sondeo en proceso** (rápido, sin crear procesos, para RF-02) y **conversión/corte/metadatos por proceso `ffmpeg`** empaquetado (robusto, aislado, simple de cancelar). Interfaz `IMediaToolchain { probe(); transcode(); cut(); writeTags(); }` para poder cambiar la implementación sin tocar el dominio.

## 8. Riesgos arquitectónicos

| Riesgo | Mitigación |
|---|---|
| Retroceso fluido a baja cadencia con QtAVPlayer no demostrado. | **Prototipo en F1** con métrica; plan B: caché de cuadros decodificados propia o render propio sobre libav. |
| `stepBackward()` de QtAVPlayer parece mezclar unidades (`qavplayer.cpp` ~L1099). | Prueba de exactitud en F1; implementar paso propio con `FrameClock` si falla. |
| `MultimediaQuickPrivate` es API privada de Qt. | Fijar 6.12.x; aislar en `QtAVPlayerBackend`; alternativa `QQuickItem` propio con `QSGTexture`. |
| **QtAVPlayer no verificado con Qt 6.12** (se escribió para versiones anteriores) y posible cambio en la API privada. | Compilar y probar en F0; si falla, parchear localmente (`libs/QtAVPlayer/PATCHES.md`) o aislar el adaptador. |
| Posible **conflicto entre el FFmpeg de Qt Multimedia y el nuestro** (símbolos/DLL). | Verificar en F0; usar el backend `windows` de Qt Multimedia o evitar cargar plugin FFmpeg de Qt. *(por verificar)* |
| Bloqueo 16:9 con Wayland. | Letterbox de respaldo documentado. |
| Xbox 360 en macOS. | Aceptar limitación; probar con otros mandos vía SDL. |
