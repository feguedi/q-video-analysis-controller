# Casos de uso y mapa de controles

> ⚠️ **Parcialmente desactualizado.** Tras las respuestas del usuario, el **mapa de controles vigente** es el §9 de [`decisiones.md`](decisiones.md#9-mapa-de-controles-v2-xbox-360) y el modelo de "marcador" pasó a **segmento con In/Out** (§4 de ese documento). Donde este archivo contradiga a `decisiones.md`, manda `decisiones.md`. Casos nuevos a incorporar: CU-40 control analógico de velocidad con gatillos (LT/RT), CU-41 lista de reproducción (LB/RB), CU-42 bucle de segmento, CU-43 exportar clip a archivo con metadatos, CU-44 importar con transcodificación a copia "apta", CU-45 audio silenciado ≠ 1×.
> Propuesta inicial, sujeta a las respuestas de las preguntas abiertas de [`plan-desarrollo.md`](plan-desarrollo.md#preguntas-abiertas).
> Convención: botones con nombres lógicos tipo Xbox (en PlayStation: A=✕, B=○, X=□, Y=△, LB/RB=L1/R1, LT/RT=L2/R2, Back=Share, Start=Options).

## 1. Actores

| Actor | Descripción |
|---|---|
| **Analista** | Persona que revisa videos con el mando. Usuario principal. |
| **Mando** | Dispositivo de entrada primario. |
| **Teclado/Ratón** | Entrada secundaria (respaldo y tareas como escribir texto). |

## 2. Casos de uso

Prioridad: **P0** = MVP, **P1** = siguiente, **P2** = deseable.

### Reproducción
| ID | Caso | Prio | Resumen |
|---|---|---|---|
| CU-01 | Abrir un video | P0 | Desde la **Biblioteca** (lista de archivos de una carpeta configurada) navegar con D-pad y abrir con A. |
| CU-02 | Reproducir / pausar | P0 | A alterna. |
| CU-03 | Avanzar/retroceder cuadro a cuadro | P0 | D-pad ←/→ un cuadro; mantener = repetición acelerada. |
| CU-04 | Salto relativo | P0 | LB/RB saltan −/+ N segundos (configurable: 1, 5, 10 s). |
| CU-05 | Scrubbing analógico (shuttle) | P0 | Stick izquierdo horizontal: velocidad proporcional a la inclinación, hacia atrás o adelante; soltar = pausa. |
| CU-06 | Cambiar velocidad | P1 | LT/RT reducen/aumentan la velocidad por pasos (0.1×–4×). Clic de L3 = volver a 1×. |
| CU-07 | Reproducir en bucle un segmento | P1 | Entre dos marcadores. |

### Marcadores (keyframes del usuario)
| ID | Caso | Prio | Resumen |
|---|---|---|---|
| CU-10 | Crear marcador | P0 | X en el cuadro actual (guarda tiempo + número de cuadro). |
| CU-11 | Ir al marcador anterior/siguiente | P0 | Y+LB / Y+RB (o D-pad ↑/↓ en la lista). |
| CU-12 | Ver lista de marcadores | P0 | Start abre panel lateral; navegar con D-pad, A salta, X edita, Y borra (con confirmación). |
| CU-13 | Etiquetar/anotar un marcador | P1 | Selector de etiquetas predefinidas + nota corta (teclado en pantalla o físico). |
| CU-14 | Color/categoría de marcador | P2 | Para clasificar eventos. |
| CU-15 | Guardar y restaurar sesión | P0 | Marcadores y vista persisten por video (JSON). |
| CU-16 | Exportar marcadores | P1 | CSV/JSON (tiempo, cuadro, etiqueta, nota). |
| CU-17 | Exportar captura del cuadro | P2 | PNG del cuadro actual (con o sin zoom). |

### Zoom y navegación en el cuadro
| ID | Caso | Prio | Resumen |
|---|---|---|---|
| CU-20 | Zoom in / out | P0 | Gatillos (RT = acercar, LT = alejar), analógicos: más presión = más rápido. |
| CU-21 | Desplazar (pan) | P0 | Stick derecho mueve la imagen cuando hay zoom > 1×. |
| CU-22 | Restablecer vista | P0 | Clic de R3: ajustar a ventana; doble clic: 100 % (1:1). |
| CU-23 | Zoom a un punto | P1 | El zoom se centra en la posición actual del "puntero" (centro de pantalla o cursor virtual). |
| CU-24 | Guardar vista en un marcador | P2 | El marcador recuerda zoom y encuadre para reproducirlos al saltar. |

### Sistema
| ID | Caso | Prio | Resumen |
|---|---|---|---|
| CU-30 | Navegar toda la UI con mando | P0 | D-pad/stick mueven el foco; A acepta; B vuelve. |
| CU-31 | Ayuda contextual de botones | P0 | Barra inferior con los botones válidos en el modo actual; muestra iconos Xbox o PlayStation según el mando. |
| CU-32 | Conexión / desconexión del mando | P0 | Detectar hot-plug; pausar y avisar si se desconecta; permitir continuar con teclado/ratón. |
| CU-33 | Ajustes | P1 | Zona muerta, sensibilidad, saltos, carpeta de videos, tamaño de interfaz. |
| CU-34 | Remapear botones | P2 | Perfil editable. |
| CU-35 | Vibración como retroalimentación | P2 | Pulso corto al crear marcador o al llegar al inicio/fin. |
| CU-36 | Salir de la aplicación | P0 | Menú → Salir (confirmación con A/B). |

## 3. Flujo principal (ejemplo)

```mermaid
flowchart LR
    L[Biblioteca] -- A sobre video --> V[Analizador]
    V -- Start --> M[Lista de marcadores]
    M -- B --> V
    V -- Back/Menú --> S[Ajustes]
    S -- B --> V
    V -- B mantenido --> L
```

**Escenario típico (CU-01→CU-10→CU-20):**
1. El analista abre la app con el mando; la Biblioteca muestra los videos y el foco está en el primero.
2. Elige un video con D-pad y pulsa **A**. Empieza en pausa en el cuadro 0.
3. Con el **stick izquierdo** busca rápidamente el evento; con **D-pad ←/→** afina cuadro a cuadro.
4. Pulsa **X** → marcador creado (vibración corta y toast "Marcador 3").
5. Mantiene **RT** para acercar al detalle; el **stick derecho** encuadra.
6. **R3** restablece la vista; **Y+RB** salta al siguiente marcador.

## 4. Mapa de controles propuesto

Modelo con **modos (contextos)**: el mismo botón cambia de función según el modo, y se usan **modificadores** (mantener un botón) para ampliar el número de acciones sin perder ergonomía.

### Modo Analizador (principal)

| Control | Acción |
|---|---|
| **A** | Reproducir / pausar |
| **B** (pulsar) | Detener/volver al inicio del clip · **B** (mantener) → Biblioteca |
| **X** | Crear marcador |
| **Y** (mantener) + LB/RB | Marcador anterior / siguiente |
| **D-pad ←/→** | Cuadro −1 / +1 (mantener: repetición acelerada) |
| **D-pad ↑/↓** | Velocidad +/− un paso |
| **LB / RB** | Saltar −/+ N segundos |
| **Stick izquierdo (horizontal)** | Shuttle/scrubbing analógico |
| **LT / RT** | Zoom out / zoom in (analógico) |
| **Stick derecho** | Pan (con zoom > 1×) |
| **L3** | Velocidad 1× |
| **R3** | Ajustar vista (clic) / 100 % (doble clic) |
| **Start** | Abrir lista de marcadores |
| **Back/Share** | Menú / ajustes |

### Modo Menú / Lista / Biblioteca (navegación UI)

| Control | Acción |
|---|---|
| D-pad / stick izq. | Mover foco |
| **A** | Aceptar / abrir |
| **B** | Atrás / cerrar |
| **X** | Acción secundaria (editar) |
| **Y** | Acción destructiva (borrar, con confirmación) |
| **LB / RB** | Cambiar pestaña / página |

### Principios del mapa
- **A = aceptar/principal, B = atrás**: coherente con Xbox. En PlayStation se respeta la **posición física** (✕ en la posición de A) y se rotulan los iconos de PlayStation.
- Acciones frecuentes en botones directos; acciones raras tras modificador o menú.
- Nunca una acción destructiva sin confirmación (B cancela).
- Todo es remapeable en el futuro (CU-34); el mapa vive en un archivo de perfil, no en el código.

## 5. Requisitos no funcionales relevantes

| Requisito | Meta inicial |
|---|---|
| Latencia mando → reacción visible | < 50 ms (idealmente 1 cuadro) |
| Cuadro a cuadro exacto | El número de cuadro mostrado coincide con el cuadro decodificado |
| Fluidez | 60 fps de UI; reproducción 1080p sin caídas, 4K con aceleración por hardware |
| Accesibilidad | Foco visible, texto grande, no depender solo de color |
| Plataforma | Windows 10/11 primero (confirmar en P2) |
| Idioma | es-MX por defecto |
