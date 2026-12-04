# Registro de decisiones

> Respuestas del usuario a las preguntas P1–P16 y su impacto. **Este documento manda sobre `arquitectura.md`, `plan-desarrollo.md` y `casos-de-uso.md` donde haya contradicción** (esos tres se actualizan en la siguiente iteración, ver sección 9).

## 1. Visión consolidada

Reproductor de escritorio **tipo "Hudl"** controlado por mando (**Xbox 360 de inicio**), que replica el comportamiento del reproductor de video de la Xbox 360:

- Gatillos **analógicos** controlan la velocidad: presión leve = cámara lenta, presión total = avance rápido; soltar = pausa. LT = hacia atrás, RT = hacia adelante.
- Trabajo por **lista de reproducción** (clips y videos), no por video individual.
- El analista **concluye viendo**: análisis manual, sin visión por computadora.
- Funciones tomadas de Hudl: **bucle de una jugada**, **cámara lenta**, **fast-forward/rewind**, **cortar clips a archivo** y **etiquetarlos** (metadatos).

## 2. Decisiones

| # | Tema | Decisión | Estado |
|---|---|---|---|
| 1 | Qt | **Qt 6.8 LTS + MinGW** (Windows). Sin `QGamepad` → **SDL** (ver §3). | ✅ |
| 2 | Plataformas | Windows, Linux y macOS. FFmpeg y aceleración por hardware por plataforma, con **respaldo por software** si no hay GPU compatible. | ✅ (macOS: ver riesgos) |
| 3 | Mando | Prioridad **Xbox**; a futuro **detección automática del tipo de mando** y carga de su perfil. | ✅ |
| 4 | UI | **QML**. Widgets solo si QML no pudiera leer el mando (no es el caso: el mando se lee en C++ y se inyecta). | ✅ |
| 5 | "Keyframes" | Son **segmentos con inicio y fin** (punto de entrada / salida) para reproducir en bucle. No son I-frames. | ✅ cambia el modelo (§4) |
| 6 | Análisis | Manual (la persona saca conclusiones). | ✅ |
| 7 | Códecs | Si el video no es apto para búsqueda/retroceso fluido → **transcodificar** a un archivo nuevo en la **misma carpeta con otro nombre**. | ✅ (§5) |
| 8 | Audio | **Silenciado cuando velocidad ≠ 1×**. | ✅ |
| 9 | Referencia | Funciones Hudl: bucle, cámara lenta, FF/RW, recorte a clips con etiquetas en metadatos. | ✅ |
| 10 | Mandos de prueba | Solo Xbox 360 (con cable/receptor en PC). | ✅ |
| 11 | Texto | **Teclado físico** para escribir. | ✅ |
| 12 | Ventana | Escenario **16:9** con tamaño mínimo + pantalla completa. | ✅ (ver pregunta A) |
| 13 | Controles | Ver §6 (sustituye al mapa anterior). | ✅ con dudas abiertas |
| 14 | Licencia | Ver §7. | ⚠️ requiere decisión |
| 15 | Persistencia | **SQLite** (+ archivos JSON para perfiles de mando). Ver §8. | ✅ |
| 16 | Fecha | MVP a **mediados de abril de 2027** (~4.5 meses desde hoy, 4-dic-2026). | ✅ |

## 3. Reemplazo de `QGamepad`

`QGamepad` pertenecía a Qt 5 y no está en Qt 6.8. Opciones evaluadas:

| Opción | Veredicto |
|---|---|
| **SDL3 (o SDL2) `Gamepad`/`GameController`** | **Elegida.** Mapa lógico unificado (Xbox, PlayStation, Switch, clones), base de datos de mapeos comunitaria, hot-plug, vibración, identifica el **tipo de mando** (`SDL_GetGamepadType`) → habilita el requisito de "cargar el perfil según el mando". Zlib: compatible con uso comercial. Multiplataforma. |
| `QtGamepad` portado a Qt 6 (forks de terceros) | No recomendado: mantenimiento incierto; atado a versiones de Qt. |
| XInput / Windows.Gaming.Input | Solo Windows y solo Xbox. Descartado por el requisito multiplataforma. |
| GLFW joystick / libusb / hidapi directo | Más trabajo, sin base de mapeos. |

Notas: SDL3 es la versión actual; SDL2 sigue ampliamente disponible. Se decide al empezar el Hito 0 según disponibilidad en MSYS2/Homebrew/apt (pregunta B).

**Arquitectura**: SDL queda encapsulado en `GamepadSource` (hilo propio, polling) → eventos lógicos → `InputMapper` → `Command`. El perfil se elige por `tipo de mando` → archivo `profiles/xbox360.json`, `profiles/dualsense.json`, etc.

## 4. Cambio de modelo: de "marcador" a "segmento"

El usuario define **inicio y fin** de una jugada. Modelo:

```
Segmento (Clip lógico)
  id, videoId, inicio_ms, fin_ms, inicio_cuadro, fin_cuadro,
  título, etiquetas[], nota, bucle(bool), velocidad_por_defecto, creado_en
```

- **Marcar entrada (In)** y **marcar salida (Out)** → crea o edita un segmento.
- **Reproducir en bucle** un segmento: al llegar a `fin` vuelve a `inicio`.
- **Exportar clip**: genera un archivo del segmento (§5) con metadatos.
- Los marcadores puntuales siguen siendo posibles (segmento con inicio = fin), pero no son prioridad.

## 5. Códecs, transcodificación y recorte

### Por qué importa
`QAVPlayer` solo reproduce **hacia adelante** (`setSpeed` es un multiplicador positivo; no hay reproducción inversa) y `stepBackward()` se implementa con `seek()` (ver `libs/QtAVPlayer/qavplayer.cpp`, línea ~1091). Con videos de **GOP largo** (H.264/H.265 de cámaras y de streaming, un fotograma completo cada 1–10 s) retroceder es lento e impreciso porque cada cuadro depende de los anteriores.

### Estrategia propuesta
1. **Al importar**: analizar con libavformat/ffprobe el códec y el **intervalo entre I-frames**.
2. **"Apto"** = intra-frame (todos los cuadros son clave: ProRes, DNxHR, MJPEG, H.264 *all-intra*) **o** GOP corto (umbral configurable, p. ej. ≤ 2 cuadros–0.5 s; por definir con pruebas).
3. **Si no es apto**: ofrecer transcodificar a `nombre_analisis.<ext>` en la misma carpeta (original intacto). Formato destino candidato: **H.264 con `-g 1` (all-intra) en MP4/MOV** (compatible y compacto) o ProRes/DNxHR (más pesado, más estándar profesional). A decidir con medición.
4. La reproducción hacia **atrás** se emula: temporizador que ejecuta `seek`/paso al cuadro anterior a la cadencia pedida por el gatillo. Con material all-intra el costo es bajo.
5. **Recorte a clips**: con material all-intra se puede cortar **sin recodificar** (`-c copy`) y con exactitud de cuadro. En material no apto, el corte exacto exige recodificar.
6. **Etiquetas en metadatos**: con FFmpeg (`-metadata title=… comment=… keywords=…`) se escribe en el contenedor. Cada formato soporta campos distintos (MP4/MOV vs. MKV). Las etiquetas también se guardan en SQLite como fuente de verdad (para búsqueda), y los metadatos del archivo son la copia portátil.

> Impacto técnico: además de reproducir, la app necesita **transcodificar y cortar**. Eso exige invocar FFmpeg (por API `libav*` o por proceso `ffmpeg` empaquetado). Decisión pendiente (pregunta C).

## 6. Control de velocidad con gatillos (comportamiento "Xbox 360")

### Comportamiento deseado (del usuario)
- Gatillo **levemente** presionado → ~**4 cuadros por segundo**; **al soltarlo, el video se pausa**.
- Gatillo **a fondo** → **2×**.
- **RT** = hacia adelante, **LT** = hacia atrás (rewind).

### Curva propuesta (analógica, 0.0–1.0)
| Presión | Resultado |
|---|---|
| < 0.05 (zona muerta) | Pausa |
| 0.05 | ≈ 4 cuadros/s (mínimo) |
| 0.05 → 1.0 | Interpolación **logarítmica/exponencial** entre 4 fps y 2× |
| 1.0 | 2× la velocidad nativa |

Para un video de 30 fps: 4 fps = 0.13×, 2× = 60 fps "efectivos". La interpolación exponencial hace que la zona de cámara lenta (la más útil) tenga más recorrido físico del gatillo. Parámetros (mínimo, máximo, curva, zona muerta) **configurables por perfil**.

### Reglas
- Soltar el gatillo = pausa inmediata (como en la Xbox 360).
- Velocidad ≠ 1× ⇒ **audio silenciado** (decisión #8). A 1× exacto y reproducción normal (botón de reproducir) ⇒ audio activo.
- Hacia atrás con LT usa la misma curva (ver §5.4).
- Si ambos gatillos a la vez: tiene prioridad el último que se pulsó (o pausa) — pregunta E.

> Nota técnica: 4 cuadros/s significa mostrar un cuadro nuevo cada 250 ms. Con `setSpeed(0.13)` el audio se silencia; lo importante es que el video avance a esa cadencia sin saltos. Se validará en el Hito 1.

## 7. Licencia (venta comercial) — orientación, no asesoría legal

Situación actual: el repositorio es **GPL v3**.

1. **Eres el titular de tu propio código**, así que puedes cambiar la licencia de **lo que tú escribes** (incluso a propietaria) **siempre que**: (a) todo el código sea tuyo (o de colaboradores que cedan derechos), y (b) las dependencias lo permitan. Los commits ya publicados bajo GPL siguen siendo GPL para quien ya los obtuvo.
2. **Qt**: la mayoría de módulos están bajo **LGPL v3** (y GPL) o licencia comercial. Venta comercial con LGPL es posible si: enlazas **dinámicamente**, permites reemplazar las DLL, incluyes los avisos de licencia y no usas módulos solo-GPL. **Atención**: `MultimediaQuickPrivate` es API privada; no cambia la licencia pero te ata a la versión exacta de Qt. La licencia comercial de Qt quita esas obligaciones (de pago).
3. **FFmpeg**: es **LGPL v2.1+** si se compila *sin* `--enable-gpl` / `--enable-nonfree`. Muchos binarios precompilados (incluidos algunos de MSYS2 y gyan.dev "full") **activan módulos GPL** (x264, x265…) → obligarían a distribuir tu app bajo GPL. Para venta propietaria hay que usar una compilación **LGPL** y enlazar dinámicamente. Además, **patentes de códecs** (H.264/H.265, AAC) pueden requerir licencias de terceros aparte del copyright.
4. **QtAVPlayer** (código vendido en `libs/`): sus cabeceras solo indican copyright del autor; **la licencia no está incluida en el repo**. Hay que **verificarla en el repositorio original** antes de decidir (conviene agregar su LICENSE a `libs/QtAVPlayer/`).
5. **SDL**: zlib — sin restricciones comerciales.
6. **SQLite**: dominio público.
7. **Proyecto de Oliver Braunsdorf**: si **no copiaste código**, solo ideas/funcionalidades, no hay obligación de licencia. Si hay código copiado, rige su licencia (revisar el repositorio original).

**Opciones realistas**
- **A. Mantener GPL v3** y vender servicio/soporte/binarios (permitido por la GPL). Lo más simple.
- **B. Licencia propietaria** para tu código, usando Qt bajo LGPL + FFmpeg LGPL (enlace dinámico) + QtAVPlayer (si su licencia lo permite). Requiere retirar GPL del repositorio hacia adelante.
- **C. Doble licencia** (GPL + comercial): común, requiere ser titular único del copyright.

**Recomendación**: decidir antes de aceptar contribuciones externas, y construir desde ya contra una compilación **LGPL de FFmpeg** para no atarte a GPL. Consulta un abogado antes de comercializar.

## 8. Persistencia

**SQLite** (módulo `Qt SQL`, driver `QSQLITE`) como almacén principal: es la opción correcta para datos relacionales (listas, segmentos, etiquetas, historial) con búsqueda y consistencia transaccional. Complementos:

| Dato | Dónde |
|---|---|
| Proyectos, listas de reproducción, videos y clips, segmentos, etiquetas, recientes, relación original ↔ transcodificado | SQLite |
| Perfiles de mando (mapas de botones, curvas) | **JSON** en carpeta de datos del usuario (editable y compartible), referenciados desde SQLite |
| Preferencias simples (tamaño de ventana, último directorio, idioma) | `QSettings` (o tabla `settings` en SQLite para tener todo en un lugar) |
| Etiquetas portátiles de clips exportados | Metadatos del archivo (§5.6) |

Puntos de diseño: tabla `schema_version` con migraciones; rutas **relativas a la carpeta del proyecto** cuando sea posible (para mover carpetas) y huella (tamaño + duración + hash parcial) para reencontrar videos movidos; base en la carpeta estándar de datos de la app por plataforma (`QStandardPaths::AppDataLocation`).

## 9. Mapa de controles v2 (Xbox 360)

Reemplaza al de `casos-de-uso.md`. Mapa **propuesto** que respeta lo que pediste; lo que **no** definiste lo cubro con convenciones estándar y está marcado con (¿?) para tu confirmación.

### Modo Analizador
| Control | Acción |
|---|---|
| **RT** (analógico) | Avance: cámara lenta → 2× según presión; soltar = pausa |
| **LT** (analógico) | Retroceso: lento → 2× |
| **Stick izquierdo** | **Pan** (desplazar la imagen con zoom) |
| **Stick derecho (vertical)** | **Zoom** in/out (arriba = acercar) |
| **LB / RB** | Clip/video **anterior / siguiente** de la lista de reproducción |
| **A** | Reproducir / pausar a 1× (¿?) |
| **D-pad ←/→** | Cuadro −1 / +1 (¿?) |
| **D-pad ↑/↓** | Subir/bajar volumen (¿?) |
| **X** | Marcar **entrada** (In) del segmento (¿?) |
| **Y** | Marcar **salida** (Out) del segmento (¿?) |
| **B** | Atrás / cerrar panel (estándar) |
| **R3** (clic stick derecho) | Restablecer zoom y pan (¿?) |
| **L3** (clic stick izquierdo) | Activar/desactivar **bucle** del segmento actual (¿?) |
| **Start** | Abrir panel de lista de reproducción / menú (¿?) |
| **Back** | Pantalla completa / ajustes (¿?) |

### Modo Menú / Lista / Diálogos (estándar)
D-pad y stick izquierdo = mover foco · **A** aceptar · **B** atrás · **X/Y** acciones secundarias contextuales · **LB/RB** cambiar pestaña.

> Pendientes: guardar clip a archivo (exportar) y etiquetar necesitan botón o menú. Propongo **menú contextual con Start** → "Exportar clip", "Etiquetar", "Borrar segmento" para no gastar botones directos.

## 10. Riesgos nuevos

| Riesgo | Mitigación |
|---|---|
| **Mando Xbox 360 en macOS**: el SO no lo soporta de forma nativa (requiere driver de terceros). En Windows funciona (XInput) y en Linux con el controlador `xpad`. | Documentarlo; el diseño ya admite otros mandos por SDL; probar en macOS con un Xbox One/Series o similar. (Por verificar en pruebas reales.) |
| Retroceso a baja cadencia sobre material no apto | Transcodificación obligatoria/ofrecida (§5); medir en Hito 1. |
| `stepBackward()` de QtAVPlayer usa `pts - videoFrameRate()` (línea ~1099); parece mezclar unidades. | Verificar con prueba de exactitud de cuadro; si falla, implementar paso propio con `FrameClock`. |
| **Tres plataformas × FFmpeg × aceleración por hardware** consume mucho tiempo antes de abril. | **MVP en Windows**; Linux/macOS como Hito posterior (ver plan). Respaldo por software siempre disponible. |
| Distribuir FFmpeg con códecs patentados/GPL. | §7. |
| Metadatos de archivo variables por contenedor. | SQLite como fuente de verdad. |
| Mantener 16:9 al redimensionar. | Escenario 16:9 con *letterbox* interno (la ventana es libre, el contenido mantiene proporción); evita hacks de la ventana nativa. |

## 11. Impacto en el plan (resumen; se detalla al actualizar el plan)

- **Hito 0**: MinGW 13 + Qt 6.8 + **FFmpeg LGPL** por MSYS2/vcpkg; SDL; CMake raíz.
- **Hito 1**: reproducción, prueba de exactitud, **curva de gatillo + retroceso emulado**.
- **Hito 2**: mando (SDL Xbox 360), perfiles por tipo.
- **Hito 3**: zoom/pan con sticks.
- **Hito 4**: segmentos (In/Out), bucle, SQLite, lista de reproducción.
- **Hito 5**: transcodificación a copia "apta" + exportar clips con metadatos.
- **Hito 6**: UI completa con mando, pantalla completa/16:9.
- **Hito 7 (post-MVP)**: Linux y macOS, detección automática de otros mandos.
- **MVP (mediados de abril 2027): Windows + Xbox 360**, hitos 0–6.

## 12. Preguntas pendientes

Ver la lista en el último mensaje de la conversación; al responderlas se incorporan aquí y se reescriben plan, arquitectura y casos de uso.

- **A.** ¿Redimensión de la ventana libre con letterbox 16:9 interno, o proporción fija de la ventana?
- **B.** ¿SDL3 (actual) o SDL2 (más disponible en repos)?
- **C.** Transcodificación/corte: ¿API `libav*` (integrado) o `ffmpeg` como proceso empaquetado?
- **D.** Formato destino de la copia "apta" y de los clips exportados.
- **E.** Ambos gatillos a la vez, "4 cuadros/s" como absoluto, y retroceso hasta el inicio del video.
- **F.** Mapa de botones marcados (¿?) en §9.
- **G.** Modelo de lista de reproducción/proyecto.
- **H.** Licencia (A/B/C de §7) y QtAVPlayer.
- **I.** Etiquetas: texto libre, catálogo, o ambos.
- **J.** Alcance de Linux/macOS en el MVP.
