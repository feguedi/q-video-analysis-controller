# 02 · Casos de uso y mapa de controles

> **SWEBOK v4 — KA Software Requirements (modelos de requisitos).** Versión 0.2 · 2026-12-04.
> **[C]** confirmado · **[P]** propuesto.

## 1. Actores

| Actor | Descripción |
|---|---|
| **Analista** | Usuario principal; opera con el mando. |
| **Mando** | Dispositivo de entrada primario (Xbox 360 en el MVP). |
| **Teclado/ratón** | Entrada secundaria; teclado obligatorio para texto. |
| **Sistema de archivos** | Fuente/destino de videos, copias de análisis y clips. |
| **FFmpeg** | Herramienta externa para análisis, conversión y corte. |

## 2. Catálogo de casos de uso

| ID | Caso de uso | Vista | Estado | RF principales |
|---|---|---|---|---|
| CU-01 | Abrir un proyecto y su lista de reproducción | Dashboard | [P] | RF-50, 51, 52 |
| CU-02 | Verificar el video y convertirlo si no es apto | Reproductor / Convertir | [C] | RF-02, 03, 04 |
| CU-03 | Controlar velocidad con los gatillos | Reproductor | [C] | RF-06…10, 13 |
| CU-04 | Reproducir/pausar y avanzar cuadro a cuadro | Reproductor | [C] | RF-05, 11 |
| CU-05 | Acercar y desplazar la imagen | Reproductor | [C] | RF-14, 15, 16 |
| CU-06 | Marcar un segmento y reproducirlo en bucle | Reproductor | [C] | RF-20…24 |
| CU-07 | Cambiar de video/clip en la lista | Reproductor | [C] | RF-17 |
| CU-08 | Exportar un segmento como clip | Menú Start | [C] | RF-30…32 |
| CU-09 | Etiquetar un segmento o clip | Menú Start | [C] | RF-33…35 |
| CU-10 | Gestionar proyectos y lista (crear, agregar, reordenar, quitar) | Dashboard | [P] | RF-50…55 |
| CU-11 | Manejar desconexión/reconexión del mando | Global | [P] | RF-41 |
| CU-12 | Cambiar tamaño de ventana / pantalla completa | Global | [C] | RF-61…63 |
| CU-13 | Ajustar mando y preferencias | Ajustes | [P] | RF-42, 45, 53 |
| CU-14 | Localizar videos faltantes | Dashboard | [P] | RF-54 |

```mermaid
flowchart LR
    P[Dashboard] -- A sobre elemento --> R[Reproductor]
    R -- Start --> M[Menú: Exportar · Etiquetar · ...]
    M -- B --> R
    R -- Back --> F[Pantalla completa / Ajustes]
    R -- B mantenido --> P
    P -- ajustes --> S[Ajustes]
    R -. video no apto .-> C[Convertir] -. listo .-> R
```

## 3. Especificaciones de los casos de uso principales

### CU-02 Verificar el video y convertirlo si no es apto **[C]**
- **Actor:** Analista (disparador), sistema, FFmpeg.
- **Precondición:** hay un elemento seleccionado y el usuario pide reproducirlo por primera vez (o su análisis no está en caché).
- **Flujo principal:**
  1. El sistema calcula la huella del archivo y consulta si ya fue analizado.
  2. Si no, lo **analiza** (códec, resolución, fps, tipo de cuadros, intervalo de cuadros clave) sin decodificarlo por completo.
  3. Si es **apto**, lo marca y comienza la reproducción.
  4. Si **no es apto**, muestra un diálogo: «Este video necesita convertirse para poder retroceder y avanzar cuadro a cuadro. Se creará `<nombre>_analisis.mp4` junto al original.» (A = convertir, B = cancelar).
  5. Con A, convierte mostrando progreso y tiempo estimado; permite cancelar con B.
  6. Al terminar, el proyecto enlaza original↔copia y reproduce la copia.
- **Flujos alternativos:**
  - 3a. La copia ya existe y es válida → se reutiliza sin reconvertir.
  - 5a. Cancelación → se borra el archivo temporal y se regresa a la vista anterior.
  - 5b. Falla (disco lleno, códec no soportado) → mensaje claro y opción de reproducir el original en **modo limitado** (sin retroceso fluido).
  - 4a. Carpeta de solo lectura → proponer otra ubicación.
- **Postcondiciones:** original intacto; copia con nombre distinto; resultado del análisis guardado.

### CU-03 Controlar velocidad con los gatillos **[C]**
- **Precondición:** video apto cargado en el Reproductor.
- **Flujo principal:**
  1. El usuario presiona **RT** apenas: el video avanza a cámara lenta (mínimo: 4 cuadros/s).
  2. Aumenta la presión: la velocidad crece de forma continua.
  3. Presión total: **2× la velocidad nativa** del video (p. ej. 60 cuadros/s efectivos en un video de 30 fps).
  4. Suelta: el video **se pausa** al instante.
  5. **LT** hace lo mismo hacia atrás.
- **Reglas:**
  - Velocidad ≠ 1× ⇒ **audio silenciado**.
  - **Ambos gatillos** presionados ⇒ funciones **bloqueadas** (sin efecto) hasta soltar alguno.
  - Al **retroceder hasta el inicio** el video se detiene (aunque el gatillo siga presionado; requiere soltar y volver a presionar). Igual al llegar al final.
  - Si el video estaba reproduciéndose a 1× con **A** y se usa un gatillo, el gatillo toma el control; al soltarlo se pausa.
- **Criterios de aceptación:** ver AT-03 a AT-06.

### CU-06 Marcar un segmento y reproducirlo en bucle **[C]**
- **Flujo:** el usuario ubica el cuadro (gatillos/D-pad) → **X** marca In → ubica otro cuadro → **Y** marca Out → aparece el segmento en la barra de tiempo → **L3** activa el bucle → el video repite In–Out hasta que se desactive el bucle o se cambie de elemento.
- **Alternativos:** Out antes que In → se intercambian y se avisa; solo In marcado → bucle desactivado hasta definir Out; volver a pulsar X redefine In.
- **Reglas:** al activar el bucle, se posiciona en In y reproduce a 1× (o a la velocidad que fije el usuario con gatillos).

### CU-08 Exportar un segmento como clip **[C]**
1. Con un segmento activo, **Start → Exportar clip**.
2. Diálogo: nombre (teclado físico; sugerido `<video>_<título>`), carpeta (por defecto la del video o la configurada).
3. El sistema genera el clip en H.264 **exacto al cuadro**: si In y Out caen en cuadros clave puede copiar el flujo; si no, recodifica (con GOP corto).
4. Muestra progreso; al terminar, el clip se añade al proyecto y se ofrece **etiquetarlo**.
- **Alternativos:** archivo existente → pedir confirmar sobrescribir (A/B) o renombrar; cancelar elimina el temporal.

### CU-09 Etiquetar un segmento o clip **[C]**
1. **Start → Etiquetar.**
2. Aparece un campo de texto con **combo-box de sugerencias** (etiquetas existentes, filtradas mientras se escribe).
3. **Enter** (o A sobre la sugerencia) agrega la etiqueta; se pueden agregar varias; B termina.
4. Se guardan en SQLite y, en clips exportados, también en los metadatos del archivo.

### Otros casos **[P]** (resumen)
- **CU-01/10 Proyectos:** lista de proyectos recientes; abrir con A; "Nuevo proyecto" pide nombre (teclado); agregar videos/clips con selector de archivos del SO (o carpeta); reordenar con X + D-pad; quitar con Y (confirmación).
- **CU-11 Desconexión:** al perder el mando → pausa, aviso "Mando desconectado. Conecta un mando o usa el teclado." y se retoma cuando vuelva.
- **CU-12 Ventana:** al arrastrar el borde, la ventana conserva 16:9; el video se reescala; Back/F11 alterna pantalla completa.
- **CU-13 Ajustes:** mando detectado y perfil activo, sensibilidad/zona muerta, curva de gatillos, carpeta de exportación, volumen, idioma.

## 4. Mapa de controles

Xbox 360 (nombres lógicos; en PlayStation A=✕, B=○, X=□, Y=△, LB/RB=L1/R1, LT/RT=L2/R2).

### 4.1 Reproductor **[C]** (validado por el cliente)

| Control | Acción |
|---|---|
| **RT** (analógico) | Avance: cámara lenta → 2× según presión; soltar = pausa |
| **LT** (analógico) | Retroceso: igual que RT hacia atrás |
| **LT + RT** | Ambos bloqueados |
| **Stick izquierdo** | Pan |
| **Stick derecho ↕** | Zoom (arriba = acercar) |
| **R3** | Restablecer zoom/pan |
| **LB / RB** | Elemento anterior / siguiente de la lista |
| **A** | Reproducir / pausar (1×) |
| **D-pad ←/→** | Cuadro −1 / +1 |
| **D-pad ↑/↓** | Volumen +/− |
| **X** | Marcar inicio (In) |
| **Y** | Marcar fin (Out) |
| **L3** | Bucle del segmento (on/off) |
| **B** | Atrás / cerrar panel |
| **Start** | Menú (Exportar, Etiquetar, …) |
| **Back** | Pantalla completa / ajustes |

### 4.2 Menú Start y diálogos **[P]**
Estándar Xbox: D-pad/stick izquierdo mover foco · **A** aceptar · **B** cancelar/atrás · **X/Y** acción secundaria contextual · **LB/RB** cambiar pestaña · **Start** cerrar menú.

### 4.3 Dashboard y lista del proyecto **[P]**
D-pad ↑/↓ elegir elemento · **A** abrir · **X** reordenar · **Y** quitar (confirma) · **LB/RB** cambiar pestaña (Proyectos/Videos/Clips) · **Start** menú.

### 4.4 Equivalencias teclado/ratón **[P]**
| Acción | Tecla |
|---|---|
| Reproducir/pausar | Espacio |
| Cuadro −1/+1 | ← / → |
| Velocidad (gatillos) | `J` (atrás) · `L` (adelante); `Shift` = 2× |
| In / Out | `I` / `O` |
| Bucle | `B` |
| Zoom / pan | Rueda / arrastrar con botón central |
| Elemento anterior / siguiente | `PgUp` / `PgDn` |
| Menú | `Esc` o clic derecho |
| Pantalla completa | `F11` |

### 4.5 Importar/Convertir, Ajustes y Ayuda **[P]**
| Vista | Contenido mínimo propuesto | Controles |
|---|---|---|
| **Importar / Convertir** | Selector de archivos/carpeta, tabla con estado por video (analizando, apto, requiere conversión, convirtiendo, listo, error), progreso y tiempo estimado, tamaño estimado de la copia. | D-pad mover · **A** convertir/aceptar · **B** cancelar · **X** agregar al proyecto · **Y** quitar |
| **Ajustes** | Idioma (es-MX / English), mando detectado y perfil, zona muerta y sensibilidad, GOP objetivo (N), presupuesto de caché, carpeta de exportación, volumen, información del sistema. | D-pad/stick mover · **A** editar · **B** guardar y volver · **LB/RB** cambiar sección |
| **Ayuda** | Mapa de controles por vista (con iconos), pasos de uso, atajos de teclado, acerca de/licencias. | **LB/RB** cambiar tema · **B** volver |

## 5. Escenario de extremo a extremo
1. Abre la app: aparece el **Dashboard** (proyectos) con el último proyecto enfocado.
2. **A** abre el proyecto; **A** sobre el primer video.
3. El video no es apto → diálogo; **A** convierte; barra de progreso; termina y se abre en pausa en el cuadro 0.
4. **RT** leve avanza lento hasta la jugada; **D-pad →** afina; **X** marca In.
5. **RT** más fuerte avanza hasta el final de la jugada; **Y** marca Out.
6. **L3** repite en bucle; **RT/LT** lentos y **stick derecho** acercan el detalle; **stick izquierdo** encuadra.
7. **Start → Etiquetar:** escribe "salida" (sugerida porque ya existe); **Start → Exportar**: guarda `partido1_salida.mp4`.
8. **RB** pasa al siguiente video del proyecto.
