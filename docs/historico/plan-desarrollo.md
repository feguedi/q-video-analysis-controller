# Plan de desarrollo

> ⚠️ **Plan vigente = §11 de [`decisiones.md`](decisiones.md#11-impacto-en-el-plan-resumen-se-detalla-al-actualizar-el-plan)** (MVP en Windows + Xbox 360 para mediados de abril de 2027; Linux/macOS después; segmentos In/Out, SQLite, transcodificación y exportación de clips). La tabla de hitos de abajo es la versión inicial y se reescribe cuando se cierren las preguntas pendientes de `decisiones.md` (§12).
> Basado en el análisis de [`arquitectura.md`](arquitectura.md). Las estimaciones son orientativas (una persona, tiempo parcial) y dependen de las respuestas a las preguntas abiertas.

## Resumen de hitos

| Hito | Objetivo | Entregable verificable | Estimación |
|---|---|---|---|
| **0. Cimientos** | Un solo proyecto CMake que compile y reproduzca un video. | `cmake --build` genera un ejecutable que abre un archivo local con audio. | 2–4 días |
| **1. Núcleo de reproducción** | `PlayerController`, `FrameClock`, cuadro a cuadro y velocidad, con prueba de precisión. | Pruebas automáticas de seek/step y demo con teclado. | 1 semana |
| **2. Entrada con mando** | `GamepadSource` (SDL), `InputMapper`, `CommandBus`, `ModeManager`. | Controlar play/pausa/step/shuttle con Xbox y PlayStation. | 1 semana |
| **3. Zoom y pan** | `ViewportController` con gatillos y stick derecho. | Zoom analógico fluido y reset de vista. | 3–5 días |
| **4. Marcadores** | `MarkerModel`, lista, navegación, persistencia JSON. | Crear/saltar/borrar marcadores y que sobrevivan al reiniciar. | 1 semana |
| **5. UI completa con mando** | Biblioteca, panel de marcadores, ajustes, ayuda de botones, foco visible. | Toda la app operable sin teclado ni ratón (MVP). | 1–2 semanas |
| **6. Pulido y distribución** | Exportar, remapeo, vibración, instalador, licencias. | Instalador Windows y revisión de licencias. | 1–2 semanas |

**MVP = Hitos 0–5.**

## Detalle por hito

### Hito 0 — Cimientos
- [ ] `CMakeLists.txt` raíz con `add_subdirectory`; retirar el `.pro` vacío (o dejarlo documentado como obsoleto).
- [ ] Corregir `VideoPlayer/CMakeLists.txt`: usar `QtAVPlayer_SOURCES` en el target; activar `QT_AVPLAYER_MULTIMEDIA` para audio.
- [ ] Fijar **Qt 6.x** y eliminar ramas de compatibilidad Qt 5 (ver P1). QML sin versión en los `import`.
- [ ] Documentar/automatizar la instalación de FFmpeg en Windows (vcpkg o binarios *shared*).
- [ ] Quitar el video por defecto de la red; abrir archivo por argumento o diálogo.
- [ ] Agregar `README.md` con instrucciones de compilación.
- [ ] CI opcional (GitHub Actions, Windows) que compile.

### Hito 1 — Núcleo de reproducción
- [ ] Extraer la lógica de `VideoPlayer/main.cpp` a `PlayerController` (propiedades QML: `position`, `duration`, `frame`, `speed`, `playing`).
- [ ] `FrameClock`: conversión ms ↔ cuadro por `frameRate` del stream; manejo de VFR (frame rate variable).
- [ ] Prototipo de **retroceso cuadro a cuadro** y medición de coste en videos con GOP largo (riesgo principal).
- [ ] Pruebas con Qt Test sobre un clip de referencia pequeño del repo.

### Hito 2 — Entrada con mando
- [ ] Integrar **SDL2/SDL3 (solo gamepad)**; hilo de *polling* → señales Qt.
- [ ] Zona muerta radial, curvas, repetición de D-pad, detección de "mantener".
- [ ] `InputMapper` + perfil JSON por defecto (mapa de [`casos-de-uso.md`](casos-de-uso.md#mapa-de-controles-propuesto)).
- [ ] `CommandBus` y `ModeManager`; teclado como fuente equivalente para pruebas sin mando.
- [ ] Pruebas unitarias del mapper (eventos simulados) — no requieren hardware.
- [ ] Hot-plug y detección del tipo de mando (Xbox/PlayStation) para los iconos.

### Hito 3 — Zoom y pan
- [ ] `ViewportController` (escala 1×–16×, límites de pan, ajustar a ventana, 100 %).
- [ ] Zoom analógico con LT/RT; pan con stick derecho (velocidad proporcional al zoom).
- [ ] Zoom suave (interpolación) y centrado en el punto de interés.

### Hito 4 — Marcadores
- [ ] `MarkerModel` (`QAbstractListModel`) con tiempo, cuadro, etiqueta, nota, color.
- [ ] Siguiente/anterior marcador; líneas de marcador sobre la barra de tiempo.
- [ ] `ProjectStore`: JSON por video (huella: nombre + tamaño + duración, no solo ruta) y migración de versión de esquema.

### Hito 5 — UI completa con mando
- [ ] Pantallas: Biblioteca, Analizador, Lista de marcadores, Ajustes.
- [ ] Navegación por foco, anillo de foco visible, diálogos con A/B.
- [ ] Barra de ayuda contextual con iconos Xbox/PlayStation.
- [ ] Selector de etiquetas predefinidas y entrada de texto sin teclado.
- [ ] Aviso y pausa en desconexión de mando.
- [ ] Prueba de usabilidad con 2–3 personas usando solo el mando.

### Hito 6 — Pulido y distribución
- [ ] Exportar marcadores (CSV/JSON) y captura de cuadro.
- [ ] Remapeo de botones, vibración, vista guardada por marcador.
- [ ] Empaquetado con `windeployqt` + instalador; inclusión de DLL de FFmpeg y SDL.
- [ ] Revisión de licencias (GPL v3, QtAVPlayer, FFmpeg, SDL, Qt).

## Backlog / ideas futuras
- Dos videos lado a lado y sincronizados (comparar tomas).
- Dibujo/anotación sobre el cuadro (flechas, círculos) con stick.
- Medición (distancias/ángulos) con calibración.
- Gráfica de audio (forma de onda) en la línea de tiempo.
- Atajos de voz o modo "presentación".

## Estrategia de calidad
- **Pruebas unitarias (Qt Test)** para lo que no necesita hardware: mapper, ModeManager, FrameClock, MarkerModel, ProjectStore.
- **Mando simulado**: `GamepadSource` detrás de una interfaz, con implementación *fake* para pruebas y demos.
- Videos de referencia con cuadros numerados para verificar exactitud de step/seek.
- Checklist manual con Xbox 360, Xbox One/Series y DualShock 4/DualSense (y un clon).

---

## Preguntas abiertas

Ordenadas por impacto. Las **marcadas ★** bloquean decisiones de arquitectura.

### Tecnología
1. ★ **P1 – Versión de Qt**: el código actual soporta Qt 5.12–6.x. ¿Puedo asumir **solo Qt 6** (recomendado, y `QGamepad` ya no existe allí)? ¿Qué versión tienes instalada (ej. 6.5 LTS, 6.8 LTS)? ¿Y qué compilador (MSVC o MinGW)?
2. ★ **P2 – Plataformas**: ¿solo Windows, o también Linux/macOS? Cambia FFmpeg, aceleración por hardware y empaquetado.
3. **P3 – Dependencia SDL**: ¿te parece bien usar SDL (solo el módulo de mandos) para leer el mando? Es lo que da compatibilidad real con Xbox/PlayStation/clones. La alternativa es XInput (solo Xbox).
4. **P3b – ¿Qt Widgets o QML?** Propongo QML (Qt Quick), que es lo que ya hay en el repo. ¿Hay algún motivo para Widgets?

### Producto
5. ★ **P4 – "Keyframes"**: ¿te refieres a **marcadores que tú pones** (mi suposición) o a los **fotogramas clave (I-frames)** del video, o a ambas cosas? ¿Los keyframes llevan solo etiqueta o también notas, categorías, zoom/encuadre guardado?
6. ★ **P5 – "Análisis"**: ¿es análisis **manual** (humano mirando) o se espera **análisis automático** (detección de movimiento, tracking, IA, medición)? Cambia mucho el alcance.
7. **P6 – Tipo de videos**: formatos/códecs, resolución máxima (¿4K?), duración típica, ¿video de cámara fija, deportes, médico, laboratorio? Afecta el rendimiento del retroceso cuadro a cuadro y el GOP.
8. **P7 – Audio**: ¿importa el audio o el análisis es solo visual (se puede silenciar fuera de 1×)?
9. **P8 – Referencia**: del proyecto en Rust de Oliver Braunsdorf, ¿qué funciones quieres copiar tal cual y cuáles no? ¿Tienes el enlace o un listado de su mapa de botones?

### Interacción
10. **P9 – Mandos objetivo**: ¿qué mandos tienes para probar? ¿Quieres soporte del giroscopio/touchpad de PlayStation (no recomendado de inicio)?
11. **P10 – Texto sin teclado**: para nombrar marcadores, ¿aceptas etiquetas predefinidas + teclado en pantalla, o se asume que habrá teclado físico para eso?
12. **P11 – Modo de pantalla**: ¿ventana normal, pantalla completa o ambas? ¿Se usará en TV/proyector (interfaz "10-foot") o en monitor de escritorio?
13. **P12 – Gatillos para zoom**: propuse LT/RT para zoom y LB/RB para saltos. ¿Prefieres otra distribución (p. ej. zoom con stick derecho y pan con el izquierdo)?

### Proyecto
14. **P13 – Licencia**: el repo es GPL v3. ¿Es intencional? Afecta qué se puede mezclar con FFmpeg/QtAVPlayer y si se distribuirá comercialmente.
15. **P14 – Persistencia**: ¿los marcadores se guardan junto al video (archivo *sidecar*) o en una carpeta de datos de la app? ¿Hace falta compartirlos entre equipos?
16. **P15 – Calendario**: ¿hay fecha objetivo o demo próxima? Ajusto el alcance del MVP.
