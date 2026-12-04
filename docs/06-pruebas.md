# 06 · Plan de pruebas

> **SWEBOK v4 — KA Software Testing.** Versión 0.2 · 2026-12-04.

## 1. Objetivos
Verificar que el sistema cumple los requisitos (RF/RNF), con énfasis en: **exactitud de cuadro**, **respuesta analógica de los gatillos**, **comportamiento ante fallos del mando** y **no destrucción de archivos originales**.

## 2. Niveles y técnicas

| Nivel | Qué se prueba | Herramientas | Cuándo |
|---|---|---|---|
| **Unitarias** | `SpeedPolicy`, `FrameClock`, `AptitudeEvaluator`, `InputMapper`, `ModeManager`, `SegmentController`, validación de perfiles JSON, migraciones SQL. | Qt Test, CTest | Cada commit (CI) |
| **Integración** | `SqliteRepository` con BD en memoria/temporal; `FfmpegProcessToolchain` con videos de prueba; `PlayerController` + `FakeMediaBackend`; flujo mando falso → comando → estado. | Qt Test, *fakes* | Cada commit / diario |
| **Sistema** | Aplicación completa con video real en Windows; medición de rendimiento. | Scripts + manual | Por hito |
| **Aceptación** | Escenarios AT-xx con mando real. | Manual guiado | Cierre de hito y MVP |
| **GUI** | Vistas QML y navegación por foco con teclas sintéticas. | Qt Quick Test (`TestCase`) | Por hito |
| **Usabilidad** | 2–3 personas completan el escenario extremo a extremo solo con mando. | Observación + cuestionario | F6–F7 |
| **No funcionales** | Latencia, FPS, memoria, tiempos de conversión. | Contadores internos + trazas | Por hito |

**Principio:** todo lo que no necesite hardware se prueba con **fuentes simuladas** (`FakeGamepadSource`, `FakeMediaBackend`, reloj falso). El mando real se usa solo en aceptación y en una prueba de humo de SDL.

## 3. Datos de prueba (fixtures)
Videos cortos (≤ 5 MB, versionados) generados con FFmpeg, con **número de cuadro grabado** (`drawtext=%{n}`) para verificar exactitud:
| Fixture | Descripción |
|---|---|
| `allintra_30fps.mp4` | H.264 all-intra, 30 fps. |
| `shortgop12_30fps.mp4` | H.264, GOP 12, sin cuadros B (apto). |
| `shortgop12_60fps.mp4` | Igual, 60 fps (velocidad mínima 4 cuadros/s = 0.067×). |
| `longgop_30fps.mp4` | H.264, GOP 250, B-frames. |
| `vfr.mp4` | Frame rate variable. |
| `hevc.mkv`, `mpeg2.mpg` | Otros códecs. |
| `noaudio.mp4`, `audio_only.m4a`, `corrupt.mp4` | Casos límite. |
| `unicode ñ área.mp4` | Rutas con espacios/Unicode. |
| `60fps_1080p.mp4`, `4k.mp4` | Rendimiento (no versionados; se generan por script). |

## 4. Entorno de pruebas
- **Hardware de referencia = hardware mínimo soportado** (01 §2.6): i3/Ryzen 3, GPU ≥ 2 GB VRAM, 12 GB RAM en Windows. Se prueba además en un equipo de gama media para comparar. Se registra el hardware en cada medición.
- Mandos: Xbox 360 (cable y receptor inalámbrico), un clon genérico como prueba de humo.
- SO: Windows 10 y 11 (MVP); Linux en CI (dominio).

## 5. Casos de prueba de aceptación (AT)

| ID | Escenario | Resultado esperado | RF / RNF |
|---|---|---|---|
| AT-01 | Abrir proyecto con 3 elementos con el mando y reproducir el primero. | Foco visible y navegable; abre en pausa. | RF-50, RF-60 |
| AT-02 | Abrir `longgop_30fps.mp4`. | Se detecta no apto, se ofrece conversión; tras A se crea `_analisis.mp4`; original intacto; se reproduce la copia. | RF-02…04 |
| AT-03 | RT a presión mínima. | Avance a cámara lenta (4 cuadros/s); al soltar, pausa en ≤ 50 ms. | RF-06, 08 |
| AT-04 | RT a fondo. | Velocidad 2×; audio silenciado. | RF-06, 13 |
| AT-05 | LT progresivo desde el cuadro 300 hasta el inicio (videos GOP 12 de 30 y 60 fps). | Retroceso continuo sin saltos erráticos usando la caché; se detiene en cuadro 0. | RF-07, 10, RNF-03, RNF-20 |
| AT-06 | LT + RT simultáneos. | Sin cambios de posición/velocidad hasta soltar uno. | RF-09 |
| AT-07 | D-pad ←/→ 20 veces. | El cuadro mostrado coincide con el número grabado (error 0). | RF-11, 19, RNF-04 |
| AT-08 | Zoom con stick derecho y pan con izquierdo; R3. | Ampliación suave hasta 16×; límites respetados; reset restablece. | RF-14…16 |
| AT-09 | X, avanzar, Y, L3. | Segmento visible en línea de tiempo; bucle repite In–Out. | RF-20, 21 |
| AT-10 | Start → Etiquetar con etiquetas previas. | Combo muestra sugerencias; etiqueta se guarda. | RF-30, 33 |
| AT-11 | Start → Exportar. | Archivo H.264 exacto al cuadro; entra al proyecto; metadatos con etiquetas. | RF-31…34 |
| AT-12 | LB/RB entre elementos. | Cambio de elemento; estado de bucle/segmento se reinicia; sin errores. | RF-17 |
| AT-13 | Desconectar el mando durante RT. | Pausa inmediata + aviso; reconexión retoma. | RF-41, RNF-10 |
| AT-14 | Redimensionar la ventana con y sin video; pantalla completa en monitor 21:9. | Siempre 16:9 (o letterbox); video reescalado; mínimo respetado. | RF-61…63 |
| AT-15 | Cerrar la app abruptamente durante una conversión y reabrir. | BD íntegra; sin archivo parcial visible; original intacto. | RNF-09 |
| AT-16 | Cambiar idioma de es-MX a English y reiniciar. | Todas las vistas muestran el idioma elegido; la preferencia persiste. | RF-66 |
| AT-17 | Recorrer Dashboard, Importar/Convertir, Reproductor, Ajustes y Ayuda solo con el mando. | Foco visible y navegable en las cinco vistas; B siempre regresa. | RF-60 |

## 6. Pruebas no funcionales (métricas)
| Métrica | Cómo | Meta |
|---|---|---|
| Latencia mando→efecto | Marca de tiempo en `GamepadSource` vs. primer cuadro/estado actualizado | ≤ 50 ms p95 |
| Exactitud de cuadro | Videos con contador; 1000 pasos aleatorios | 0 errores |
| Retroceso sostenido | Retroceso 60 s a 4 cuadros/s y a 2× en 1080p (hardware mínimo) | 0 pausas > 100 ms |
| Conversión | 1080p 5 min | Tiempo/tamaño registrados (referencia) |
| Memoria | Sesión de 1 h con 100 cambios de elemento | Sin crecimiento sostenido |
| Arranque | Frío/caliente | ≤ 3 s |

## 7. Gestión de defectos y criterios
- Severidades: **Crítica** (pérdida de datos/original dañado/bloqueo), **Alta** (requisito M roto), **Media**, **Baja**.
- **Criterio de salida de hito:** 0 críticas, 0 altas abiertas en lo implementado, pruebas CI verdes.
- **Criterio de MVP:** AT-01…AT-17 aprobadas en Windows 10 y 11; RNF M verificados.
- Regresión: la suite automática completa corre en CI; las AT críticas (02, 05, 07, 11, 13, 15) se repiten antes de cada release.

## 8. Matriz de trazabilidad (requisito → diseño → prueba)

| RF/RNF | Módulo principal | Pruebas |
|---|---|---|
| RF-02, 03, 04 | `AptitudeEvaluator`, `JobManager`, `FfmpegProcessToolchain` | UT aptitud, IT toolchain, AT-02, AT-15 |
| RF-05, 11, 19 | `PlayerController`, `FrameClock` | UT FrameClock, IT, AT-07 |
| RF-06…10, 13 | `SpeedPolicy`, `VelocityDriver` | UT SpeedPolicy (tablas), AT-03…06 |
| RF-12 | `PlayerController` | IT |
| RF-14…16 | `ViewportController` | UT, AT-08 |
| RF-17, 50…55 | `ProjectController`, `SqliteRepository` | IT repositorio, AT-01, AT-12 |
| RF-20…24 | `SegmentController` | UT, AT-09 |
| RF-30…35 | `JobManager`, `FfmpegProcessToolchain`, `SqliteRepository` | IT, AT-10, AT-11 |
| RF-40…45 | `SdlGamepad`, `InputMapper`, perfiles | UT mapper, humo SDL, AT-13 |
| RF-60, 64, 67 | QML + `InputMapper` | Qt Quick Test, AT-01 |
| RF-61…63 | `IWindowAspectLock` | AT-14 (manual) |
| RNF-01…05 | varios | §6 |
| RNF-09, 14 | `JobManager`, `SqliteRepository` | AT-15, revisión de código |
| RNF-11 | CI Linux | Compilación + UT en Linux |
