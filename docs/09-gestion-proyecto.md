# 09 · Gestión del proyecto

> **SWEBOK v4 — KA Software Engineering Management, Software Engineering Process, Software Engineering Economics.** Versión 0.2 · 2026-12-04.

## 1. Ciclo de vida y proceso
**Incremental e iterativo** con iteraciones de **2 semanas** (estilo Scrum-ligero/Kanban para una persona):
- Cada fase termina con un **incremento demostrable** y una línea base (etiqueta Git).
- Tablero de GitHub Projects: *Backlog → En curso → Revisión → Hecho*.
- Revisión y retrospectiva breve al cierre de cada fase; actualización de riesgos y de la documentación.
- Los requisitos **[P]** se validan con el cliente al inicio de la fase que los usa.

## 2. Alcance del MVP (mediados de abril de 2027)
**Incluye (Windows + Xbox 360):** todos los RF con prioridad **M** y RNF **M** (01-requisitos). Resumen: verificación/conversión de video, control analógico con gatillos, cuadro a cuadro, zoom/pan, segmentos y bucle, proyectos/listas con SQLite, menú Start con exportar y etiquetar, ventana 16:9 y pantalla completa, navegación completa con mando, instalador.
**Excluye:** Linux/macOS en producción, otros mandos, remapeo visual de botones, exportar CSV, anotaciones.

## 3. Estructura de desglose del trabajo y calendario

Supuesto S-1 (confirmado, sin más colaboradores): **una persona**, ~25–30 h/semana. Hoy: **2026-12-04**. Entrega objetivo: **semana del 12-abr-2027**.

| Fase | Fechas | Contenido | Entregable / criterio de salida |
|---|---|---|---|
| **F0 Cimientos** | 7–18 dic 2026 | CMake raíz, Qt 6.12 + MinGW, FFmpeg GPL y SDL3 instalados, arreglar `VideoPlayer`, quitar descarga por defecto, CI Windows, estructura `src/`, LICENSE de QtAVPlayer, verificación del posible conflicto FFmpeg Qt/propio. | App compila y reproduce un video local con audio en CI. |
| **F1 Reproductor + velocidad** | 21 dic–15 ene | `PlayerController`, `FrameClock`, `SpeedPolicy`, `VelocityDriver` (adelante/atrás), `FrameCache` de GOP, audio mute ≠ 1×, ventana 16:9 y mínimo; **prototipo y medición del retroceso** (riesgo R1); teclado como fuente. *(incluye receso de fin de año)* | Demo: velocidad analógica simulada con teclado; AT-07 sobre video de GOP corto; decisión sobre plan B de retroceso. |
| **F2 Mando** | 18 ene–5 feb | `SdlGamepad`, hot-plug, `InputMapper`, `ModeManager`, perfil Xbox 360 JSON, navegación por foco con teclas sintéticas, barra de ayuda, diagnóstico de mando. | AT-03…06, AT-13 con mando real. |
| **F3 Verificación y conversión** | 8–19 feb | `LibavProbe`, `AptitudeEvaluator`, `JobManager`, `FfmpegProcessToolchain`, vista Importar/Convertir, copia `_analisis.mp4`. | AT-02, AT-15. |
| **F4 Zoom/pan y segmentos** | 22 feb–12 mar | `ViewportController`, `SegmentController` (In/Out, bucle), línea de tiempo con segmentos. | AT-08, AT-09. |
| **F5 Datos y proyectos** | 15–26 mar | SQLite + migraciones, proyectos, lista de reproducción, vistas Dashboard/Ajustes, LB/RB, relocalización básica. | AT-01, AT-12. |
| **F6 Exportar, etiquetar, pulido** | 29 mar–9 abr | Menú Start, exportar clip, etiquetas con combo, metadatos, pantalla completa, vista Ayuda, accesibilidad, i18n es/en. | AT-10, AT-11, AT-14. |
| **F7 Estabilización y release** | 12–16 abr | Instalador, avisos de licencia, manual breve, pruebas AT completas en Win 10/11, corrección de defectos. | **MVP v1.0.0.** |
| **Post-MVP** | mayo en adelante | Linux/macOS (adaptadores de plataforma), más perfiles de mando, remapeo, CSV. | |

**Holgura:** prácticamente nula (≈ 19 semanas para 8 fases). Reducciones de alcance preparadas si el riesgo R1 o R2 se materializa, en este orden: (1) postergar etiquetas en **metadatos de archivo** (quedan solo en SQLite); (2) simplificar vistas de Proyectos/Ajustes; (3) exportar solo con recodificación; (4) limitar `ModoLimitado`.

## 4. Estimación
Estimación por **fases con rango** (pesimista/optimista) en semanas-persona; se recalibra con la velocidad real tras F1.

| Fase | Opt. | Prob. | Pes. |
|---|---|---|---|
| F0 | 1.5 | 2 | 3 |
| F1 | 3.5 | 4.5 | 6.5 |
| F2 | 2 | 2.5 | 3.5 |
| F3 | 2 | 2.5 | 3.5 |
| F4 | 2 | 3 | 4 |
| F5 | 2 | 2.5 | 3.5 |
| F6 | 2 | 2.5 | 4 |
| F7 | 0.5 | 1 | 2 |
| **Total** | **15.5** | **20.5** | **30** |

El **escenario probable (20.5 sem)** **excede el plazo en ~1.5 semanas** y el **pesimista (30 sem)** lo excede con claridad ⇒ el recorte de alcance de §3 debe planearse desde ahora, no al final. *(Estimaciones de juicio experto, no medidas; el GOP corto con caché agregó ~1 semana respecto a la versión 0.1.)*

## 5. Registro de riesgos

Probabilidad (P) e Impacto (I): A/M/B.

| ID | Riesgo | P | I | Mitigación / contingencia | Disparador |
|---|---|---|---|---|---|
| R1 | Retroceso fluido y cadencia baja no logrables con QtAVPlayer. | M | A | Prototipo temprano (F1); caché de cuadros propia; render propio sobre libav; exigir GOP corto. | Medición F1 falla RNF-03. |
| R2 | Calendario insuficiente (estimación pesimista > plazo). | A | A | Recorte de alcance (§3); revisión de velocidad tras F1; trabajar vistas [P] de forma mínima. | Fin de F2 con > 1 semana de atraso. |
| R3 | Instalación/compatibilidad de FFmpeg y SDL3 con MinGW. | M | M | F0 dedicada; documentar; MSYS2 fijado; script de preparación. | Falla de enlace en F0. |
| R4 | Conflicto con el FFmpeg interno de Qt Multimedia. | B | A | Verificar en F0; backend alternativo de Qt Multimedia. | Cuelgue/crash al cargar DLL. |
| R5 | `stepBackward()`/exactitud de cuadro inexactos. | M | M | Prueba F1; paso propio con `FrameClock`. | AT-07 con errores. |
| R6 | Requisitos de vistas [P] cambian tarde. | A | M | Validar con cliente al inicio de cada fase; ADR/versión de requisitos. | Cambio fuera de fase. |
| R7 | Licenciamiento (QtAVPlayer, FFmpeg, patentes) bloquea una distribución comercial. | M | M | §08; pendientes legales; GPL por ahora. | Plan de venta. |
| R8 | Conversión lenta (4K, equipos modestos). | M | M | Presets `veryfast`, acelerar con codificador por hardware si existe, advertir tamaño/tiempo, cancelable. | Conversión > 1× duración. |
| R9 | Dependencia de API privada de Qt (`MultimediaQuickPrivate`). | M | M | Fijar versión; aislar adaptador. | Actualización de Qt. |
| R10 | Persona única: enfermedad/ausencia. | M | A | Documentación al día, CI, tareas pequeñas. | — |
| R11 | Mando Xbox 360 inalámbrico sin receptor/driver. | B | M | Cable o receptor original; prueba de humo con otro mando. | — |
| R12 | Copias de análisis de mayor tamaño que el original (GOP 12 ≈ 1–2×, por medir). | M | B | Mostrar tamaño estimado; permitir borrar copias; CRF/N configurables. | Disco lleno. |
| R13 | QtAVPlayer no probado con **Qt 6.12** / cambios en API privada de Multimedia. | M | A | Compilar y probar en F0; parche local documentado; aislar adaptador. | Falla de compilación o ejecución en F0. |
| R14 | Rendimiento en el **hardware mínimo** (i3/Ryzen 3, GPU 2 GB): decodificación 4K/HEVC, memoria de caché. | M | M | Medir pronto; caché adaptable; 4K de mejor esfuerzo; avisar al usuario. | RNF-02/03 no se cumplen en el equipo de referencia. |

## 6. Economía de la ingeniería de software (resumen)
- **Costo de licencias:** MVP **sin costo** (Qt LGPL/GPL, FFmpeg GPL, SDL zlib, SQLite). Licencia comercial de Qt solo si se opta por modelo propietario sin cumplir LGPL.
- **Costo de hardware de pruebas:** mando Xbox 360 + receptor (si inalámbrico), un segundo mando genérico, dos equipos o VM (Win 10/11), máquina Linux/macOS para post-MVP.
- **Costo de oportunidad:** las decisiones que más impactan el esfuerzo son el soporte multiplataforma (post-MVP) y la conversión/exportación (F3/F6).
- **Compromiso (trade-off) explícito:** GOP corto + caché usa menos disco que all-intra, a cambio de más complejidad (caché, precarga) y memoria (ADR-007/014).

## 7. Comunicación y seguimiento
- Revisión al final de cada fase con el cliente (demo corta con mando).
- Métricas de seguimiento: *burn-up* de requisitos M, defectos por severidad, cobertura, latencia p95.
- Fuente única de verdad: `docs/` + issues de GitHub.

## 8. Preguntas abiertas que condicionan este plan
Ver `README.md` (sección "Pendientes con el cliente").
