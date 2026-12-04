# 01 · Especificación de requisitos de software (SRS)

> **SWEBOK v4 — KA Software Requirements.** Estructura inspirada en ISO/IEC/IEEE 29148.
> Versión 0.2 · 2026-12-04 · Estado: borrador para validación del cliente.
> Marcas de estado: **[C]** confirmado por el cliente · **[P]** propuesto por el equipo, pendiente de validar.

## 1. Introducción

### 1.1 Propósito
Definir qué debe hacer y con qué calidad el sistema **q-video-analysis-controller** (nombre de trabajo), para guiar diseño, construcción, pruebas y aceptación.

### 1.2 Alcance
Aplicación de escritorio (Qt 6.12 LTS, C++17, QML) para **analizar videos** manejada **principalmente con un mando de videoconsola** (Xbox 360 en el MVP). Replica el comportamiento del reproductor de video de la Xbox 360 (velocidad analógica con gatillos) y añade funciones del tipo Hudl: segmentos en bucle, cámara lenta, avance/retroceso rápido, recorte de clips a archivo y etiquetado. El análisis es **manual**: la persona saca sus propias conclusiones viendo el video. **[C]**

**Fuera de alcance del MVP:** análisis automático (visión por computadora), edición multipista, streaming, Linux/macOS en producción (se preserva portabilidad), mandos distintos de Xbox 360 (se preserva el mecanismo de perfiles), dibujo/anotación sobre el cuadro.

### 1.3 Partes interesadas

| Parte | Interés |
|---|---|
| **Analista** (usuario final) | Revisar videos con fluidez usando solo el mando. |
| **Propietario/desarrollador** | Entregar el MVP a mediados de abril de 2027; licencia GPL v3 por ahora. |
| **Comunidad de código abierto** | Código en GitHub (GPL v3). |

### 1.4 Glosario

| Término | Definición |
|---|---|
| **Proyecto** | Unión de una **lista de reproducción** ordenada de **videos** y **clips**, con sus segmentos y etiquetas. **[C]** |
| **Video** | Archivo multimedia fuente. |
| **Segmento** | Intervalo con **inicio (In)** y **fin (Out)** dentro de un video; se puede reproducir en bucle. (Lo que el cliente llama "keyframes".) **[C]** |
| **Clip** | Archivo de video generado al exportar un segmento. |
| **Copia de análisis** | Archivo H.264 *intra-frame* generado de un video no apto, en la misma carpeta y con otro nombre. |
| **Video apto** | Video cuyo intervalo máximo entre cuadros clave es ≤ N cuadros (por defecto 12) y que se puede decodificar (ver RF-03). |
| **GOP** | Grupo de cuadros entre dos cuadros clave (I-frames). |
| **GOP corto** | GOP de N cuadros o menos; permite decodificar hacia adelante un grupo pequeño y servirlo al revés desde la **caché de cuadros**. |
| **Intra-frame (all-intra)** | Todos los cuadros son clave; permite saltar a cualquier cuadro sin depender de otros. |
| **Mando/gamepad** | Dispositivo de entrada tipo Xbox 360/PlayStation. |
| **Perfil de mando** | Archivo que asigna acciones a controles lógicos de un tipo de mando. |
| **Gatillos** | LT/RT, controles analógicos de 0 a 1. |
| **Zona muerta** | Rango inicial de un control analógico que se ignora. |
| **Foco** | Elemento de UI actualmente seleccionado con el mando. |

### 1.5 Referencias
`docs/08-licencias-practica-profesional.md`, `docs/03-arquitectura.md`; SWEBOK v4 (IEEE CS); ISO/IEC 25010 (modelo de calidad); SDL3 *Gamepad API*; documentación de Qt 6.12 y FFmpeg.

## 2. Descripción general

### 2.1 Perspectiva del producto
Aplicación autónoma. Depende de FFmpeg (decodificación, transcodificación, corte), QtAVPlayer (integración FFmpeg↔Qt, vendida en `libs/`), SDL3 (mando) y SQLite (persistencia).

### 2.2 Vistas de la aplicación
| Vista | Estado de requisitos |
|---|---|
| **Reproductor** (vista principal; reproduce un video o recorre la lista de reproducción de un proyecto) | **[C]** definida en detalle (§3.1). |
| **Menú del reproductor (Start)** | **[C]** contiene *Exportar* y *Etiquetar*; resto **[P]**. |
| **Dashboard inicial** (lista de proyectos) | Vista **[C]**; contenido detallado **[P]** (§3.5, 02 §4.3). |
| **Importar / Convertir** (verificación de códec y conversión) | Vista **[C]**; contenido detallado **[P]**. |
| **Ajustes** (mandos, perfiles, idioma, preferencias) | Vista **[C]**; contenido detallado **[P]**. |
| **Ayuda** (controles y uso) | Vista **[C]**; contenido detallado **[P]**. |

> Las **cinco vistas** (Dashboard, Importar/Convertir, Reproductor, Ajustes, Ayuda) fueron confirmadas por el cliente el 2026-12-04. El contenido detallado de las cuatro distintas del Reproductor es una **propuesta mínima [P]** que se refina al inicio de la fase que la implementa.

### 2.3 Usuarios y entorno
Un usuario por equipo, con mando conectado (cable o receptor inalámbrico) y teclado físico. Windows 10/11 (MVP); Linux y macOS posteriores.

### 2.4 Restricciones
| ID | Restricción |
|---|---|
| RC-01 | Qt **6.12 LTS**, compilador **MinGW** (Windows). **[C]** |
| RC-02 | Interfaz en **QML**, estilo por defecto de Qt (sin sistema de diseño). **[C]** |
| RC-03 | Lectura de mando mediante **SDL3**. **[C]** |
| RC-04 | Persistencia en **SQLite** (+ archivos de perfil). **[C]** |
| RC-05 | Licencia **GPL v3** vigente. **[C]** |
| RC-06 | Códec de copia de análisis y de clips: **H.264**. **[C]** |
| RC-07 | MVP en Windows a mediados de abril de 2027, sin comprometer portabilidad. **[C]** |
| RC-08 | El mando es la entrada principal; teclado/ratón secundarios; **teclado físico para texto**. **[C]** |

### 2.5 Supuestos y dependencias
- **S-1** Un solo desarrollador a tiempo parcial; **no habrá más colaboradores** (confirmado).
- **S-2** FFmpeg puede ejecutar transcodificación H.264 por software en la máquina del usuario (§08 sobre compilación GPL/LGPL).
- **S-3** El Xbox 360 funciona en Windows con controlador del sistema (XInput/SDL).
- **S-4** Velocidad con gatillos: mínimo **4 cuadros/s absolutos**; máximo **2× nativo** (confirmado). Si un video tuviera menos de 4 cuadros/s nativos, el mínimo se limita a la velocidad nativa. **[C]**
- **S-5** Hardware mínimo soportado: ver §2.6 (confirmado).

### 2.6 Hardware mínimo soportado **[C]**
| Recurso | Mínimo |
|---|---|
| CPU | Intel Core i3 / AMD Ryzen 3 (x86-64); si se porta a ARM, **ARM de 64 bits**. |
| GPU | ≥ **2 GB de VRAM**. |
| RAM | **Windows: ≥ 12 GB** · Linux y macOS: ≥ 8 GB. |
Las metas de rendimiento (RNF-01…05) se verifican en este hardware mínimo.

## 3. Requisitos funcionales

Prioridad MoSCoW: **M** debe · **S** debería · **C** podría · **W** no por ahora. "Hito" = fase del plan (`09-gestion-proyecto.md`).

### 3.1 Reproductor

| ID | Requisito | Pri | Est. | Hito |
|---|---|---|---|---|
| RF-01 | El sistema debe reproducir videos locales con audio y video. **Garantizado:** contenedores **MP4, MOV y MKV** con **H.264 y HEVC**. Otros formatos: los que FFmpeg pueda leer (mejor esfuerzo, sin garantía). | M | C | F1 |
| RF-02 | **Verificación de códec:** la primera vez que se pide reproducir un video, el sistema debe analizarlo (códec, estructura de GOP, tipo de cuadro) y decidir si es *apto*. El resultado se guarda para no repetir el análisis. | M | C | F3 |
| RF-03 | Criterio de **apto**: códec decodificable y **GOP corto**: intervalo máximo entre cuadros clave ≤ **N cuadros** (por defecto **N = 12**, configurable 1–30). El retroceso de un video apto se resuelve con una **caché de cuadros decodificados** (RNF-20). | M | C/P | F3 |
| RF-04 | Si el video **no es apto**, el sistema debe ofrecer **convertirlo** a H.264 con **GOP corto** (cuadro clave cada N cuadros, sin cuadros B, sin cortes de escena que rompan el patrón) y guardarlo **en la misma carpeta con otro nombre** (`<nombre>_analisis.mp4`), **sin modificar el original**; mostrar progreso, permitir cancelar y reutilizar la copia si ya existe. El proyecto enlaza original ↔ copia. | M | C | F3 |
| RF-05 | **A**: alternar reproducir/pausar a velocidad nativa (1×). | M | C | F1 |
| RF-06 | **RT** (analógico): reproducción hacia adelante con velocidad proporcional a la presión. **Mínimo: 4 cuadros por segundo** (valor absoluto, presión leve) y **máximo: 2× la velocidad nativa del video** (presión total). La velocidad máxima depende, por tanto, de los cuadros por segundo del video. | M | C | F1 |
| RF-07 | **LT** (analógico): igual que RF-06 hacia atrás. | M | C | F1 |
| RF-08 | Al soltar un gatillo, el video **se pausa**. | M | C | F1 |
| RF-09 | Si **ambos gatillos** están presionados a la vez, **se bloquean las funciones de ambos** (sin efecto) hasta que se suelte alguno. | M | C | F1 |
| RF-10 | Al retroceder y llegar al **inicio**, la reproducción **se detiene**. Al avanzar y llegar al final, se detiene en el último cuadro. | M | C/P | F1 |
| RF-11 | **D-pad ←/→**: retroceder/avanzar un cuadro. | M | C | F1 |
| RF-12 | **D-pad ↑/↓**: subir/bajar volumen. | S | C | F1 |
| RF-13 | El **audio se silencia** cuando la velocidad ≠ 1×; a 1× normal se oye. | M | C | F1 |
| RF-14 | **Stick izquierdo**: desplazar (pan) la imagen ampliada. | M | C | F4 |
| RF-15 | **Stick derecho (vertical)**: acercar/alejar (zoom). | M | C | F4 |
| RF-16 | **R3**: restablecer zoom y pan. | S | C | F4 |
| RF-17 | **LB/RB**: elemento anterior/siguiente de la lista de reproducción del proyecto (video o clip). | M | C | F5 |
| RF-18 | **B**: atrás/cerrar panel. **Back**: pantalla completa/ajustes. | S | C | F6 |
| RF-19 | El cuadro mostrado debe corresponder exactamente al número de cuadro indicado (precisión de cuadro). | M | P | F1 |

### 3.2 Segmentos y bucle

| ID | Requisito | Pri | Est. | Hito |
|---|---|---|---|---|
| RF-20 | **X**: marcar **inicio (In)** en el cuadro actual. **Y**: marcar **fin (Out)**. Se crea/edita un segmento. | M | C | F4 |
| RF-21 | **L3**: activar/desactivar **bucle** del segmento activo: al llegar a Out regresa a In. | M | C | F4 |
| RF-22 | Un segmento guarda: video, cuadro/tiempo de inicio y fin, título, etiquetas, nota, bucle. | M | P | F4 |
| RF-23 | Los segmentos de un video deben listarse, seleccionarse, renombrarse y borrarse (con confirmación). | M | P | F5 |
| RF-24 | Validación: In < Out; si se invierten, se intercambian y se avisa. | S | P | F4 |

### 3.3 Menú Start: exportar y etiquetar

| ID | Requisito | Pri | Est. | Hito |
|---|---|---|---|---|
| RF-30 | **Start** abre un menú con, al menos: *Exportar clip*, *Etiquetar*. | M | C | F5 |
| RF-31 | **Exportar clip:** genera un archivo de video del segmento activo (H.264) en una carpeta elegida, con nombre editable; progreso y cancelación; el clip entra al proyecto. | M | C | F6 |
| RF-32 | El clip exportado debe tener cuadro exacto de inicio y fin (si In/Out no coinciden con cuadros clave se recodifica; si coinciden se puede copiar el flujo). | M | C/P | F6 |
| RF-33 | **Etiquetar:** el usuario escribe etiquetas de **texto libre** con teclado físico; si existen etiquetas previas, se sugieren en un **combo-box** (autocompletado). | M | C | F6 |
| RF-34 | Las etiquetas se guardan en SQLite y también en los **metadatos del archivo** del clip (campos que el contenedor admita). | M | C | F6 |
| RF-35 | Permitir etiquetas múltiples por segmento/clip y filtrar la lista por etiqueta. | S | P | F6 |

### 3.4 Entrada con mando

| ID | Requisito | Pri | Est. | Hito |
|---|---|---|---|---|
| RF-40 | Detectar y leer el mando **Xbox 360** (SDL3): botones, D-pad, sticks (con zona muerta), gatillos analógicos. | M | C | F2 |
| RF-41 | **Conexión/desconexión en caliente.** Al desconectarse: pausar, avisar y permitir continuar con teclado/ratón. | M | P | F2 |
| RF-42 | **Perfiles por tipo de mando:** el sistema identifica el tipo de mando y carga su perfil; en el MVP solo existe el de Xbox 360, pero el mecanismo debe soportar otros sin cambiar código. | M | C | F2 |
| RF-43 | Perfiles editables como archivos JSON (acciones ↔ controles). | S | P | F6 |
| RF-44 | Teclado y ratón deben poder ejecutar las mismas acciones (equivalencias por defecto). | S | C | F2 |
| RF-45 | Curva de gatillos, zona muerta y sensibilidad de sticks configurables. | S | P | F6 |

### 3.5 Proyectos, listas y persistencia

| ID | Requisito | Pri | Est. | Hito |
|---|---|---|---|---|
| RF-50 | Crear, abrir, renombrar y borrar **proyectos** (lista ordenada de videos y clips). | M | C/P | F5 |
| RF-51 | Reordenar, agregar y quitar elementos de la lista. | M | P | F5 |
| RF-52 | Persistir en **SQLite**: proyectos, listas, videos, clips, segmentos, etiquetas, archivos recientes y relación original↔copia. | M | C | F5 |
| RF-53 | Persistir preferencias de usuario (mandos, perfil activo, volumen, carpeta de exportación, ventana). | M | C | F5 |
| RF-54 | Detectar videos movidos/faltantes y permitir relocalizarlos (huella del archivo). | S | P | F5 |
| RF-55 | Migraciones de esquema de base de datos versionadas. | M | P | F5 |
| RF-56 | Exportar segmentos/etiquetas a CSV/JSON. | C | P | post |

### 3.6 Interfaz y ventana

| ID | Requisito | Pri | Est. | Hito |
|---|---|---|---|---|
| RF-60 | **Toda** la interfaz debe poder operarse con el mando (foco visible, A aceptar, B atrás, D-pad/stick izquierdo mover foco). | M | C | F2–F6 |
| RF-61 | La ventana **mantiene proporción 16:9 al redimensionarse, con o sin video**; el video se **reescala** con la ventana. | M | C | F1 |
| RF-62 | Tamaño mínimo de ventana (propuesto 960×540). | M | C/P | F1 |
| RF-63 | Modo **pantalla completa**; si el monitor no es 16:9 se aplica letterbox. | M | C | F6 |
| RF-64 | Barra de **ayuda de controles** que muestra los botones válidos de la vista actual. | S | P | F2 |
| RF-65 | Estilo visual por defecto de Qt Quick Controls. | M | C | todos |
| RF-66 | Idiomas: **español (es-MX) principal** e **inglés**; selección en Ajustes; textos externalizados para traducción. | M | C | F0/F6 |
| RF-67 | Entrada de texto con **teclado físico** (nombres, etiquetas, notas). | M | C | F6 |

## 4. Requisitos no funcionales (ISO/IEC 25010)

| ID | Atributo | Requisito medible | Pri |
|---|---|---|---|
| RNF-01 | Rendimiento — respuesta | Entrada del mando → cambio visible (foco, pausa, paso) ≤ **50 ms** p95 en hardware de referencia. | M |
| RNF-02 | Rendimiento — video | En el **hardware mínimo** (§2.6): 1080p a velocidad nativa sin cuadros perdidos; 4K H.264/HEVC con aceleración por hardware, **mejor esfuerzo** si la GPU no lo soporta. | M |
| RNF-03 | Rendimiento — velocidad | Reproducción hacia adelante **y atrás** sostenida en videos aptos desde la cadencia mínima hasta 2×, sin retrocesos erráticos. | M |
| RNF-04 | Exactitud | Paso de cuadro y marcas In/Out exactos al cuadro en videos aptos (error = 0 cuadros). | M |
| RNF-05 | Rendimiento — arranque | Aplicación lista para usar ≤ **3 s** (sin primera conversión). | S |
| RNF-06 | Capacidad | Proyectos de hasta 500 elementos y 10 000 segmentos sin degradación perceptible. | S |
| RNF-07 | Usabilidad | Un usuario nuevo completa el escenario "abrir proyecto → marcar segmento → bucle → exportar" solo con mando tras una introducción de ≤ 5 min. | M |
| RNF-08 | Accesibilidad | Foco siempre visible, texto ≥ 16 pt en vistas de mando, no depender solo del color, contraste WCAG AA. | S |
| RNF-09 | Fiabilidad | Cierre inesperado no corrompe la base de datos (transacciones, WAL); el original jamás se modifica; escrituras de archivos con nombre temporal + renombrado atómico. | M |
| RNF-10 | Fiabilidad — mando | La pérdida del mando nunca deja el video reproduciéndose sin control. | M |
| RNF-11 | Portabilidad | Código de dominio sin llamadas exclusivas de Windows; accesos a SO tras interfaces (`IWindowAspectLock`, rutas, etc.). Compila en Linux y macOS en cuanto se disponga de CI. | M |
| RNF-12 | Portabilidad — hardware | Usa aceleración de video por hardware si existe; **siempre** hay respaldo por software. | M |
| RNF-13 | Mantenibilidad | Cobertura de pruebas unitarias ≥ 70 % en `core/`; módulos con una responsabilidad; documentación de decisiones (ADR). | S |
| RNF-14 | Seguridad | No ejecutar comandos construidos con entradas sin sanear; argumentos de procesos externos como lista (no shell); no enviar datos del usuario por red. | M |
| RNF-15 | Privacidad | Sin telemetría ni conexiones de red por defecto. Se elimina la descarga de video de ejemplo. | M |
| RNF-16 | Licenciamiento | Cumplir GPL v3 y licencias de dependencias; incluir avisos y fuentes (ver 08). | M |
| RNF-17 | Instalabilidad | Instalador de Windows con dependencias empaquetadas (Qt, FFmpeg, SDL). | M |
| RNF-18 | Internacionalización | Cadenas traducibles (`qsTr`) en es-MX y en; formatos de fecha/hora locales. | M |
| RNF-19 | Observabilidad | Registro local rotativo con nivel configurable; pantalla/ruta de diagnóstico de mando. | S |
| RNF-20 | Memoria | Caché de cuadros de retroceso con **presupuesto configurable** (por defecto ≤ 256 MB; ≥ 2 GOP); uso total de la app ≤ 1.5 GB en 1080p. | M |
| RNF-21 | Plataformas ARM | Si se porta a ARM, solo **ARM de 64 bits**; no se soportan CPU de 32 bits. | W |

## 5. Interfaces externas

| Interfaz | Detalle |
|---|---|
| **Mando** | SDL3 Gamepad API; eventos lógicos independientes del fabricante. |
| **Archivos de video** | Entrada: lo que FFmpeg lea. Salida: MP4 (H.264 + AAC o copia de audio). |
| **FFmpeg** | Sonda (libavformat, ya enlazada vía QtAVPlayer) y proceso empaquetado para transcodificar/cortar (ADR-005). |
| **SQLite** | Archivo local en `QStandardPaths::AppDataLocation`. |
| **Perfiles de mando** | JSON versionado (ver 04-diseno §7). |
| **Sistema de archivos** | Rutas absolutas y relativas; nombres con espacios y caracteres Unicode. |

## 6. Criterios de aceptación del MVP

1. Un usuario con mando Xbox 360 completa el flujo del **CU-01 a CU-09** (y la navegación de las cinco vistas) sin tocar teclado ni ratón (salvo escribir texto).
2. Las pruebas de aceptación **AT-01…AT-17** (`06-pruebas.md`) pasan en Windows 10 y 11.
3. Los requisitos **M** de §3 y §4 están implementados y verificados.
4. Existe instalador y documentación de usuario breve.

## 7. Matriz de trazabilidad (resumen)

La matriz completa RF ↔ CU ↔ módulo ↔ prueba vive en `06-pruebas.md §8`.
