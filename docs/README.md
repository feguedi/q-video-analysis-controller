# Documentación — q-video-analysis-controller

Documentación organizada según las áreas de conocimiento de **SWEBOK v4**. Versión 0.2 · 2026-12-04 · borrador para validación.

## Índice

| Documento | Área SWEBOK | Contenido |
|---|---|---|
| [01-requisitos.md](01-requisitos.md) | Software Requirements | SRS: alcance, restricciones, requisitos funcionales (RF) y no funcionales (RNF), criterios de aceptación. |
| [02-casos-de-uso.md](02-casos-de-uso.md) | Software Requirements | Casos de uso, flujos, mapa de controles Xbox 360, equivalencias teclado/ratón. |
| [03-arquitectura.md](03-arquitectura.md) | Software Architecture | Vistas, hilos, plataformas, escenarios de calidad, **registro de decisiones (ADR)**. |
| [04-diseno.md](04-diseno.md) | Software Design | Clases, máquinas de estado, algoritmos (gatillos, retroceso, aptitud, conversión), modelo SQLite, UI, perfil de mando. |
| [05-construccion-y-configuracion.md](05-construccion-y-configuracion.md) | Software Construction · Configuration Mgmt | Herramientas, estándares, ramas, versionado, CI, empaquetado. |
| [06-pruebas.md](06-pruebas.md) | Software Testing | Estrategia, casos de aceptación AT-01…17, métricas, **trazabilidad**. |
| [07-calidad-seguridad-mantenimiento.md](07-calidad-seguridad-mantenimiento.md) | Quality · Security · Operations · Maintenance | Calidad ISO 25010, amenazas, soporte, evolución. |
| [08-licencias-practica-profesional.md](08-licencias-practica-profesional.md) | Professional Practice · Economics | Licencias, **FFmpeg GPL vs LGPL**, obligaciones, ética. |
| [09-gestion-proyecto.md](09-gestion-proyecto.md) | Engineering Management · Process · Economics | Proceso, calendario hasta abril 2027, estimación, riesgos. |
| [historico/](historico/) | — | Borradores previos (análisis inicial del código y primeras respuestas). Superados por los documentos numerados. |

Otras áreas de SWEBOK (modelos y métodos, fundamentos de computación/matemáticas/ingeniería) se cubren de forma transversal: modelos UML/Mermaid en 02–04, fundamentos en las decisiones de diseño.

## Resumen del producto
Reproductor de escritorio (Qt 6.12, QML, C++17) para **análisis manual de video con mando Xbox 360**: velocidad analógica con gatillos (cámara lenta ↔ 2×, adelante/atrás), cuadro a cuadro, zoom/pan con sticks, **segmentos In/Out en bucle**, **proyectos/listas**, **exportar clips H.264 con etiquetas**, y verificación/conversión automática de videos no aptos. MVP en Windows a mediados de abril de 2027; Linux y macOS como evolución.

## Estado actual del código (resumen)
- `libs/QtAVPlayer/`: librería de terceros (FFmpeg↔Qt) con seek, paso de cuadro, velocidad, filtros.
- `VideoPlayer/`: ejemplo de QtAVPlayer; reproduce, sin lógica de producto; **su CMake no incluye las fuentes de QtAVPlayer** (probable fallo de enlace).
- `ui/`: plantilla "Hello World" de Qt Creator.
- Raíz: `.pro` vacío, sin CMake raíz; licencia GPL v3.
- Detalle y hallazgos: [historico/arquitectura.md](historico/arquitectura.md#a-estado-actual-lo-que-existe-hoy).

## Decisiones vigentes del cliente (resumen)
Qt 6.12.1 LTS (según el cliente) + MinGW · QML · SDL3 · SQLite · H.264 · GPL v3 · MVP Windows (abril 2027) con portabilidad · segmentos In/Out · proyecto = lista de videos + clips · ventana 16:9 (mín. 960×540) · teclado físico para texto · gatillos: mín. **4 cuadros/s**, máx. **2× nativo**; ambos presionados ⇒ bloqueo; al retroceder al inicio ⇒ detener · retroceso por **GOP corto (12) + caché** · instalador **QtIFW** · idiomas **es-MX + en** · cinco vistas: Dashboard, Importar/Convertir, Reproductor, Ajustes, Ayuda.

## Respuestas del cliente (2026-12-04) incorporadas
| # | Tema | Resultado |
|---|---|---|
| — | Qt | Instalado **6.12.1** (LTS según el cliente). |
| 1 | Vistas | Dashboard (proyectos), Importar/Convertir, Reproductor (video o lista/proyecto), Ajustes, Ayuda. |
| 2 | Velocidad | Mínimo **4 cuadros/s** absolutos; máximo **2× nativo** (depende de los fps del video). |
| 3 | Retroceso | **GOP corto con caché** (no all-intra). |
| 4 | Hardware mínimo | i3/Ryzen 3 (ARM solo 64 bits); GPU ≥ 2 GB VRAM; RAM ≥ 12 GB Windows / ≥ 8 GB Linux y macOS. |
| 5 | Ventana | Mínimo 960×540. |
| 6 | Formatos | MP4/MOV/MKV con H.264/HEVC garantizados; otros según FFmpeg. |
| 7 | Nombre | El nombre de trabajo y el sufijo `_analisis` se conservan. |
| 8 | Instalador | Qt Installer Framework. |
| 9 | Idiomas | es-MX (principal) e inglés. |
| 10 | Colaboradores | Ninguno. |

## Pendientes menores (no bloquean el inicio)
1. Confirmar con mediciones en F1/F3 el **valor por defecto de N (GOP) = 12** y el presupuesto de caché (256 MB).
2. Confirmar en la política de soporte de Qt que **6.12** es LTS (se tomó la afirmación del cliente).
3. Detallar el contenido de las vistas Dashboard, Importar/Convertir, Ajustes y Ayuda al comenzar la fase que las implementa (hoy son propuesta **[P]**).
4. Verificar la compatibilidad de **QtAVPlayer** con Qt 6.12 y obtener su licencia (F0).

## Historial de cambios
- **0.2 (2026-12-04):** Qt 6.12.1; cinco vistas; velocidad mínima absoluta 4 cuadros/s; GOP corto + caché (reemplaza all-intra); hardware mínimo; QtIFW; es/en; sin colaboradores; AT-16/17; riesgos R13/R14.
- **0.1 (2026-12-04):** primera versión SWEBOK.
