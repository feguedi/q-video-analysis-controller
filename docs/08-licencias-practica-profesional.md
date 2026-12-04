# 08 · Licencias y práctica profesional

> **SWEBOK v4 — KA Software Engineering Professional Practice (aspectos legales y éticos) y Software Engineering Economics (costo de licenciamiento).** Versión 0.2 · 2026-12-04.
> **Aviso:** orientación técnica, **no asesoría legal**. Revisar con un abogado antes de comercializar.

## 1. Situación
El repositorio es **GPL v3** (decisión vigente del cliente). Se publica en GitHub como código abierto.

## 2. Inventario de dependencias

| Componente | Licencia | Notas |
|---|---|---|
| Código propio | GPL v3 | Titular: el propietario del repositorio. |
| **Qt 6.12** (módulos usados) | LGPL v3 / GPL v3 / comercial | Compatible con GPL v3. Enlace dinámico. |
| **FFmpeg** | **LGPL v2.1+** por defecto; **GPL v2+/v3** si se compila con `--enable-gpl` (+ `--enable-version3`) | Ver §3. |
| **x264** (libx264) | GPL v2+ | Solo en compilación GPL de FFmpeg. |
| **QtAVPlayer** (`libs/`) | **No incluida en el repo** | Verificar en el repositorio original y agregar `LICENSE`. |
| **SDL3** | zlib | Sin restricciones. |
| **SQLite** | Dominio público | |
| Proyecto de referencia (O. Braunsdorf) | Ver su repositorio | Si no se copia código, solo se toma la idea: sin obligación. |

## 3. Impacto de la compilación de FFmpeg (pregunta H)

### 3.1 Qué cambia entre una compilación **GPL** y una **LGPL**
**Lo que NO cambia** (ambas): abrir y decodificar prácticamente todos los formatos y códecs (H.264, HEVC, MPEG-2, VP9, AAC… con los decodificadores nativos), sondeo, demux/mux, copia de flujo (`-c copy`), metadatos, cortes en cuadros clave, filtros de escalado/recorte, aceleración de decodificación por hardware. **Toda la reproducción, análisis, retroceso y corte sin recodificar funciona igual.**

**Lo que SÍ cambia** (solo **codificación por software**):

| Capacidad | Build **GPL** (`--enable-gpl`) | Build **LGPL** |
|---|---|---|
| Codificar **H.264 por software** (`libx264`) con `-crf`, `-preset`, `-g 1` | ✅ Disponible, calidad y control máximos, idéntico en todos los SO | ❌ No incluye x264 |
| Alternativas H.264 | — | Codificadores **por hardware** (`h264_nvenc`, `h264_qsv`, `h264_amf`, `h264_mf`, `h264_vaapi`, `h264_videotoolbox`): dependen de la GPU/driver del usuario, calidad/control variables; `libopenh264` (BSD) si se compila, con limitaciones |
| Intra-frame alternativos | — | Codificadores nativos LGPL: **ProRes** (`prores_ks`), **DNxHD/HR**, **MJPEG**, **FFV1**: software, multiplataforma, pero **no son H.264** y generan archivos grandes |
| HEVC por software (`libx265`) | ✅ | ❌ |
| Algunos filtros de posprocesado | ✅ (GPL) | ❌ |
| AAC | ✅ (nativo, LGPL) | ✅ |

### 3.2 Consecuencias para este proyecto
- El cliente fijó **H.264** (RC-06) para la copia de análisis y los clips. **Con una compilación GPL, el requisito se cumple por software en cualquier PC.** Con LGPL solo se cumpliría en equipos con codificador H.264 por hardware (no garantizado) o cambiando el códec a uno LGPL (ProRes/DNxHR), lo que contradice RC-06.
- Como el proyecto **ya es GPL v3**, usar FFmpeg+x264 en modo GPL **no agrega restricciones nuevas** (GPL v2+ es compatible con GPL v3). **Decisión (ADR-008): compilar/obtener FFmpeg en modo GPL.**
- Si más adelante se opta por **licencia propietaria**, habría que pasar a un FFmpeg **LGPL** (enlace dinámico) y reemplazar la codificación por software: por eso `IMediaToolchain` recibe un **perfil de codificación** configurable (`libx264` | `h264_nvenc` | `h264_mf` | `prores_ks` | …), y el CI incluye una configuración "LGPL" que verifica que el dominio no dependa de `libx264`.
- **Patentes (H.264/HEVC):** HEVC también está cubierto por patentes; el MVP solo **decodifica** HEVC (decodificador nativo de FFmpeg) y **codifica** H.264.
- **Patentes (H.264):** distribuir un **codificador** H.264 puede requerir licenciamiento de patentes en algunos usos comerciales, independiente de GPL/LGPL. Para distribución gratuita/de código abierto el riesgo es menor; consultar antes de vender.
- **Binarios de terceros:** muchos builds precompilados "full" de Windows son GPL y a veces **`--enable-nonfree`** (no redistribuibles). Para el instalador conviene un build **propio o de una fuente que publique sus flags** (`ffmpeg -buildconf`), sin `nonfree`.

### 3.3 Obligaciones al distribuir con GPL v3
1. Entregar o poner a disposición el **código fuente correspondiente** (de la app y de FFmpeg/x264 con sus flags de compilación y versión).
2. Incluir el texto de **GPL v3** y los avisos de cada componente (`THIRD-PARTY-NOTICES.md`).
3. Mantener los avisos de copyright; indicar modificaciones.
4. No agregar restricciones adicionales a los receptores.

## 4. Pasar a un modelo comercial (referencia para el futuro)
| Opción | Qué implica |
|---|---|
| **A. Mantener GPL v3** y cobrar servicio, soporte o binarios | Permitido por la GPL; es lo vigente. |
| **B. Licencia propietaria** | Requiere: ser titular de **todo** el código propio (o contar con cesión de colaboradores); Qt bajo **LGPL** (enlace dinámico + permitir reemplazo) o licencia comercial; FFmpeg **LGPL**; QtAVPlayer con licencia compatible; cambiar la licencia del código nuevo (lo ya publicado sigue siendo GPL para quien lo obtuvo). |
| **C. Doble licencia (GPL + comercial)** | Requiere titularidad única del copyright; típico para proyectos con comunidad. |
Recomendación: el cliente confirmó que **no habrá colaboradores**, por lo que es titular único del copyright y B o C serían viables en el futuro. Si eso cambia, exigir un acuerdo de cesión de derechos (**CLA**) antes de aceptar contribuciones y mantener el compilado LGPL probado en CI.

## 5. Práctica profesional
- **Atribución:** mencionar el proyecto de Oliver Braunsdorf como inspiración en el README; no copiar código sin cumplir su licencia.
- **Marcas:** "Xbox" y "PlayStation" son marcas de sus titulares; usar nombres solo de forma descriptiva ("compatible con mandos Xbox 360"), no logotipos propios ni sugerir afiliación.
- **Contenido del usuario:** los videos son del usuario; la app no los envía a ningún sitio. Respetar derechos de autor de los videos analizados es responsabilidad del usuario.
- **Accesibilidad e inclusión:** foco visible, contraste, tamaño de texto; alternativas de teclado.
- **Honestidad técnica:** la documentación debe declarar límites conocidos (macOS + Xbox 360, Wayland, retroceso en videos no aptos).
- **Datos personales:** al no recopilarse, no aplica política de privacidad extensa; aun así, declararlo en el README.
- **Código de ética:** ACM/IEEE-CS *Software Engineering Code of Ethics* como referencia de conducta profesional.

## 6. Pendientes legales
1. Obtener y agregar el `LICENSE` de **QtAVPlayer** y verificar compatibilidad.
2. Elegir y documentar la fuente/compilación de FFmpeg (flags) para el instalador.
3. Crear `THIRD-PARTY-NOTICES.md`.
4. Si hubo código tomado del proyecto de Braunsdorf, revisar su licencia.
