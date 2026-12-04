# 07 · Calidad, seguridad, operaciones y mantenimiento

> **SWEBOK v4 — KA Software Quality, Software Security, Software Engineering Operations, Software Maintenance.** Versión 0.2 · 2026-12-04.

## 1. Calidad (ISO/IEC 25010)

| Característica | Objetivo del producto | Cómo se asegura |
|---|---|---|
| Adecuación funcional | RF-M completos y correctos | Trazabilidad (06 §8), AT-xx |
| Eficiencia | RNF-01…06 | Métricas por hito, perfiles de rendimiento |
| Compatibilidad | Mandos y videos variados | Perfiles, SDL, matriz de fixtures |
| Usabilidad | RNF-07, 08 | Pruebas con usuarios, ayuda de botones, foco visible |
| Fiabilidad | RNF-09, 10 | Transacciones, archivos temporales, invariantes de estado |
| Seguridad | RNF-14, 15 | §2 |
| Mantenibilidad | RNF-13 | Puertos/adaptadores, ADR, pruebas, estándares |
| Portabilidad | RNF-11, 12 | Abstracciones de plataforma, CI Linux |

**Aseguramiento de la calidad:** revisión de código con lista (05 §9), análisis estático, cobertura (gcov/lcov), definición de "hecho" (DoD): código + pruebas + documentación + CI verde + requisito trazado.

**Métricas:** cobertura en `core/`, defectos abiertos por severidad, tiempo de ciclo por hito, latencia p95, tasa de aptitud de videos de prueba.

## 2. Seguridad

| Amenaza | Medida |
|---|---|
| Inyección en comandos de FFmpeg por nombres de archivo/etiquetas | `QProcess` con lista de argumentos; sin shell; etiquetas escapadas por `-metadata key=value` como un solo argumento. |
| Archivos multimedia maliciosos (vulnerabilidades de decodificadores) | Mantener FFmpeg actualizado; conversión en **proceso separado**; no ejecutar contenido del archivo. |
| Pérdida/corrupción de datos | Originales nunca se modifican; temporales + renombrado atómico; BD con WAL; copia antes de migrar. |
| Sobrescritura accidental | Confirmación explícita (A/B) y nombres únicos por defecto. |
| Rutas | Normalizar y validar; no seguir enlaces fuera de lo elegido por el usuario. |
| Privacidad | Sin telemetría ni red; registros locales sin contenido del video. |
| Cadena de suministro | Dependencias con versión y *checksum*; descarga solo de fuentes oficiales; avisos de licencia. |
| Actualización de dependencias | Revisión mensual de avisos de seguridad de FFmpeg/Qt/SDL. |

## 3. Operaciones (despliegue y soporte)

- **Distribución:** instalador por plataforma, artefactos y *checksums* adjuntos al release en GitHub.
- **Configuración de usuario:** `AppData` (BD, perfiles, registros). Desinstalar no borra datos del usuario sin preguntar.
- **Diagnóstico:** vista de diagnóstico del mando (valores crudos de ejes/botones), "copiar información del sistema" (versiones de Qt/FFmpeg/SDL, GPU, decodificación por hardware) y exportar registro.
- **Actualizaciones:** manuales en el MVP (aviso opcional **sin red** por defecto); evaluar actualizador en post-MVP.
- **Respaldo:** exportar/importar proyecto (SQLite → JSON) post-MVP.
- **Soporte:** plantilla de *issue* que solicita la información de diagnóstico.

## 4. Mantenimiento

| Tipo | Ejemplos | Política |
|---|---|---|
| **Correctivo** | Fallos de retroceso, errores de BD | Severidad ⇒ prioridad; parche `0.x.y`/`1.x.y` con prueba de regresión. |
| **Adaptativo** | Nuevo Qt 6.x LTS, nuevo FFmpeg, nuevo SO, Linux/macOS, nuevos mandos | Puertos y perfiles aíslan el cambio; pruebas de compatibilidad por plataforma. |
| **Perfectivo** | Nuevas funciones (dibujo, 2 videos, exportar CSV) | Backlog priorizado; ADR si cambia la arquitectura. |
| **Preventivo** | Deuda técnica, actualización de dependencias | 10–15 % de cada iteración. |

**Evolución prevista:** mandos PlayStation/Switch (perfiles), Linux y macOS, comparación lado a lado, anotaciones, forma de onda, exportación de reportes.
**Documentación viva:** estos documentos se versionan en `docs/`; cada ADR se agrega/actualiza en `03-arquitectura.md §7`.
**Deuda técnica conocida (inicial):** CMake de `VideoPlayer` roto, ausencia de LICENSE de QtAVPlayer, `stepBackward()` por validar, dependencia de API privada `MultimediaQuickPrivate`.
