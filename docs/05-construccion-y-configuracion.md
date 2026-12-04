# 05 · Construcción y gestión de la configuración

> **SWEBOK v4 — KA Software Construction + KA Software Configuration Management.** Versión 0.2 · 2026-12-04.

## 1. Entorno y cadena de herramientas

| Elemento | Decisión |
|---|---|
| Lenguaje | C++17 (QML/JS para vistas). |
| Framework | **Qt 6.12 LTS** (módulos: Core, Gui, Qml, Quick, QuickControls2, Multimedia, MultimediaQuickPrivate, Sql, LinguistTools). |
| Versión instalada | **Qt 6.12.1** (LTS según el cliente). Verificar en F0 la versión de MinGW que trae y la compatibilidad con QtAVPlayer y `MultimediaQuickPrivate`. |
| Compilador | **MinGW** de Qt (Windows); GCC/Clang en Linux; AppleClang en macOS. |
| Sistema de build | **CMake ≥ 3.21** + Ninja; un `CMakeLists.txt` raíz (se retira el `.pro` vacío). |
| IDE | Qt Creator (o VS Code + CMake Tools). |
| Dependencias nativas | FFmpeg (`libav*` + `ffmpeg` ejecutable), SDL3, SQLite (incluido en Qt SQL). |
| Instalación en Windows | MSYS2/MinGW64 (`pacman`) para FFmpeg/SDL3, **o** binarios precompilados registrados por versión en `cmake/deps.cmake`. Verificar al inicio que el FFmpeg de MSYS2 usa el mismo ABI de MinGW que Qt. |
| Formato | `clang-format` (estilo Qt/ Allman-less, 4 espacios, 100 col.), `.editorconfig`. |
| Análisis estático | `clang-tidy` (checks `modernize`, `bugprone`, `performance`), `cppcheck` opcional. |

> Antes de la Fase 1 se debe **arreglar el CMake de `VideoPlayer`** (las fuentes de QtAVPlayer no entran al target) y activar `QT_AVPLAYER_MULTIMEDIA` para audio.

## 2. Estándares de codificación

- **Responsabilidad única**; clases pequeñas; dominio sin dependencias de Qt GUI.
- Nombres: `PascalCase` (tipos), `camelCase` (funciones/propiedades), `m_` en miembros, archivos en minúscula (`speedpolicy.h`).
- Propiedad y vida: `QObject` con padre o `std::unique_ptr`; nada de `new` suelto sin dueño.
- Señales/slots con sintaxis funcional (no strings `SIGNAL()`).
- Sin `#ifdef Q_OS_*` fuera de `adapters/platform/`.
- Hilos: trabajo largo fuera del hilo GUI; comunicación solo por señales encoladas o `QtConcurrent`/`QThread` con objetos *worker*.
- Cadenas visibles al usuario: `tr()`/`qsTr()`; idiomas **es_MX (principal) y en**. Constantes de configuración: en perfil o `Settings`, no *magic numbers*.
- Errores: valores de retorno tipados (`Result<T,Error>`) en dominio; excepciones no cruzan fronteras Qt.
- QML: componentes pequeños, sin lógica de negocio, sin acceso directo al mando.
- Comentarios: el *por qué*, no el *qué*. Cada módulo público lleva cabecera breve con su contrato.

## 3. Estructura y organización
Ver `04-diseno.md §1`. Cada carpeta de `src/` es una librería CMake estática (`core`, `adapters_*`, `app`) para acelerar compilación y permitir pruebas aisladas.

## 4. Gestión de la configuración (SCM)

| Aspecto | Política |
|---|---|
| **Control de versiones** | Git en GitHub. Rama `master` siempre compilable. |
| **Ramas** | `feature/<id>-<tema>`, `fix/…`, `release/x.y`; fusión por *pull request* con revisión (autorrevisión documentada si hay un solo desarrollador). |
| **Commits** | Convencionales: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `build:`. Mensaje en español o inglés (elegir uno y mantenerlo). |
| **Versionado** | **SemVer** (`0.x` hasta el MVP → `1.0.0`). Versión definida en un solo lugar (`CMakeLists.txt`) y expuesta en la app. |
| **Elementos bajo configuración** | Código, `docs/`, `profiles/*.json`, migraciones SQL, traducciones, scripts de build/empaquetado, videos de prueba **pequeños** (Git LFS si crecen). |
| **No versionar** | Binarios de build, FFmpeg/SDL/Qt, bases de datos de usuario, videos grandes (ya cubierto por `.gitignore`). |
| **Terceros vendidos** | `libs/QtAVPlayer/` con archivo `VERSION`/commit de origen y su **LICENSE** (pendiente: hoy falta). Modificaciones locales documentadas en `libs/QtAVPlayer/PATCHES.md`. |
| **Control de cambios** | Issues de GitHub con plantillas (bug, mejora); cambios en requisitos se registran en `docs/` con control de versión del documento y ADR si afectan arquitectura. |
| **Línea base** | Etiqueta Git al cerrar cada hito (`m0`…`m7`) y `v1.0.0` para el MVP. |
| **Releases** | Instalador y *checksums* adjuntos al release; notas de versión (`CHANGELOG.md` estilo *Keep a Changelog*). |
| **Auditoría de configuración** | Antes de cada release: compilación limpia, pruebas verdes, inventario de dependencias y licencias (`THIRD-PARTY-NOTICES.md`) revisado. |

## 5. Integración continua (CI)
GitHub Actions:
1. **Windows (MinGW, Qt 6.12):** configurar → compilar → `ctest` → `windeployqt` (artefacto).
2. **Linux (GCC, Qt 6.12):** compilar y pruebas de dominio (compuerta de portabilidad, aunque sea best-effort en el MVP).
3. **macOS:** best-effort (post-MVP).
4. Verificaciones: `clang-format --dry-run`, `clang-tidy` (informativo), escaneo de licencias.
Criterio: la rama principal no acepta cambios con pruebas rojas.

## 6. Dependencias: reglas
- Toda dependencia nueva requiere: licencia compatible con GPL v3, mantenimiento activo, y nota en `THIRD-PARTY-NOTICES.md`.
- Versiones **fijadas** (Qt 6.12.x, FFmpeg x.y, SDL 3.x).
- Un solo build de FFmpeg para `libav*` y `ffmpeg.exe` (ADR-011).

## 7. Construcción y empaquetado (Windows)
1. `cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH=<Qt/6.12.1/mingw_64>`
2. `cmake --build build` → `ctest --test-dir build`
3. `windeployqt` + copia de DLL de FFmpeg/SDL3 y de `ffmpeg.exe`.
4. Instalador con **Qt Installer Framework (QtIFW)** (decisión del cliente), con avisos de licencia y acceso al código fuente. Mismo tipo de instalador en las tres plataformas.
Linux: AppImage/`.deb` con `linuxdeploy`. macOS: `macdeployqt` + firma/notarización.

## 8. Reutilización
`QtAVPlayer` (terceros), SDL3, FFmpeg, SQLite, Qt. Evitar duplicar funciones ya cubiertas. No se incluye código del proyecto de referencia (Oliver Braunsdorf) salvo atribución y compatibilidad de licencia (ver 08).

## 9. Revisión de código
Lista de comprobación: ¿sigue el diseño y los puertos?, ¿cubre requisitos RF/RNF citados?, ¿hay pruebas?, ¿hilo GUI libre de E/S?, ¿sin `#ifdef` de plataforma?, ¿cadenas traducibles?, ¿licencia de lo agregado?
