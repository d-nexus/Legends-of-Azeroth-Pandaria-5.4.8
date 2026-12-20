# Plan técnico — Servidor comunitario World of Warcraft: Mists of Pandaria 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Auditoría Fase 0 completada — integrada en el gobierno de la Fase 1** |
| Fecha de auditoría | 2026-12-19 (UTC) |
| Proyecto local | `/home/dnexus/Proyectos/WOW_Pandaria` (vacío al iniciar la auditoría; repositorio Git y fork preparados en Fase 1) |
| Gobierno vigente | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) · [`PROJECT_SPEC.md`](PROJECT_SPEC.md) · [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) · [`adr/`](adr/) |
| Alcance de la auditoría | Investigación remota, diseño y documentación. Sin compilación, sin despliegue, sin SSH al VPS y sin tocar servicios existentes |
| Documentos relacionados | [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md), [`COOLIFY_DEPLOYMENT_PLAN.md`](COOLIFY_DEPLOYMENT_PLAN.md), [`MCP_ARCHITECTURE.md`](MCP_ARCHITECTURE.md), [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md), [`RISK_REGISTER.md`](RISK_REGISTER.md) |

> **Regla de evidencia:** todo dato marcado como *verificado* procede de una fuente consultada durante esta auditoría (repositorios, GitHub API, `git ls-remote` o documentación oficial). Las propuestas de infraestructura, pruebas, rendimiento y versiones futuras son *hipótesis de diseño* y requieren validación experimental y aprobación humana. En la auditoría no se ejecutó ningún test funcional ni compilación. En la Fase 1 de gobierno se creó el fork y se añadieron constitución, especificación, flujo y ADR; el build y el despliegue siguen sin implementarse.

---

## 1. Resumen ejecutivo

1. **Core recomendado:** `Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8`, rama `master`, fijado en el commit `dd2b603fc27591e00762fb1fd1229c0776a068f3`. Es el repositorio candidato principal, está activo, usa GPL-2.0 y sus workflows de `master` para Linux x86-64 y macOS arm64 terminaron en verde el 2026-12-19. No se recomienda sustituirlo por los forks de referencia.
2. **Compatibilidad ARM64 Linux:** **no está demostrada**. El README declara AMD64/AArch64, existe CI de macOS arm64 en verde y el código tiene detección de `aarch64`, pero no hay workflow Linux ARM64, ni compilación nativa registrada, ni imagen Docker ARM64, ni prueba de arranque en Ubuntu 24.04 ARM64. Estado: **parcialmente verificado**.
3. **Dependencias:** GCC ≥ 13 o Clang ≥ 12, C++20, CMake ≥ 3.27.2 (aunque `CMakeLists.txt` declara un mínimo menor), Boost (el README pide ≥ 1.81 en Linux; el `AGENTS.md` del core pide ≥ 1.85; hay que resolver la discrepancia en el primer build), OpenSSL 1.1.1 o 3.0–3.1.1 (3.2.0 no soportado), cliente MySQL y servidor MySQL 5.7 u 8.0–8.1. La opción a validar es **MySQL 8.0.x**, no MariaDB ni MySQL 8.4/9.x sin pruebas.
4. **Compilación sin usar el VPS:** técnicamente viable con un runner nativo `ubuntu-24.04-arm` de GitHub Actions. Según la documentación oficial consultada, los runners ARM64 estándar están disponibles para **repositorios públicos**; en repositorios privados se necesitan runners mayores de pago u otra estrategia. No se ha ejecutado nada todavía.
5. **Hallazgo crítico de portabilidad:** la opción por defecto `BUILD_DEPLOY=1` añade `-march=native`. Una imagen construida así en un runner puede contener instrucciones no disponibles en la CPU Ampere Altra/Neoverse N1 del VPS Oracle. El build de imagen debe usar `BUILD_DEPLOY=0` y banderas portables explícitas.
6. **Base de datos:** el repositorio contiene `sql/base/auth.sql` y `sql/base/characters.sql`, pero **no** un esquema base `world` en `sql/base`; el mundo base procede de un release asset aparte (`WDB20231230`/`WORLD_DB`) y después hay decenas de actualizaciones incrementales. La importación y actualización deben diseñarse como un procedimiento reproducible y aislado, nunca contra bases de datos existentes.
7. **Presupuesto inicial:** 1 CPU para WorldServer, 0.25 para AuthServer, 0.5 para MySQL y un máximo orientativo de 4 GiB de memoria son **límites de laboratorio no validados**. No hay evidencia de que sean suficientes para el core ni para 100 jugadores. Deben aplicarse como límites de cgroup, medirse y detenerse si afectan a los servicios existentes.
8. **QA:** los workflows del core solo compilan y ejecutan `--version`; no se ha identificado una suite funcional automatizada. Los walkers y bots del fork `quietpatcher` son una referencia valiosa, pero sus cifras son afirmaciones del README no verificadas por nosotros y no equivalen a pruebas humanas.
9. **MCP:** se diseña una arquitectura inicial **local en el PC de desarrollo**, trabajando sobre copias sincronizadas y saneadas de BD/logs, sin exponer puertos nuevos ni dar credenciales de producción. La conexión remota de solo lectura se pospone a una revisión de seguridad y autorización posteriores.
10. **Prioridad absoluta:** no se modificó el VPS, Docker, Coolify, firewall, SSH ni ninguna base de datos. Cualquier acción sobre el VPS requiere aprobación explícita y un preflight de recursos.

---

## 2. Comparativa de cores

Snapshot consultado el 2026-12-19 mediante GitHub API, archivos `raw.githubusercontent.com` y `git ls-remote`. No se clonó ni descargó ningún core.

| Aspecto | `Legends-of-Azeroth/...-5.4.8` (principal) | `1LineAtaTime/LoA-Pandaria-Playerbots` | `quietpatcher/...-5.4.8` |
|---|---|---|---|
| Rama por defecto | `master` | `playerbot` | `custom` |
| HEAD verificado | `dd2b603fc27591e00762fb1fd1229c0776a068f3` | `dda1bff329daa5c3c6a8e10e1466b0b90dacf792` | `0e03b1d8802c97c8947ac8cca35d58d06436f951` |
| Licencia | GPL-2.0 | GPL-2.0 | GPL-2.0 |
| Relación | Fork activo según la API (`fork: true`); es la referencia de los otros dos forks | Fork de LoA orientado a Playerbots | Fork de LoA; su propia rama `master` está en `e3267ed...` |
| Actividad observada | Commits el 2026-12-19; 100 commits entre 2026-09-12 y 2026-12-19; 37 issues/PR abiertos según API | Commits el 2026-12-19; releases `v1.1.1` (2026-11-13) y pre-release diaria `ci-playerbot` | Commits de sincronización recientes; sin tags ni releases |
| Propósito declarado | Core MoP 5.4.8, scripts, Eluna, módulo `mod_playerbots` | Core con módulo Playerbots completo: bot chat, grupos, mazmorras, BG, arenas | BotLife, walkers de misiones, comandos de prueba por ruta de jugador, correcciones selectivas |
| CI observado | Workflows Linux x64 GCC/Clang y macOS arm64. En `master`: runs `50473927321` (GCC), `50473927335` (Clang) y `50473927319` (macOS arm64), los tres `success` | Workflows x64 Linux genérico, Clang, Windows y macOS arm64; pre-release diaria; job de BD con `mysql:8.0` en el workflow inspeccionado | Workflows con los mismos nombres que el upstream; sin evidencia observada de CI ARM64 Linux |
| Evidencia ARM64 | Declarada en README; CI macOS arm64 en verde; sin workflow Linux ARM64 | Declarada en README; CI macOS arm64 y builds x64; sin workflow Linux ARM64 observado | Declarada en README; sin evidencia ARM64 Linux adicional observada |
| Docker | Sin `Dockerfile` observado en el árbol del core principal | No se identificó en los workflows inspeccionados; no concluyente | No se identificó en la documentación/workflows inspeccionados; no concluyente |
| SQL / BD | `sql/base/{auth,characters}.sql` y actualizaciones incrementales; sin base `world` en `sql/base` | Incluye SQL del módulo Playerbots y una BD separada `mop_playerbots`; su CI tiene un job de actualizaciones sobre MySQL 8.0 | README indica que las correcciones de datos van en su propia BD world y **no están en el repositorio** |
| QA | Compilación + `authserver/worldserver --version` | Compilación + empaquetado + comprobación de actualizaciones SQL | `.botlife walk`, `.botlife qt`, `.botlife lfgtest`; walkers y BotLife; afirmaciones de resultados en README |
| Puntos fuertes | Fuente principal, activa, CI x64/ARM64 macOS, comunidad y PRs | Módulo Playerbots amplio y releases; workflow x64 portable con `BUILD_DEPLOY=0` | Experiencia concreta en QA de misiones, correcciones de crashes y comandos por ruta de jugador |
| Riesgos / dudas | Sin build ARM64 Linux; bugs abiertos (p. ej. #235 crash en pools, #538 shutdown en Windows); README/AGENTS con requisitos de Boost discrepantes | Playerbots declarado en fase temprana; divergencia del upstream; sin ARM64 Linux | Cifras del README no auditadas; README con conteos de PR inconsistentes; sin releases; cambios de mundo fuera del repo; divergencia del upstream |
| Papel recomendado | **Core canónico y base de producción** | **Donante/referencia** para una futura integración selectiva de Playerbots | **Referencia de QA y correcciones**; backports selectivos mediante PR y pruebas |

### Diferencias relevantes entre los tres

- El core principal tiene `PLAYERBOTS=1` y `ELUNA=1` como valores por defecto, pero el propio `AGENTS.md` advierte que Playerbots está en fase temprana y recomienda desactivar Eluna cuando se usan bots. El fork de Playerbots aporta un módulo mucho más desarrollado y un flujo de pre-release diario; no debe sustituir automáticamente al principal.
- El fork `quietpatcher` aporta el enfoque más cercano a QA funcional observado: bots jugando cadenas de misiones, walkers y comandos que atraviesan handlers de paquetes del cliente. Su README afirma 1.039 misiones jugadas y 962 superadas en la última ejecución completa (octubre de 2026), y 171 mazmorras completadas de 430 iniciadas en una muestra de 24 horas. **No hemos verificado esas cifras** ni las consideramos evidencia para nuestro servidor.
- Los tres forks son GPL-2.0. Cualquier integración de código debe mantener la trazabilidad de autoría, licencia y pruebas.

---

## 3. Selección justificada del core

### Decisión propuesta

> **Estado Fase 1:** decisión aceptada. El fork público `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` fue creado con relación de fork y el commit inicial está fijado (ver [`ADR-001`](adr/ADR-001-seleccion-del-core.md)). El flujo de ramas se define en [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md).

Usar **`Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8`** como core canónico, fijado en un commit concreto (`dd2b603fc27591e00762fb1fd1229c0776a068f3`) y no en un seguimiento automático de `master`.

### Motivos

1. Es el repositorio candidato prioritario definido en el encargo y la referencia que los otros dos forks declaran seguir o con la que se comparan.
2. Tiene actividad reciente y CI de compilación en verde en `master` para Linux x86-64 y macOS arm64, lo que reduce el riesgo inicial frente a un fork sin releases.
3. Concentra el core, scripts, SQL de actualizaciones y sistema de módulos; permite integrar después piezas de Playerbots/QA de forma selectiva sin cambiar la base de golpe.
4. Los forks de referencia tienen valor claro pero distinto:
   - `1LineAtaTime` es el candidato natural para una **integración posterior y aprobada** del módulo Playerbots, no para reemplazar el core el primer día.
   - `quietpatcher` es una **referencia de ingeniería de QA** y un origen de backports pequeños; su propia documentación reconoce que parte de sus datos de mundo no están en el repositorio.
5. Sustituir el core por cualquiera de los forks introduciría divergencia, menor madurez de release y una superficie de revisión mucho mayor antes de tener siquiera un build ARM64 propio.

### Condiciones y límites de la decisión

- Crear un fork propio o repositorio del proyecto solo tras confirmar titularidad, visibilidad (público/privado), nombre y política de licencias.
- Fijar el commit inicial y registrar su SHA en cada build; las actualizaciones del core serán PR revisados, no sincronizaciones ciegas.
- No integrar Playerbots ni BotLife/walkers en el core canónico durante la Fase 1.
- Cualquier backport de los forks debe: (a) partir de una rama propia, (b) explicar el fallo que corrige, (c) incluir prueba de regresión, (d) pasar QA y revisión humana antes de `master`.
- Mantener los avisos de licencia GPL-2.0 y la trazabilidad de autores; no mezclar código de licencia incompatible.

---

## 4. Compatibilidad ARM64

### Evidencia verificada

| Evidencia | Resultado | Alcance |
|---|---|---|
| README del core | Declara “AMD64 or AArch64 CPU architecture” y “GCC >= 13.0, Clang >= 12.0” | Declaración del proyecto; no prueba de ejecución |
| Workflow `macos-arm-build.yml` | `runs-on: macos-15`; CMake + Ninja + `authserver/worldserver --version` | macOS arm64, no Linux/glibc ni contenedor Docker |
| Workflow `linux_gcc.yml` | `runs-on: ubuntu-24.04` (x86-64), GCC 13; run `50473927321` en `success` | Linux x86-64 |
| Workflow `linux_clang.yml` | `runs-on: ubuntu-24.04` (x86-64), Clang 15; run `50473927335` en `success` | Linux x86-64 |
| `cmake/macros/CheckPlatform.cmake` | Reconoce `aarch64` como `arm64` | Existencia de lógica de plataforma; no garantiza compilación |
| `dep/jemalloc/CMakeLists.txt` | Rama específica para `aarch64` (desactiva `pause` x86) | Señal positiva de portabilidad parcial |
| CI Linux ARM64 (`ubuntu-24.04-arm`) | **No existe** en los workflows inspeccionados | Hueco principal de evidencia |
| `Dockerfile` / imagen ARM64 | **No observado** | Sin verificación de runtime contenedor |
| Ejecución real de WorldServer/AuthServer en ARM64 Linux | **No realizada** | Pendiente de auditoría |

### Conclusión de estado

- **Compatibilidad ARM64 Linux:** `Parcialmente verificado` (solo declaración + macOS arm64 + lógica de código). **No afirmar que funciona** hasta completar un build nativo Ubuntu 24.04 ARM64 y un smoke test en contenedor ARM64.
- **Compatibilidad ARM64 Docker:** `Pendiente de auditoría`.
- **Rendimiento ARM64:** `Pendiente de auditoría`; no existe medición propia.

### Riesgos específicos de arquitectura

- **`-march=native`:** `cmake/compiler/gcc/settings.cmake` añade `-march=native` cuando `BUILD_DEPLOY=1` (valor por defecto). El runner de GitHub y la CPU Ampere Altra del VPS pueden no tener exactamente las mismas extensiones. La imagen debe construirse con `-DBUILD_DEPLOY=0` y sin optimizaciones específicas del host.
- **Dependencias del sistema:** aunque macOS arm64 compile, Linux ARM64 depende de las versiones y ABI de Boost, OpenSSL, MySQL client y libc de Ubuntu 24.04. Es una combinación distinta.
- **Base de datos:** no hay evidencia de que el job SQL/MySQL 8.0 se haya ejecutado en ARM64 en el core principal; el CI del fork de Playerbots usa `mysql:8.0` pero en runner x64.

### Validación mínima requerida antes de declarar compatibilidad

1. Compilar en `ubuntu-24.04-arm` con GCC 13, `BUILD_DEPLOY=0`, sin `-march=native`, con las opciones del plan de build.
2. Verificar ELF `AArch64`, ausencia de bibliotecas faltantes (`ldd`) y `authserver --version` / `worldserver --version`.
3. Construir una imagen `linux/arm64` nativa y ejecutar los binarios dentro del contenedor.
4. Arrancar AuthServer y WorldServer en un entorno aislado con BD y datos privados; comprobar inicio, login y estabilidad básica.
5. Registrar versiones, logs, SHA de imagen y resultados. Solo entonces cambiar el estado a `Verificado`.

---

## 5. Dependencias y versiones

| Componente | Requisito declarado / evidencia | Opción propuesta para el primer build | Estado |
|---|---|---|---|
| SO | Ubuntu 24.04 ARM64 (VPS); runner `ubuntu-24.04-arm` para build | Ubuntu 24.04 ARM64 en runner y runtime | Verificado como requisito del entorno; build pendiente |
| Compilador | GCC ≥ 13 o Clang ≥ 12; CI upstream usa GCC 13 y Clang 15 en x64 | `g++-13` de Ubuntu 24.04; Clang como job secundario opcional | Workflow verificado; compilación ARM64 pendiente |
| CMake | README: ≥ 3.27.2; `CMakeLists.txt`: mínimo 3.16 | Usar CMake ≥ 3.27.2 del runner; registrar versión exacta | Discrepancia documentada |
| Estándar | C++20 (`CMAKE_CXX_STANDARD 20`) | C++20 | Verificado en `CMakeLists.txt` |
| Boost | README: ≥ 1.81 en Linux; `AGENTS.md` del core: ≥ 1.85; `dep/boost` busca ≥ 1.71 en Unix | Probar Boost del sistema de Ubuntu 24.04; si no cumple o falla, instalar Boost ≥ 1.85 de forma reproducible | **Discrepancia a resolver en el primer build** |
| OpenSSL | 1.1.1 o 3.0–3.1.1; 3.2.0 no soportado (nota del README sobre MySQL ≥ 8.0.33) | Serie OpenSSL 3.0.x de Ubuntu 24.04; verificar con `openssl version` | Requisito verificado; versión exacta a confirmar |
| Cliente MySQL | `libmysqlclient` / `mysql_config`; dep CMake `find_package(MySQL)` | `libmysqlclient-dev` de Ubuntu 24.04; registrar versión | Pendiente de verificación en runner |
| Servidor MySQL | README: MySQL 5.7 u 8.0–8.1; CI del fork Playerbots usa `mysql:8.0` | **MySQL 8.0.x** oficial, etiqueta fijada por digest; no 8.4/9.x, no MariaDB sin pruebas | Recomendación de diseño; sin desplegar |
| readline / bz2 / zlib | Usadas por el core/herramientas; workflows instalan `libreadline-dev`, `libbz2-dev` | Paquetes de runtime correspondientes; `TOOLS=0` en build base | Verificado en workflows parcialmente |
| jemalloc | Vendored en `dep/jemalloc`, con rama `aarch64` | Incluido por el core en Linux | Verificado en código |
| Otras vendidas | fmt, SFMT, g3dlite, RecastNavigation, GSOAP, utf8cpp, zlib, StormLib/bzip2 para tools, Lua/Eluna opcional | No instalar por separado salvo que el build lo pida | Verificado en `dep/CMakeLists.txt` |
| Datos de cliente | DBC, mapas, vmaps, mmaps, MPQ | **Nunca** en Git, imagen ni artifacts públicos; volumen privado de runtime | Prohibición del encargo |

Notas:

- La documentación del core no declara MariaDB como soportada, aunque `FindMySQL.cmake` contenga pistas de MariaDB. No se selecciona MariaDB por costumbre ni por aparecer en un `find_path`.
- El README condiciona la incompatibilidad de OpenSSL 3.2.0 a MySQL ≥ 8.0.33. Para evitar ambigüedad se usará OpenSSL 3.0.x y MySQL 8.0.x, ambos de la misma base Ubuntu 24.04, y se registrará la salida de configuración.
- Las versiones exactas de los paquetes de Ubuntu 24.04 no se pudieron confirmar íntegramente en esta auditoría; se registrarán durante el primer build.

---

## 6. Arquitectura de compilación GitHub Actions

El diseño detallado está en [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md). Resumen:

### Estrategia

- **Runner nativo:** `ubuntu-24.04-arm` (4 vCPU, 16 GB RAM, 14 GB SSD según la referencia oficial de runners). No usar QEMU para compilar el core.
- **Disponibilidad:** según el changelog oficial consultado, los runners ARM64 estándar son gratuitos para repositorios públicos; no están disponibles como estándar en repositorios privados. Si el repositorio es privado, habrá que decidir entre runner mayor de pago u otra alternativa, sin usar el VPS productivo.
- **Compilación fuera de Docker:** CMake y `make` en el runner; después se construye una imagen de runtime ARM64 con los binarios ya compilados. Esto evita compilar dentro de la imagen y facilita cachear y auditar.
- **Opciones base propuestas:** `-DCMAKE_BUILD_TYPE=Release -DBUILD_DEPLOY=0 -DSCRIPTS=1 -DTOOLS=0 -DELUNA=0 -DPLAYERBOTS=0 -DCMAKE_INSTALL_PREFIX=/opt/wow`, con `-fno-strict-aliasing` explícito y sin `-march=native`.
- **Líneas separadas:**
  - `core-baseline`: sin Eluna ni Playerbots; es la única candidata a estable.
  - `core-tools`: con `TOOLS=1`; manual, no bloqueante para estable.
  - `core-eluna`: con `ELUNA=1`, `PLAYERBOTS=0`; manual.
  - `core-playerbots`: con `PLAYERBOTS=1`, `ELUNA=0`; experimental/pre-release, nunca estable automática.

### Jobs y puertas

1. `preflight`: checkout fijado por SHA, comprobar espacio libre, versiones de herramientas y ausencia de archivos prohibidos.
2. `build-core`: configurar, compilar e instalar en prefijo limpio; subir logs siempre.
3. `verify-binaries`: `file`/`readelf` para ELF AArch64, `ldd` sin dependencias faltantes, `--version` de ambos binarios.
4. `docker-image`: construir `linux/arm64` de forma nativa con `docker buildx`, ejecutar smoke `--version` dentro de la imagen.
5. `publish-ghcr`: solo en ramas/tags autorizados y tras las puertas anteriores; en PR nunca se publica.

### Política de etiquetas

| Etiqueta | Cuándo | Condición |
|---|---|---|
| `ghcr.io/<owner>/<repo>:sha-<full-sha>` | Cualquier build validado desde rama protegida/tag | Puertas de compilación, binarios e imagen |
| `:edge` | Push a la rama de integración | Mismas puertas; no es estable |
| `:vX.Y.Z-rc.N` | Tag de pre-release | Pruebas de laboratorio; sin promesa de estabilidad |
| `:vX.Y.Z` | Tag de release | Environment con revisores, QA funcional aprobada y backup verificado |
| `:latest` | **No se genera automáticamente** | Solo decisión humana explícita si se decide usarla |

El workflow no se ha creado ni ejecutado. Su implementación pertenece a la Fase 2 y requiere autorización para añadir archivos a `.github/workflows/`; la Fase 1 lo prohíbe expresamente. Véase [`ADR-003`](adr/ADR-003-compilacion-github-actions.md).

---

## 7. Diseño Docker

Diseño detallado en [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md) (sección de imagen) y [`COOLIFY_DEPLOYMENT_PLAN.md`](COOLIFY_DEPLOYMENT_PLAN.md).

- **Una imagen inmutable con ambos binarios** (`authserver` y `worldserver`) y dos servicios que ejecutan solo el suyo. Alternativa descartada por ahora: dos imágenes separadas, que duplican dependencias y superficie de publicación sin beneficio inicial.
- **Runtime:** `ubuntu:24.04` ARM64 fijado por digest, sin compilador ni herramientas de build, con las bibliotecas de runtime necesarias según `ldd` del primer build.
- **Usuario:** no-root (`wow`) con UID/GID fijos; `no-new-privileges`; capabilities mínimas; root filesystem de solo lectura donde la aplicación lo permita; `/tmp` en `tmpfs`.
- **Rutas:** `/opt/wow/bin` (binarios), `/opt/wow/etc` (configuración, no secreta en la imagen), `/opt/wow/data` (datos de cliente montados en solo lectura), `/var/lib/wow/logs` (volumen escribible).
- **Sin datos propietarios:** ni MPQ, ni DBC, ni mapas, ni SQL world con datos de Blizzard dentro de la imagen o del repositorio.
- **Sin secretos:** las contraseñas de BD y configuración sensible se inyectan en tiempo de ejecución desde secretos de Coolify o montajes privados; no se hornean en capas de imagen.
- **Prohibido en la imagen:** `root/root` por defecto, SOAP expuesto, consola remota, `latest`, paquetes de compilación o credenciales de desarrollo.
- **Verificación:** smoke de `--version` en la imagen arm64; el arranque completo del servidor requiere datos privados y se prueba en laboratorio, no en GitHub.

---

## 8. Diseño Coolify

Plan completo en [`COOLIFY_DEPLOYMENT_PLAN.md`](COOLIFY_DEPLOYMENT_PLAN.md). No se creó ningún proyecto, stack, volumen ni secreto en Coolify.

### Topología futura

```text
Cliente WoW 5.4.8
   │  TCP 3724 (auth)
   │  TCP 8085 o puerto elegido (world)
   ▼
Coolify / Docker en VPS (proyecto aislado, sin tocar configuración global)
   ├── AuthServer (0.25 CPU máx., no-root, config + secretos)
   ├── WorldServer (1 CPU máx., no-root, datos privados RO, logs)
   └── MySQL 8.0 dedicado (0.5 CPU máx., red interna, sin puerto público)
          └── volumen propio: auth, characters, world (y playerbots solo si se aprueba)
```

- **Red interna dedicada:** MySQL solo accesible por AuthServer/WorldServer; no se publica 3306, 7878 (SOAP) ni 3443 (RA).
- **Puertos públicos:** únicamente los estrictamente necesarios para el cliente. Coolify/Traefik está orientado a HTTP; la exposición de TCP crudo debe validarse con la versión instalada antes de asumirla. Cualquier regla de firewall o cambio de puertos requiere autorización.
- **Base de datos exclusiva:** contenedor MySQL 8.0 propio con volumen propio; prohibido reutilizar Odoo, Cal.com, PostgreSQL o cualquier BD existente.
- **Datos de cliente:** volumen privado montado en solo lectura; nunca en Git, GHCR ni backups públicos.
- **Secretos:** generados aleatoriamente, gestionados por Coolify o archivos privados; no en compose, logs ni docs.
- **Auto-deploy desactivado para producción:** actualización manual con digest fijado, backup previo y ventana de mantenimiento.
- **Backups independientes:** dump lógico consistente con verificación de restauración; copia fuera del VPS y cifrada; retención definida por el responsable.
- **Sin cambios globales:** no se toca la configuración global de Docker ni de Coolify; no se reinician contenedores ajenos; no se ejecutan `prune` ni limpiezas.

---

## 9. Presupuesto inicial de recursos

Los siguientes valores son **límites máximos tentativos de laboratorio**, no reservas ni una autorización de despliegue. El total de memoria debe caber en 4 GiB incluyendo overhead.

| Servicio | CPU máxima tentativa | Memoria máxima tentativa | Notas |
|---|---:|---:|---|
| WorldServer | 1.00 OCPU | 2.5 GiB (2560 MiB) | Es la carga más incierta; puede necesitar más y provocar OOM. Si ocurre, detener y replantear, no ampliar sin autorización |
| AuthServer | 0.25 OCPU | 256 MiB | Carga ligera esperada, no medida en este core |
| MySQL 8.0 dedicado | 0.50 OCPU | 1.0 GiB (1024 MiB) | Ajustar InnoDB y buffers tras medir; no tocar el MySQL de otros servicios |
| Margen de overhead | — | 256 MiB | Para overhead de contenedores y caché no contabilizada |
| **Total** | **1.75 OCPU** | **4.0 GiB** | Límites, no reservas. El VPS tiene 4 OCPU y 24 GB compartidos con aplicaciones reales |

- **CPU:** los límites no eliminan la contención: si las aplicaciones existentes ya consumen CPU, el nuevo stack competirá por ella. No se reservan núcleos.
- **Memoria:** los cgroup limits deben contener el OOM dentro del contenedor, pero el host sigue compartiendo memoria, page cache y presión de E/S. Antes de desplegar hay que medir el margen libre real; **no se debe asumir que 4 GiB adicionales son seguros**.
- **Disco:** los ~193 GB son capacidad total aproximada, no espacio libre verificado. Hay que medir `df`, uso de Docker/Coolify, tamaño de datos de cliente, BD y backups; reservar margen y definir alertas. No se ejecuta limpieza de imágenes/volúmenes existentes.
- **Red:** ancho de banda y latencia no se asignan por cgroup; se medirán en las pruebas de carga.
- **Playerbots:** no está incluido en este presupuesto de producción. Un número elevado de bots multiplica CPU, memoria y consultas; solo se contempla en un laboratorio aislado y con presupuesto propio aprobado.
- **100 jugadores:** este presupuesto no demuestra que se soporten; los criterios están en la sección 17.

---

## 10. Arquitectura MCP

Diseño completo en [`MCP_ARCHITECTURE.md`](MCP_ARCHITECTURE.md). Resumen:

- **Fase inicial (PC de desarrollo):** servidores MCP locales iniciados por OpenCode sobre stdio, sin escuchar en red y sin acceso directo a producción.
- **Fuentes de datos:** copia local saneada de la BD (sin hashes de cuentas, TOTP, emails ni sesiones), logs rotados y saneados, clon Git local y resultados de build/QA locales.
- **Módulos:** Database MCP, Quest MCP, Core MCP, Logs MCP, Git MCP y Testing MCP, cada uno con herramientas acotadas y permisos mínimos.
- **Solo lectura por defecto:** usuario de BD con solo `SELECT` sobre la copia; sin SQL arbitrario de escritura, sin DDL/DML, sin `INTO OUTFILE`/`LOAD_FILE`, con timeouts y límite de filas.
- **Cambios:** el Git MCP puede crear ramas/parches locales; no hace push, merge ni despliegue sin aprobación humana.
- **Sin root ni Docker socket:** ningún MCP recibe credenciales root, acceso al socket de Docker ni tokens de Coolify en la fase inicial.
- **Futuro acceso remoto:** solo tras revisión de seguridad y autorización; preferentemente mediante un gateway de solo lectura o instantáneas, no exponiendo MySQL del VPS.

---

## 11. Arquitectura de QA

Plan completo en [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md). Resumen:

- **Estados:** `Verificado`, `Parcialmente verificado`, `Roto`, `Pendiente de auditoría`. Una misión no probada no es una misión rota.
- **Capas:** compilación/estática → arranque y humo → integración de protocolo/login → funcionalidad (misiones, hechizos, combate, loot, mazmorras, eventos) → persistencia/reinicio → regresión → carga/soak → aceptación humana.
- **Evidencia de esta fase:** solo se verificó remotamente que el CI del core compila y ejecuta `--version` en Linux x64 y macOS arm64. No hay resultados funcionales propios.
- **Walkers y Playerbots:** se estudian como herramientas candidatas (especialmente `.botlife walk` y `.botlife qt` del fork `quietpatcher`), pero no están integrados, no se ejecutaron y no sustituyen una prueba con cliente/humano.
- **Datos de prueba:** BD desechable y aislada, cuentas y personajes de prueba, fixtures restaurables; nunca datos de producción ni archivos de cliente en GitHub.
- **Regla de oro:** ninguna afirmación de “funciona” sin comando, log, versión y resultado adjuntos.

---

## 12. Plan de pruebas

Resumen de la matriz; los casos detallados y sus criterios están en [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md).

| Área | Pruebas mínimas | Estado inicial |
|---|---|---|
| Build | Compilación ARM64, binarios AArch64, `--version`, imagen arm64 | Pendiente de auditoría (solo CI upstream x64/macOS verificado) |
| Arranque | AuthServer escucha; WorldServer inicia con BD limpia; apagado controlado | Pendiente de auditoría |
| Autenticación | Login válido/inválido, creación de cuenta de prueba, realmlist | Pendiente de auditoría |
| Mundo | Entrada, creación de personaje, spawn, movimiento | Pendiente de auditoría |
| NPC y misiones | Gossip, aceptar, completar, entregar, recompensas, cadenas y requisitos | Pendiente de auditoría |
| Hechizos/combate | Aprender, lanzar, recursos/cooldowns, daño, curación, muerte | Pendiente de auditoría |
| Loot/economía | Loot de criatura/objeto, ítems de misión, comercio/vendedor básico | Pendiente de auditoría |
| Mazmorras/eventos | Entrada, jefe, scripting, evento de mundo, respawn | Pendiente de auditoría |
| Persistencia | Logout/login, reinicio del servidor, integridad de personaje | Pendiente de auditoría |
| Regresión | Repetición de la matriz tras cada parche y comparación con baseline | Pendiente de auditoría |
| Carga | Rampa progresiva y soak; no confundir bots con jugadores reales | Pendiente de auditoría |

---

## 13. Riesgos técnicos

Registro completo, con probabilidad, impacto y mitigaciones, en [`RISK_REGISTER.md`](RISK_REGISTER.md). Principales:

1. **R-01:** compatibilidad ARM64 Linux no demostrada; primer build puede fallar por dependencias, flags o código.
2. **R-02:** `-march=native` puede generar una imagen que falle en la CPU del VPS; mitigación obligatoria `BUILD_DEPLOY=0`.
3. **R-03:** runner ARM64 estándar no disponible si el repositorio es privado.
4. **R-04:** conflicto de requisitos Boost (1.81 vs 1.85) y posibles incompatibilidades OpenSSL/MySQL.
5. **R-05:** base `world` ausente del repo y desactualizada respecto a las actualizaciones; riesgo de importación incorrecta o destructiva.
6. **R-06:** usar MySQL 8.4/9.x o MariaDB sin validar puede romper SQL o el cliente.
7. **R-07:** runner con 14 GB de disco y core grande; riesgo de quedarse sin espacio durante compilación.
8. **R-08:** fallos conocidos del core (p. ej. crash aleatorio en carga de pools reportado en #235, cierre en Windows #538) y bugs funcionales abiertos.
9. **R-18:** divergencia si se integran cambios de los forks sin PR/pruebas.
10. **R-19/R-20:** privilegios excesivos o inyección de prompts en MCP; cadena de suministro de Actions/GHCR.

---

## 14. Riesgos de rendimiento

- **WorldServer:** la carga de mapas, DBC, mallas de navegación, IA y actualizaciones de mapa consume CPU y memoria; no existe medición propia en ARM64. El límite de 1 OCPU es una hipótesis de laboratorio, no un SLO.
- **Memoria:** 2.5 GiB para WorldServer y 4 GiB totales pueden ser insuficientes; un OOM en el contenedor puede coincidir con presión en el host. El OOM killer del kernel no garantiza que solo muera nuestro contenedor si el host ya está bajo presión.
- **Contención con servicios de The Nexus:** Odoo, PostgreSQL, Cal.com y webs comparten 4 OCPU, 24 GB y disco. El riesgo no es solo que WoW vaya lento: es degradar servicios existentes por CPU, page cache, I/O o disco lleno.
- **Base de datos:** MySQL dedicado en el mismo host compite por I/O; el buffer pool y los checkpoints deben dimensionarse con mediciones. No se toca la configuración global de MySQL/Docker.
- **Playerbots:** un mundo con cientos de bots (como los mencionados en el README de `quietpatcher`) no es comparable con 100 jugadores humanos y consumiría mucho más CPU/BD. No se incluye en el presupuesto inicial.
- **Red y DDoS:** la exposición pública de puertos de juego puede atraer tráfico malicioso; no hay evidencia de protección DDoS del proveedor ni de configuración de rate limiting en este proyecto.
- **Criterio de parada:** cualquier degradación medible de los servicios existentes o cualquier OOM/crash no atribuible a una prueba controlada obliga a detener la prueba y volver atrás.

---

## 15. Seguridad

- **Aislamiento:** proyecto, red, volúmenes, BD y credenciales exclusivos para WoW. Cero reutilización de bases de datos o secretos de Odoo/Cal.com/PostgreSQL.
- **Superficie expuesta:** solo puertos de juego necesarios; MySQL, SOAP y consola remota nunca publicados. `SOAP.Enabled=1` aparece por defecto en `worldserver.conf.dist` aunque ligado a `127.0.0.1`; se propone desactivarlo o mantenerlo estrictamente interno con credenciales fuertes.
- **Credenciales:** eliminar `root/root`; usuarios de BD por servicio con privilegios mínimos; contraseñas aleatorias largas; rotación documentada; secretos fuera de Git, logs e imágenes.
- **Contenedores:** usuario no-root, `no-new-privileges`, capabilities reducidas, root filesystem de solo lectura cuando sea posible, límites de recursos, imágenes fijadas por digest y escaneo/SBOM antes de producción.
- **Cadena de suministro:** Actions fijadas por SHA, permisos mínimos (`contents: read`; `packages: write` solo en el job de publicación), sin secretos en PR de forks, environments con aprobación para releases estables.
- **Datos propietarios:** prohibido subir a GitHub/GHCR cualquier MPQ, DBC, mapa, malla, SQL world de Blizzard o volcado de BD con datos de juego. Los backups y datos de cliente son privados y cifrados.
- **Licencia:** GPL-2.0 exige cumplir obligaciones de fuente y avisos si se distribuyen binarios/imágenes; revisar antes de publicar GHCR. No es asesoramiento jurídico.
- **MCP e IA:** tratar contenido de BD/logs como datos no confiables (posible prompt injection); sin credenciales de producción, sin root, sin escritura, sin socket Docker ni API de Coolify en la fase inicial.
- **Backups:** cifrados, fuera del VPS, con restauración probada; no se considera backup un volumen Docker sin copia externa.
- **Sin cambios no autorizados:** no se modifica firewall, SSH, puertos, Docker global ni Coolify global en esta fase.

---

## 16. Plan de despliegue por fases

Cada fase termina con evidencia y aprobación humana. No se avanza si hay un error crítico abierto.

| Fase | Objetivo | Dónde | Puerta de salida | Estado actual |
|---|---|---|---|---|
| **0. Auditoría y diseño** | Documentar core, ARM64, Docker, Coolify, QA, MCP y riesgos | Local | Documentos revisados y decisiones aprobadas | **Completada (Fase 0)** |
| **1. Gobierno del repositorio** | Fork/repo, visibilidad, licencia, ramas, constitución, especificación SDD, flujo y ADR; política de secretos | GitHub/local | Repo creado con autorización; commit fijado; licencias conservadas; gobierno documentado | **Completada en esta entrega — pendiente de aprobación humana final** |
| **2. Build ARM64 en CI** | Implementar workflow y compilar core baseline en `ubuntu-24.04-arm` | GitHub Actions | Build + `--version` + `ldd` en verde; logs archivados | No iniciada |
| **3. Imagen ARM64** | Dockerfile de runtime, build nativo, smoke en contenedor, publicación privada en GHCR | GitHub Actions | Imagen `linux/arm64` verificada; sin datos propietarios; SBOM/provenance | No iniciada |
| **4. Laboratorio aislado** | BD MySQL 8.0 dedicada, importación reproducible, datos privados, QA funcional y de persistencia | Entorno de laboratorio fuera de producción; alternativa en VPS solo con autorización y preflight | QA mínimo aprobado; backup/restore probado; sin exposición pública | No iniciada |
| **5. Preflight VPS y despliegue interno** | Medir CPU/RAM/disco/red reales; desplegar stack Coolify aislado con acceso restringido | VPS (solo con autorización) | Servicios existentes sin degradación; límites funcionando; rollback probado | No iniciada |
| **6. Alpha cerrada** | Pruebas humanas y bots controlados; corregir fallos; monitorizar | VPS + clientes autorizados | Criterios funcionales y de estabilidad; incidencias críticas cerradas | No iniciada |
| **7. Capacidad y apertura** | Rampa de carga, soak y decisión sobre 100+ jugadores | VPS/laboratorio | Criterios de la sección 17 cumplidos y aprobación explícita | No iniciada |

---

## 17. Criterios para decidir si el VPS soporta 100 jugadores

**No se afirma que el VPS actual soporte 100 jugadores.** Los siguientes criterios son la propuesta para tomar esa decisión con evidencia; los umbrales numéricos son candidatos a aprobar antes de las pruebas.

### Prerrequisitos funcionales

1. Build ARM64 reproducible y trazable a un commit.
2. Suite de regresión funcional aprobada en el laboratorio, con resultados adjuntos.
3. Ausencia de crashes críticos conocidos que afecten a la carga objetivo; bugs abiertos clasificados y aceptados.
4. Persistencia verificada tras logout, reinicio controlado y restauración de backup.
5. Pruebas humanas de una muestra representativa de misiones, hechizos, combate, loot, mazmorra y evento; los bots/walkers no cuentan como prueba humana.

### Pruebas de capacidad

- Rampa progresiva con clientes de alta fidelidad (no solo bots): 10 → 25 → 50 → 75 → 100 jugadores concurrentes, con al menos una fase de 100 durante 60–120 minutos y una fase de margen si se desea headroom.
- Medir de forma simultánea: CPU y throttling por contenedor, RSS/pico de memoria, OOM, swap, PSI de CPU/memoria/I/O, latencia de disco, conexiones y latencia de MySQL, ancho de banda, desconexiones, errores en logs y tiempo de ciclo de actualización del mundo.
- Repetir con los picos de actividad previstos (ciudades, mazmorras, eventos) y con los servicios existentes en su carga habitual.

### Umbrales candidatos de aceptación

| Dimensión | Criterio candidato |
|---|---|
| Estabilidad | 0 crashes no planificados y 0 OOM durante la ventana de 100 jugadores; sin pérdida de progreso |
| Servicios existentes | Ninguna degradación atribuible: CPU/memoria/PSI y latencias de Odoo/Cal.com/webs dentro de la variación medida antes de la prueba; si empeoran, se detiene |
| CPU del stack WoW | Sin throttling sostenido que afecte al servicio; WorldServer dentro de su límite (1 OCPU) con margen operativo acordado; medir si el límite es el cuello de botella |
| Memoria | Sin OOM ni swap thrashing; margen libre en el host y en los contenedores |
| Actualización del mundo | Latencia de tick/actualización dentro del SLO que se fije con la línea base; sin picos sostenidos que rompan movimiento/combate |
| Base de datos | Sin deadlocks/errores recurrentes; latencia de consultas y locks dentro del SLO acordado |
| Red/cliente | Desconexiones y latencia comparables a la línea base; sin pérdida de paquetes atribuible al servidor |
| Disco | Proyección de crecimiento a 30 días dentro del margen libre; backups incluidos |
| Funcionalidad | Muestras de misiones, combate, loot y mazmorra siguen pasando durante la carga |

Si cualquiera de los criterios de estabilidad, servicios existentes o integridad de datos falla, **no se declara soporte para 100 jugadores**. Las alternativas (optimización, separar la BD a otro host, hardware dedicado) requieren nueva evaluación y autorización; no se amplían recursos del VPS por iniciativa propia.

---

## Anexo A — Evidencia consultada y separación verificado/hipótesis

### Verificado durante la auditoría

- Directorio local vacío y sin repositorio Git; no se descargó el core.
- Repositorios, ramas, HEADs, licencias, releases/tags y workflows indicados en la sección 2.
- Workflows inspeccionados: el core principal no tiene `ubuntu-24.04-arm`; sí tiene `macos-15` (macOS arm64) y Ubuntu x64.
- Runs de `master` del core principal: GCC, Clang y macOS arm64 en `success` el 2026-12-19.
- Requisitos y opciones declarados en README, `AGENTS.md`, `CMakeLists.txt` y `cmake/options.cmake`.
- `BUILD_DEPLOY=1` añade `-march=native`; `BUILD_DEPLOY=0` evita esa bandera.
- `sql/base` solo contiene `auth.sql` y `characters.sql`; hay actualizaciones incrementales en `sql/updates`.
- `worldserver.conf.dist` trae `SOAP.Enabled=1` ligado a `127.0.0.1`, `Ra.Enable=0`, `WorldServerPort=8085`; `authserver.conf.dist` usa puerto 3724.
- Documentación oficial de GitHub: runners ARM64 estándar `ubuntu-24.04-arm` para repositorios públicos, con 4 vCPU/16 GB/14 GB según la referencia; el changelog indica que los estándar ARM64 no funcionan en privados.
- README de los forks con sus afirmaciones, marcadas como no verificadas.

### Hipótesis / pendiente de validación

- Que el core compile en Ubuntu 24.04 ARM64 con GCC 13 y las dependencias del sistema.
- Que Boost del sistema satisfaga el requisito real y que OpenSSL 3.0.x/MySQL 8.0.x sean compatibles sin cambios.
- Que la imagen de runtime contenga todas las bibliotecas necesarias y arranque los servidores.
- Que el core tenga un rendimiento aceptable en Ampere Altra con 1 OCPU y 2.5 GiB.
- Que los 4 GiB totales sean suficientes y no afecten al host.
- Que las herramientas de walkers/Playerbots sean integrables y estables en nuestro entorno.
- Cualquier cifra de jugadores concurrentes, misiones passing o mazmorras completadas.

---

## Anexo B — Control de cambios de esta entrega

| Campo | Detalle |
|---|---|
| Objetivo | Completar la auditoría técnica de Fase 1 y preparar los documentos de diseño sin tocar infraestructura |
| Archivos creados | `docs/WOW_MOP_548_TECHNICAL_PLAN.md`, `docs/ARM64_BUILD_PLAN.md`, `docs/COOLIFY_DEPLOYMENT_PLAN.md`, `docs/MCP_ARCHITECTURE.md`, `docs/QA_AND_REGRESSION_PLAN.md`, `docs/RISK_REGISTER.md` |
| Justificación | Entregables obligatorios de la Fase 1; el directorio local estaba vacío y se confirmó su uso como destino |
| Riesgos | Ninguno sobre producción; riesgo de que los documentos se interpreten como autorización de despliegue. Se marca explícitamente “borrador / no ejecutado” |
| Validación | Revisión de contenido y enlaces internos; no existe suite de tests del proyecto ni código que ejecutar. No se compiló ni se ejecutaron pruebas funcionales |
| Resultado | Documentación lista para revisión humana y decisión de siguiente fase |

## Anexo C — Decisiones que requieren aprobación

> **Actualización Fase 1 (2026-12-19):** ya fueron aprobadas la selección del core y el commit `dd2b603fc27591e00762fb1fd1229c0776a068f3`, el repositorio `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` público y con relación de fork, y el paquete futuro GHCR privado como política. Las decisiones de despliegue, presupuesto, importación de BD, MCP y umbrales de capacidad siguen pendientes en sus fases. Las decisiones vigentes se documentan en [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md), [`PROJECT_SPEC.md`](PROJECT_SPEC.md) y [`adr/`](adr/).

1. Confirmar el core principal y el commit inicial `dd2b603fc27591e00762fb1fd1229c0776a068f3`.
2. Decidir repositorio/fork, propietario, nombre y visibilidad (público o privado).
3. Confirmar runner ARM64 y, si el repo es privado, aceptar el coste de runners mayores o una alternativa fuera del VPS.
4. Autorizar la creación de la imagen Docker y su publicación privada en GHCR.
5. Aprobar la política de etiquetas y la prohibición de `latest` automático.
6. Aprobar la arquitectura Coolify, el presupuesto de 4 GiB como límite de laboratorio y los criterios de parada.
7. Autorizar en una fase posterior la importación de la BD world base desde el release upstream y el procedimiento de backups.
8. Aprobar la arquitectura MCP inicial local y la política de solo lectura/sin secretos.
9. Aprobar los umbrales de QA y de capacidad para 100 jugadores.

**Siguiente fase propuesta (no ejecutada):** Fase 1 — gobierno del repositorio y creación de la especificación SDD aprobada; después, Fase 2 — implementar el workflow ARM64 y obtener el primer build nativo. No se tocará el VPS hasta superar las fases 2–4 y contar con autorización expresa para el preflight de la Fase 5.
