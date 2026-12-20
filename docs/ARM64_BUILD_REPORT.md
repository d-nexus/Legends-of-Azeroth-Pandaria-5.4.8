# Informe de compilación ARM64 — Fase 2 (Legends of Azeroth Pandaria 5.4.8)

| Campo | Valor |
|---|---|
| Estado | **Compilación ARM64 nativa verificada en CI; compatibilidad ARM64 completa `PARTIALLY_VERIFIED`** |
| Fecha | 2026-12-20 (UTC) |
| Objetivo | Primera compilación nativa Linux ARM64 del core baseline y validación de binarios en GitHub Actions |
| Repositorio | `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` (público, fork) |
| Rama | `feature/arm64-build-pipeline` |
| PR | [#2](https://github.com/d-nexus/Legends-of-Azeroth-Pandaria-5.4.8/pull/2) (abierta, sin fusionar) |
| Workflow | `.github/workflows/arm64-build.yml` |
| Run de referencia | [50566959133](https://github.com/d-nexus/Legends-of-Azeroth-Pandaria-5.4.8/actions/runs/50566959133) (`success`) |
| Gobierno | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) · [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md) · [ADR-002](adr/ADR-002-compatibilidad-arm64.md) · [ADR-003](adr/ADR-003-compilacion-github-actions.md) · [ADR-007](adr/ADR-007-politica-qa-aprobacion-humana.md) · [ADR-008](adr/ADR-008-proteccion-servicios-the-nexus.md) |
| Riesgos | [`RISK_REGISTER.md`](RISK_REGISTER.md) |

> Este informe recoge únicamente resultados observados en la ejecución `50566959133`. No sustituye la aprobación humana ni declara el servidor funcional: solo cubre compilación, arquitectura, enlazado dinámico y `--version`. El arranque real con base de datos y datos privados, la imagen Docker y el despliegue quedan fuera de la Fase 2.

---

## 1. Objetivo y alcance

Implementar y validar la primera pipeline de compilación Linux ARM64 (`aarch64`) del core baseline en un runner nativo `ubuntu-24.04-arm`, con evidencia archivada de:

- Configuración CMake con `BUILD_DEPLOY=0`, sin `-march=native` ni `-mtune=native`.
- Compilación e instalación de `authserver` y `worldserver`.
- Verificación de arquitectura ELF AArch64, dependencias dinámicas, `--version` y `SHA256SUMS`.
- Logs, versiones de entorno y artefactos con retención limitada.

Exclusiones de la fase: imagen Docker, publicación en GHCR o releases, despliegue, VPS/Coolify, MCP, bases de datos, datos de cliente, Playerbots, sincronización upstream y modificaciones de protecciones de ramas.

---

## 2. Estado inicial verificado

| Comprobación | Resultado |
|---|---|
| Rama local inicial | `develop`, limpia, sincronizada con `origin/develop` (`27bc164ae94fefb734e1459cb169e36961da901a`) |
| `master` local y `origin/master` | `dd2b603fc27591e00762fb1fd1229c0776a068f3` (commit base aprobado) |
| PR #1 | Fusionada en `develop` (`mergeCommit` `27bc164ae94fefb734e1459cb169e36961da901a`) |
| `upstream/master` | `80c4f8fa8268d0fd6a8ad47b640cad1c517f69f5` (no sincronizado) |
| Remotos | `origin` = `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8`, `upstream` = `Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8` |
| Protecciones `master`/`develop` | PR obligatoria, conversaciones resueltas, sin force-push/borrado, `enforce_admins=true`, `required_approving_review_count=0`, sin required status checks |
| Repositorio | Público, fork, rama por defecto `master` |
| Árbol de trabajo | Sin cambios locales ajenos a la tarea |
| Rama creada | `feature/arm64-build-pipeline` desde `origin/develop` |

No se ejecutó reset, clean, checkout destructivo, sincronización con upstream ni cambio de base.

---

## 3. Commit compilado y trazabilidad

| Dato | Valor |
|---|---|
| Commit de PR compilado (`source_head_sha`) | `f48dbb2bd47922146cdf1e444b9732b539dbb7fa` |
| Commit de merge de GitHub Actions (`github.sha` / checkout) | `38b644c8a1b619c873a4de0e0b52c4c03e931332` |
| Base de la rama (`develop`) | `27bc164ae94fefb734e1459cb169e36961da901a` |
| Base aprobada del core | `dd2b603fc27591e00762fb1fd1229c0776a068f3` (ancestro de `develop`) |
| Evento | `pull_request` hacia `develop` |
| Run | [50566959133](https://github.com/d-nexus/Legends-of-Azeroth-Pandaria-5.4.8/actions/runs/50566959133), intento 1, resultado `success` |
| Artefacto de evidencia | `arm64-build-evidence-50566959133-1` (retención 30 días) |
| Artefacto de binarios | `arm64-binaries-50566959133-1` (retención 14 días) |

El checkout de un evento `pull_request` compila el commit de merge generado por GitHub (`refs/pull/2/merge`), que contiene exactamente el árbol del commit de PR `f48dbb2b` fusionado sobre `develop`. Ambos SHA quedan registrados en el log `runner.txt` del artefacto.

> El commit posterior que añade este informe y actualiza `RISK_REGISTER.md` es solo documental; al subirse a la PR se dispara una nueva verificación del workflow sobre el nuevo commit de merge.

---

## 4. Runner y arquitectura detectada

| Dato | Valor observado |
|---|---|
| Label del runner | `ubuntu-24.04-arm` (nativo, sin QEMU) |
| Nombre del runner | `GitHub Actions 1000000723` |
| `uname -m` / `RUNNER_ARCH` | `aarch64` / `ARM64` |
| Núcleo | `Linux ... 7.0.0-1020-azure ... aarch64 GNU/Linux` |
| Imagen del runner | `ubuntu24-arm64` versión `20261213.212.1` |
| Sistema operativo | Ubuntu 24.04.5 LTS (Noble Numbat) |
| CPU visibles | 4 (`nproc=4`) |
| Memoria inicial | 15 GiB totales, ~14 GiB disponibles |
| Disco inicial | Sistema de archivos de 145 G, 105 G disponibles (28 % usado) |
| Reinicio del job | No aplica |

Hallazgo: el runner real dispuso de 145 G de disco y 105 G libres, frente a los 14 G de SSD estimados en el plan. El directorio de build ocupó 2,8 G y la instalación 79 M.

---

## 5. Dependencias y versiones

Todas las dependencias se instalaron desde paquetes oficiales de Ubuntu 24.04 ARM64 con `apt-get install -y --no-install-recommends`.

| Componente | Versión observada / evidencia |
|---|---|
| Compilador | `gcc-13` y `g++-13`: Ubuntu `13.3.0-6ubuntu2~24.04.2`, `13.3.0` |
| CMake activo | `cmake --version` = `3.31.6` (binario resuelto en el runner) |
| CMake de paquete apt | `cmake 3.28.3-1build7` (instalado; no fue la versión reportada por `cmake --version`) |
| Generador | Unix Makefiles, GNU Make 4.3 |
| Bootstrap | Boost `1.83.0` (`libboost-all-dev 1.83.0.1ubuntu2`; headers `BOOST_VERSION 108300`) |
| CMake y Boost | `find_package(Boost 1.71 REQUIRED ...)` encontró Boost `1.83.0` y configuró correctamente |
| OpenSSL | `3.0.13` (`libssl-dev 3.0.13-0ubuntu3.18`) |
| Cliente MySQL | `mysql_config --version` = `8.0.46`; `libmysqlclient-dev 8.0.46-0ubuntu0.24.04.6`; runtime enlazado `libmysqlclient.so.21` |
| Readline | `8.2` (`libreadline-dev 8.2-4build1`) |
| bzip2 | `libbz2-dev 1.0.8-5.1ubuntu0.1` |
| zlib | `1.3` (`zlib1g-dev 1:1.3.dfsg-3.1ubuntu2.3`) |
| binutils / file | `2.42-4ubuntu2.12` / `1:5.45-3build1` |
| glibc | `libc6 2.39-0ubuntu8.13` |
| Estándar C++ | C++20 (`CMAKE_CXX_STANDARD 20` del proyecto) |

### Resolución de la discrepancia de Boost

- `CMake` (`dep/boost/CMakeLists.txt`) exige mínimo **1.71**.
- README del core declara **≥ 1.81 en Linux**.
- `AGENTS.md` del core indica **≥ 1.85**.

Evidencia de esta ejecución: con **Boost 1.83.0** del sistema, CMake configuró, el core compiló y enlazó completando `authserver` y `worldserver`, y `ldd` muestra enlaces a `libboost_filesystem.so.1.83.0` y `libboost_program_options.so.1.83.0`. Por tanto, 1.83.0 satisface el build Linux ARM64 de este commit; no fue necesario instalar Boost ≥ 1.85 y no se cambió el alcance ni se añadieron fuentes externas. La afirmación de `AGENTS.md` (≥ 1.85) es más estricta que el requisito demostrado en este build.

---

## 6. Configuración CMake efectiva

Opciones pasadas a CMake en el workflow:

```text
-DCMAKE_BUILD_TYPE=Release
-DCMAKE_C_COMPILER=gcc-13
-DCMAKE_CXX_COMPILER=g++-13
-DCMAKE_INSTALL_PREFIX=<workspace>/install
-DCMAKE_EXPORT_COMPILE_COMMANDS=ON
-DBUILD_DEPLOY=0
-DSERVERS=1
-DSCRIPTS=1
-DTOOLS=0
-DELUNA=0
-DPLAYERBOTS=0
-DUSE_MODULES=1
-DAUTH_SERVER=1
-DUSE_COREPCH=1
-DUSE_SCRIPTPCH=1
-DWITH_COREDEBUG=0
-DWITH_WARNINGS=0
-DCMAKE_C_FLAGS=-fno-strict-aliasing
-DCMAKE_CXX_FLAGS=-fno-strict-aliasing
```

Valores leídos de `CMakeCache.txt` en el runner (`evidence/cmake-options.txt`):

```text
AUTH_SERVER:BOOL=1
BUILD_DEPLOY:BOOL=0
CMAKE_BUILD_TYPE:STRING=Release
CMAKE_CXX_COMPILER:STRING=/usr/bin/g++-13
CMAKE_CXX_FLAGS:STRING=-fno-strict-aliasing
CMAKE_C_COMPILER:STRING=/usr/bin/gcc-13
CMAKE_C_FLAGS:STRING=-fno-strict-aliasing
ELUNA:BOOL=0
PLAYERBOTS:BOOL=0
SCRIPTS:BOOL=1
TOOLS:BOOL=0
USE_COREPCH:BOOL=1
USE_MODULES:BOOL=1
USE_SCRIPTPCH:BOOL=1
```

- Sin `-march=native` ni `-mtune=native`: comprobado en `CMakeCache.txt` y `compile_commands.json` (log `flags-validation.txt`).
- Compilación con `cmake --build build --parallel 2`.
- Instalación en prefijo temporal bajo el workspace del runner, no en `/server/wow/horizon`.

---

## 7. Tiempos y recursos

| Etapa / métrica | Valor |
|---|---|
| Inicio del run (UTC) | 2026-12-20 01:49:21 |
| Inicio del job (UTC) | 2026-12-20 01:49:27 |
| Instalación de dependencias | ~31 s |
| Configuración CMake | ~4 s (3,3 s de configure + generate) |
| Compilación (`build`) | **2151 s (35 min 51 s)**, código de salida 0 |
| Job completo | 36 min 40 s (hasta 02:26:07) |
| Run completo | 36 min 47 s (hasta 02:26:08) |
| Directorio de build | 2,8 G |
| Instalación (`install/`) | 79 M |
| Memoria al finalizar | 15 GiB totales, ~13 GiB disponibles |
| Disco al finalizar | 145 G totales, 102 G disponibles (30 % usado) |

Los tiempos de cada paso también están disponibles en la página del run y en el historial de GitHub Actions.

---

## 8. Resultados de validaciones

| Validación | Método | Resultado | Evidencia |
|---|---|---|---|
| Runner ARM64 nativo | `uname -m`, `RUNNER_ARCH`, `uname -a` | **PASS** (`aarch64`, `ARM64`, `ubuntu-24.04-arm`) | `runner.txt`, `os-release.txt` |
| Sin datos de cliente en Git | `git ls-files` filtrado por extensiones MPQ/DBC/M2/WMO/ADT/BLP/WDL/WLW/WLQ | **PASS** (0 coincidencias) | `no-proprietary-data.txt` |
| Configuración y compilación | `cmake` + `cmake --build --parallel 2` | **PASS** (código 0) | `cmake-configure.log`, `cmake-build.log`, `build-timing.txt` |
| Flags portables | `grep` de `-march=native`/`-mtune=native` en cache y `compile_commands.json` | **PASS** (ninguno presente) | `flags-validation.txt` |
| Arquitectura ELF | `file` y `readelf -h` | **PASS**: ambos `ELF 64-bit LSB pie executable, ARM aarch64`, `Class: ELF64`, `Machine: AArch64` | `elf-validation.txt` |
| Dependencias dinámicas | `ldd` | **PASS**: ninguna `not found` | `ldd.txt`, `ldd-validation.txt` |
| `authserver --version` | Ejecución del binario instalado | **PASS** (código 0) | `version-validation.txt` |
| `worldserver --version` | Ejecución del binario instalado | **PASS** (código 0) | `version-validation.txt` |
| Integridad de artefactos | `sha256sum -c` sobre el artefacto descargado | **PASS** (`authserver: OK`, `worldserver: OK`) | `SHA256SUMS` |

### 8.1 Arquitectura ELF

```text
authserver:  ELF 64-bit LSB pie executable, ARM aarch64, version 1 (GNU/Linux), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, ..., for GNU/Linux 3.7.0, not stripped
worldserver: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (GNU/Linux), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, ..., for GNU/Linux 3.7.0, not stripped

readelf -h: Class: ELF64 / Machine: AArch64 (ambos)
```

### 8.2 Dependencias dinámicas (`ldd`)

Sin bibliotecas faltantes. Dependencias externas observadas:

- `authserver`: `libcrypto.so.3`, `libssl.so.3`, `libmysqlclient.so.21`, `libboost_filesystem.so.1.83.0`, `libboost_program_options.so.1.83.0`, `libstdc++.so.6`, `libgcc_s.so.1`, `libc.so.6`, `libresolv.so.2`, `libz.so.1`, `libzstd.so.1`, `libm.so.6`, loader `/lib/ld-linux-aarch64.so.1`.
- `worldserver`: además de las anteriores, `libreadline.so.8` y `libtinfo.so.6`.

### 8.3 Prueba de versión

Ambos ejecutables terminaron con código 0 y mostraron:

```text
Pandria 5.4.8 rev. Archive  ( branch) (Unix, Release, Static)
```

Ambos admiten `--version` (opción `v`/`--version` en `Main.cpp`).

**Limitación observada:** la salida indica `rev. Archive` y no incrusta el SHA de Git porque `cmake/genrev.cmake` usa Mercurial (`hg`) y el clon es Git; durante configure se emite `WARNING - No revision-information found - have you been tampering with the sources?`. No se modificó el core para evitar un falso error; la trazabilidad del build se conserva en los metadatos del run y en `SHA256SUMS`.

### 8.4 SHA256 de los ejecutables

```text
ff37c3372f80b5ae2c5d068ea3aca4c36f44743d82f5f64b1c470175075e7efc  authserver
b96f74b8de34df82ac8aa5fbb49d271dc55806bc93633ec0f28fa6ca7a587d28  worldserver
```

Tamaños:

| Binario | Bytes | Tamaño legible |
|---|---:|---:|
| `authserver` | 2 160 472 | 2,1 M |
| `worldserver` | 80 457 512 | 77 M |

### 8.5 Reproducibilidad

- Commit de PR compilado: `f48dbb2bd47922146cdf1e444b9732b539dbb7fa` (commit de merge `38b644c8a1b619c873a4de0e0b52c4c03e931332`).
- Runner: `ubuntu-24.04-arm`, imagen `ubuntu24-arm64 20261213.212.1`, `GitHub Actions 1000000723`.
- Versiones de dependencias, opciones CMake y resultado final: registrados en este informe y en el artefacto de evidencia.
- SHA256 de ejecutables: registrados arriba.
- **No se declara reproducibilidad binaria entre ejecuciones independientes:** no se compararon los hashes de dos builds distintos en esta fase; solo se registra la evidencia de esta compilación.

### 8.6 Seguridad

| Comprobación | Resultado |
|---|---|
| Secretos en workflow o repositorio | **PASS**: no se añadieron secretos, credenciales ni tokens; el workflow no usa `secrets.*` |
| Datos propietarios / cliente | **PASS**: sin MPQ, DBC, mapas ni datos de cliente en el repositorio; comprobación automática en el job |
| Permisos del workflow | **PASS**: `permissions.contents: read` a nivel de workflow y job; sin `write`, sin `packages`, sin `id-token` |
| Actions fijadas por SHA | **PASS**: `actions/checkout` y `actions/upload-artifact` fijadas por SHA completo con comentario de versión |
| Eventos y ramas | **PASS**: solo `pull_request` hacia `develop` y `workflow_dispatch`; sin `pull_request_target` |
| Publicación automática | **PASS**: sin Docker, sin GHCR, sin releases, sin despliegue, sin acceso al VPS |
| Checkout seguro | **PASS**: `persist-credentials: false`, `fetch-depth: 1` |

---

## 9. Errores encontrados e incidencias

1. **Primer commit de la rama rechazado por validación de workflow** (`66655906`): el run [50566620556](https://github.com/d-nexus/Legends-of-Azeroth-Pandaria-5.4.8/actions/runs/50566620556) falló antes de crear el job con `Unrecognized named-value: 'runner'` porque `runner.temp` se usaba en `env` a nivel de job. Se corrigió en `f48dbb2b` usando rutas bajo `github.workspace`; no se ejecutó compilación en ese intento fallido. Los workflows upstream disparados por el commit obsoleto se cancelaron para evitar ejecuciones duplicadas.
2. **Aviso de revisión de `genrev.cmake`**: el proyecto usa `hg id` pero el repositorio es Git; se emite un warning en configure y `--version` muestra `rev. Archive`. No impidió compilar ni ejecutar; se documenta como limitación y no se alteró el core.
3. **Versión de CMake**: `cmake --version` en el runner fue `3.31.6`, mientras el paquete apt instalado es `cmake 3.28.3-1build7`. El build usó el binario activo del runner (`3.31.6`). Registrar la ruta absoluta de CMake queda como mejora futura para el manifiesto de entorno.
4. **Tamaño de disco del runner**: el almacenamiento observado fue 145 G (105 G libres), no los 14 G indicados en la documentación de referencia. El build consumió ~2,8 G; la estimación de riesgo R-07 se actualiza con este dato, manteniendo cautela ante variaciones futuras del runner.

---

## 10. Limitaciones y riesgos pendientes

- **Compatibilidad ARM64 completa:** sigue `PARTIALLY_VERIFIED`. Se verificó compilación, enlace, arquitectura y `--version` en Linux ARM64; falta arranque real de AuthServer/WorldServer con MySQL y datos privados, login y pruebas en la CPU objetivo (Ampere Altra) según ADR-002.
- **`workflow_dispatch`:** está declarado en el workflow, pero GitHub solo permite lanzarlo manualmente cuando el workflow existe en la rama por defecto (`master`); no se probó en esta fase y no se toca `master`. La ejecución por `pull_request` hacia `develop` sí está verificada.
- **Reproducibilidad binaria:** no comparada entre builds independientes.
- **Boost:** 1.83.0 funciona para este build; una futura decisión de subir a ≥ 1.85 deberá justificarse y probarse de forma independiente.
- **MySQL servidor:** solo se validó el cliente `libmysqlclient` 8.0.46; no se arrancó servidor MySQL ni se importó base alguna.
- **Docker / GHCR / despliegue:** fuera de alcance de la Fase 2; corresponden a Fases 3 y siguientes.
- **Documentos de diseño:** `docs/ARM64_BUILD_PLAN.md`, `docs/PROJECT_SPEC.md` y ADR mantienen el estado de sus fases anteriores; su actualización de estado queda pendiente de decisión humana para no ampliar los archivos autorizados de esta PR.
- **Required status checks:** no se añadieron a las protecciones de ramas porque modificar protecciones está prohibido en esta fase.

---

## 11. Conclusión

La pipeline `.github/workflows/arm64-build.yml` compiló correctamente el core baseline en un runner nativo Linux ARM64 (`ubuntu-24.04-arm`) a partir del commit de PR `f48dbb2b`, generó `authserver` y `worldserver` como ejecutables ELF 64-bit AArch64, sin dependencias dinámicas faltantes, con `--version` funcional en ambos y hashes SHA256 archivados. Los logs, versiones del entorno, resultados de validaciones y binarios están conservados como artefactos del run `50566959133` con retenciones de 30 y 14 días.

No se fusionó, no se desplegó, no se publicó imagen ni paquete, no se modificó `master` ni el VPS. La Fase 2 de compilación ARM64 queda implementada y verificada a nivel de pipeline y binarios; la Fase 3 (imagen Docker ARM64) y la validación funcional de arranque/login quedan pendientes.

**Revisión independiente y aprobación:** el trabajo fue ejecutado íntegramente por un único agente/rol, sin subagentes. No se simula una revisión independiente: el checklist de revisión y las validaciones se aplicaron por el mismo ejecutor (evidencia en el run y los artefactos). La revisión independiente requerida por [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) y la aprobación humana de la PR quedan pendientes antes de fusionar.
