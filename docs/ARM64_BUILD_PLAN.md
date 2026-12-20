# Plan de compilación ARM64 — WoW MoP 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Diseño de Fase 0 con decisiones aceptadas (ADR-002/003/004) — no implementado y no ejecutado** |
| Fecha | 2026-12-19 |
| Objetivo | Compilar el core en Linux ARM64 nativo con GitHub Actions, verificar los binarios y construir una imagen Docker ARM64 publicable en GHCR privado |
| Fuera de alcance | Compilar en el VPS, desplegar el servidor, descargar datos de cliente, publicar una imagen estable sin QA |
| Gobierno | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) · [`PROJECT_SPEC.md`](PROJECT_SPEC.md) · [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) · [ADR-002](adr/ADR-002-compatibilidad-arm64.md), [ADR-003](adr/ADR-003-compilacion-github-actions.md), [ADR-004](adr/ADR-004-imagenes-docker-ghcr-privado.md) |
| Referencia | [`WOW_MOP_548_TECHNICAL_PLAN.md`](WOW_MOP_548_TECHNICAL_PLAN.md) · [`COOLIFY_DEPLOYMENT_PLAN.md`](COOLIFY_DEPLOYMENT_PLAN.md) · [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md) · [`RISK_REGISTER.md`](RISK_REGISTER.md) |

> Ningún workflow, `Dockerfile` o script descrito aquí existe todavía en el proyecto. Los fragmentos son borradores para revisión y no se han ejecutado. La Fase 1 prohíbe crear workflows de build, `Dockerfile` o imágenes; este plan se implementará en las Fases 2 y 3. El fork `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` ya existe y el commit base está fijado.

---

## 1. Punto de partida verificado

| Hecho | Evidencia | Implicación |
|---|---|---|
| El core declara AArch64 | README del repositorio principal | Declaración, no prueba |
| CI upstream Linux x64 funciona | Workflows `linux_gcc.yml` y `linux_clang.yml`; runs `50473927321` y `50473927335` en `success` el 2026-12-19 | Hay una base de compilación conocida en x64 |
| CI upstream macOS arm64 funciona | Workflow `macos-arm-build.yml`; run `50473927319` en `success` el 2026-12-19 | Señal positiva de ARM64, pero es macOS, no Linux/glibc ni Docker |
| No hay CI Linux ARM64 | Workflows inspeccionados | La primera compilación ARM64 Linux está pendiente |
| No hay `Dockerfile` observado | Árbol del repositorio principal | La imagen debe diseñarse e implementarse desde cero |
| `BUILD_DEPLOY=1` usa `-march=native` | `cmake/compiler/gcc/settings.cmake` | Riesgo de instrucciones incompatibles con la CPU del VPS |
| Runner ARM64 oficial | Documentación de GitHub consultada: `ubuntu-24.04-arm`, 4 vCPU, 16 GB RAM, 14 GB SSD | Adecuado como primera opción para repositorio público |
| Disponibilidad del runner | El changelog oficial indica que los runners ARM64 estándar son para repositorios públicos | Un repo privado exige runners mayores de pago u otra alternativa fuera del VPS |

El core está fijado para esta auditoría en `Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8`, rama `master`, commit `dd2b603fc27591e00762fb1fd1229c0776a068f3`.

---

## 2. Decisiones de diseño

### 2.1 Runner y estrategia

- **Runner primario:** `ubuntu-24.04-arm`.
- **Compilación nativa:** no usar QEMU ni emulación para el build; Docker solo empaqueta binarios ya compilados en ARM64.
- **Repositorio público:** permite runner estándar ARM64. Antes de publicar hay que comprobar que no haya datos propietarios, secretos ni historial indebido.
- **Repositorio privado:** el label estándar `ubuntu-24.04-arm` no está disponible según la documentación consultada. Opciones a decidir: runner ARM64 mayor de pago, runner self-hosted fuera del VPS o no ejecutar el pipeline ARM64 hasta resolverlo. **No usar el VPS productivo como runner.**
- **Sin builds automáticos en PR desde forks con secretos:** los PR solo compilan; nunca publican.
- **Una responsabilidad por job:** compilar, verificar, empaquetar y publicar son jobs separados con dependencias explícitas.

### 2.2 Herramientas y versiones objetivo

| Herramienta | Objetivo | Comprobación previa |
|---|---|---|
| Sistema | Ubuntu 24.04 ARM64 | `uname -m` = `aarch64`; `/etc/os-release` |
| GCC | `g++-13` / `gcc-13` | `g++-13 --version` |
| CMake | ≥ 3.27.2 según README | `cmake --version` |
| Generador | Unix Makefiles o Ninja; para el primer build se prefiere el mismo camino que el CI upstream (Makefiles) | Registrar elección |
| OpenSSL | Serie 3.0.x de Ubuntu 24.04; evitar 3.2.0 | `openssl version`, `pkg-config --modversion openssl` si existe |
| Boost | Sistema o ≥ 1.85 si es necesario; resolver discrepancia README/AGENTS | Registrar `libboost-all-dev` y versión de headers/bibliotecas |
| MySQL client | `libmysqlclient-dev` / `mysql_config` | `mysql_config --version`, `ldd` |
| Otras libs | `libreadline-dev`, `libbz2-dev`, `zlib1g-dev` | `dpkg -s` o `dpkg -l` |
| Docker | Docker + Buildx nativo del runner ARM64 | `docker version`, `docker buildx version` |

La instalación de dependencias se hará con paquetes oficiales de Ubuntu y se registrará su versión. Si Boost del sistema no satisface el build, se instalará Boost ≥ 1.85 desde una fuente reproducible (por ejemplo, paquete oficial o build cacheado) sin sustituir silenciosamente bibliotecas del sistema.

### 2.3 Opciones de CMake

Opciones verificadas en `cmake/options.cmake`:

- `SERVERS=ON`
- `SCRIPTS=ON`
- `TOOLS=OFF` (línea base)
- `ELUNA=OFF` (línea base)
- `PLAYERBOTS=OFF` (línea base)
- `USE_MODULES=ON`
- `AUTH_SERVER=ON`
- `BUILD_DEPLOY=OFF` **obligatorio** para evitar `-march=native`
- `USE_COREPCH` / `USE_SCRIPTPCH`: activadas por defecto; desactivar solo si el runner se queda sin memoria o disco
- `WITH_COREDEBUG=OFF`, `WITH_WARNINGS=OFF` para el build de release
- `CMAKE_BUILD_TYPE=Release`
- `CMAKE_INSTALL_PREFIX` a un directorio temporal del runner (no instalar en `/server/wow/horizon` por defecto)

Banderas explícitas para conservar el comportamiento de compilación del upstream sin optimizaciones nativas:

```text
-DCMAKE_C_FLAGS="-fno-strict-aliasing"
-DCMAKE_CXX_FLAGS="-fno-strict-aliasing"
```

No usar `-march=native` ni `-mtune=native` en la imagen publicada. Si en el futuro se necesita optimización específica, se hará una variante separada, identificada y probada en la CPU objetivo.

### 2.4 Líneas de build

| Línea | Opciones | Uso | Publicación |
|---|---|---|---|
| `core-baseline` | `SCRIPTS=ON`, `TOOLS=OFF`, `ELUNA=OFF`, `PLAYERBOTS=OFF`, `BUILD_DEPLOY=OFF` | Candidata a estable | Solo tras QA y aprobación |
| `core-tools` | Igual + `TOOLS=ON` | Extracción/assembler de mapas | Manual; no estable |
| `core-eluna` | `ELUNA=ON`, `PLAYERBOTS=OFF` | Validar scripting Lua | Manual/pre-release |
| `core-playerbots` | `PLAYERBOTS=ON`, `ELUNA=OFF` | Laboratorio de bots | Pre-release; nunca estable automática |

Motivo de separar `ELUNA` y `PLAYERBOTS`: el `AGENTS.md` del core recomienda encarecidamente desactivar Eluna cuando Playerbots está activo. No se mezclan ambas variables en el mismo job inicial.

---

## 3. Pipeline propuesto

```text
push / PR / workflow_dispatch
          │
          ▼
   ┌─────────────┐
   │  preflight  │  checkout por SHA, versiones, espacio, archivos prohibidos
   └──────┬──────┘
          ▼
   ┌─────────────┐
   │ build-core  │  CMake + build nativo + install a prefijo temporal
   └──────┬──────┘
          ▼
   ┌─────────────┐
   │ verify-elf  │  ELF AArch64, ldd limpio, --version, checksums
   └──────┬──────┘
          ▼
   ┌─────────────┐
   │ docker-img  │  buildx linux/arm64 nativo + smoke en contenedor
   └──────┬──────┘
          ▼
   ┌─────────────┐
   │ publish     │  solo rama/tag autorizado; GHCR por digest; environment
   └─────────────┘
```

### 3.1 `preflight`

1. `actions/checkout` fijado por SHA de acción y con `persist-credentials: false`.
2. Registrar commit, rama, fecha UTC y `runner.name`/arquitectura.
3. Ejecutar comprobaciones informativas: `uname -a`, `openssl version`, `cmake --version`, `g++-13 --version`, `mysql_config --version`, `docker buildx version`, `df -h`, `free -h`.
4. Comprobar que no existen rutas prohibidas (`*.mpq`, `*.dbc`, `Data/`, `sql/base/world*.sql` propios, etc.) en el contexto que se va a empaquetar.
5. No imprimir variables de entorno ni secretos.

### 3.2 Instalación de dependencias (borrador)

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  g++-13 gcc-13 cmake make \
  libboost-all-dev libssl-dev libmysqlclient-dev \
  libreadline-dev libbz2-dev zlib1g-dev
```

Ajustar la lista según lo que ya incluya la imagen oficial del runner y según el resultado del preflight. No instalar herramientas de cliente WoW, datos de juego ni paquetes de bases de datos de otros servicios.

### 3.3 Configuración y compilación (borrador)

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$RUNNER_TEMP/wow-install" \
  -DBUILD_DEPLOY=0 \
  -DSCRIPTS=1 -DTOOLS=0 -DELUNA=0 -DPLAYERBOTS=0 \
  -DUSE_MODULES=1 -DAUTH_SERVER=1 \
  -DUSE_COREPCH=1 -DUSE_SCRIPTPCH=1 \
  -DWITH_COREDEBUG=0 -DWITH_WARNINGS=0 \
  -DCMAKE_C_FLAGS="-fno-strict-aliasing" \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing"

cmake --build build --parallel 2
cmake --install build
```

Notas:

- Empezar con `--parallel 2` en un runner de 16 GB; subir solo tras medir memoria pico. El core con PCH y scripts puede consumir mucha memoria y disco.
- Guardar la salida completa de configuración y compilación como artifact aunque el job falle.
- Si se agota el disco de 14 GB, primero medir qué ocupa (fuentes, objetos, PCH, instalación). Alternativas: desactivar PCH, compilar una sola línea, usar un runner mayor de pago o separar compilación/empaquetado. No recurrir al VPS.
- No usar `ccache` en la primera iteración; si se añade después, separar cachés por rama/PR para evitar envenenamiento de caché.

### 3.4 Verificación de binarios (borrador)

```bash
file "$RUNNER_TEMP/wow-install/bin/authserver"
file "$RUNNER_TEMP/wow-install/bin/worldserver"
# Debe indicar: ELF 64-bit LSB ... ARM aarch64

# Ninguna biblioteca compartida debe faltar
ldd "$RUNNER_TEMP/wow-install/bin/authserver"
ldd "$RUNNER_TEMP/wow-install/bin/worldserver"

"$RUNNER_TEMP/wow-install/bin/authserver" --version
"$RUNNER_TEMP/wow-install/bin/worldserver" --version

sha256sum "$RUNNER_TEMP/wow-install/bin/authserver" \
          "$RUNNER_TEMP/wow-install/bin/worldserver" > SHA256SUMS
```

Puertas:

- `cmake` y la compilación terminan con código 0.
- Ambos ejecutables son ELF AArch64.
- `ldd` no muestra `not found`.
- Ambos `--version` terminan con código 0.
- Se publican logs, versiones de dependencias, `SHA256SUMS` y arquitectura del runner como artifacts de 30 días (propuesta).

`--version` no inicia el servidor ni valida la base de datos; es solo un smoke de enlace y ejecución.

### 3.5 Imagen Docker ARM64

1. El job de imagen descarga el artifact de binarios (no necesita el código fuente completo en el contexto de Docker).
2. Construye de forma nativa con Buildx para `linux/arm64`; no usar `--platform` con emulación.
3. Ejecuta smoke dentro de la imagen:

```bash
docker run --rm --entrypoint /opt/wow/bin/authserver <image> --version
docker run --rm --entrypoint /opt/wow/bin/worldserver <image> --version
docker image inspect --format '{{.Architecture}}' <image>   # arm64
```

4. Verifica que la imagen no contiene MPQ, DBC, mapas, SQL de mundo, `.git`, credenciales ni secretos.
5. Registra tamaño, digest y SBOM/provenance.
6. Solo si todas las puertas pasan y el disparador lo permite, publica en GHCR.

El `Dockerfile` detallado se implementará en la Fase 3; el diseño está en la sección 5.

---

## 4. Workflow de GitHub Actions — borrador conceptual

> No crear este archivo todavía. El borrador usa marcadores `<...>` para decisiones pendientes (propietario, nombres, SHA de acciones y environment).

```yaml
name: arm64-build

on:
  pull_request:
  push:
    branches: [main]        # rama protegida que se decida
    tags: ['v*']
  workflow_dispatch:
    inputs:
      lane:
        type: choice
        options: [core-baseline, core-tools, core-eluna, core-playerbots]
        default: core-baseline
      publish:
        type: boolean
        default: false

permissions:
  contents: read

concurrency:
  group: arm64-${{ github.ref }}-${{ github.event_name }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  build:
    runs-on: ubuntu-24.04-arm
    timeout-minutes: 240
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<sha> # fijar por commit
        with:
          persist-credentials: false
      - name: Preflight
        run: |
          uname -a
          g++-13 --version
          cmake --version
          openssl version
          df -h
      - name: Dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends \
            g++-13 gcc-13 cmake make libboost-all-dev \
            libssl-dev libmysqlclient-dev libreadline-dev \
            libbz2-dev zlib1g-dev
      - name: Configure, build and verify
        run: |
          # cmake / build / install / file / ldd / --version
      - name: Upload build evidence
        if: always()
        uses: actions/upload-artifact@<sha>
        with:
          name: build-evidence-${{ github.sha }}
          path: |
            build-logs/
            SHA256SUMS
          retention-days: 30

  image:
    needs: build
    runs-on: ubuntu-24.04-arm
    permissions:
      contents: read
      packages: write
    # environment: release solo en el job de publicación estable
    steps:
      - uses: actions/checkout@<sha>
      - name: Download binaries
        uses: actions/download-artifact@<sha>
      - name: Build and smoke linux/arm64
        run: |
          # docker buildx build --platform linux/arm64 --load ...
          # smoke --version y comprobación de arquitectura
      # Publicación condicionada a rama/tag/dispatch y puertas superadas
```

### 4.1 Reglas de publicación

- **PR:** solo compila y verifica; no inicia sesión en GHCR ni publica.
- **Push a rama de integración:** puede publicar `:sha-<full>` y `:edge` si todas las puertas pasan.
- **Tag de pre-release:** publica `vX.Y.Z-rc.N`; debe quedar claro que no es estable.
- **Tag estable:** requiere environment protegido con revisores, QA funcional aprobada, backup verificado y aprobación humana.
- **`latest`:** no se publica automáticamente. Si se decide usar, será una acción manual documentada.
- **Inmutabilidad:** las etiquetas publicadas no se reescriben; para corregir se publica un digest/versión nuevo.

### 4.2 Permisos y seguridad del workflow

- `permissions` mínimos a nivel de workflow (`contents: read`); `packages: write` solo en el job de publicación.
- Todas las acciones de terceros y las oficiales fijadas por SHA de commit, no por tag móvil.
- No usar `pull_request_target` para ejecutar código no confiable.
- No exponer secretos a PR de forks.
- `GITHUB_TOKEN` es suficiente para GHCR; no crear PAT de larga duración salvo necesidad justificada.
- No imprimir `env`, tokens ni contenido de configuraciones con contraseñas.
- La caché de build, si se añade, debe estar aislada por rama y no reutilizarse entre PR no confiables y releases.
- Los artifacts no pueden contener datos de cliente ni secretos.

### 4.3 Evidencia y retención

- Logs de configure/build y errores: subir siempre (`if: always()`), retención propuesta de 30 días.
- Binarios temporales entre jobs: retención corta (7–14 días).
- `SHA256SUMS`, manifiesto de versiones y digest de imagen: conservar con la release.
- En releases estables, conservar además SBOM, provenance, logs de QA y commit exacto.

---

## 5. Diseño de la imagen Docker

### 5.1 Enfoque

- **Una imagen, dos servicios:** incluye `authserver` y `worldserver`; el compose de Coolify ejecuta un binario por contenedor.
- **Multi-stage lógico fuera de Docker:** la compilación ocurre en el job de build; la imagen solo copia binarios instalados y bibliotecas de runtime.
- **Base:** `ubuntu:24.04` ARM64 fijada por digest. No usar `latest`.
- **Usuario:** `wow` no-root con UID/GID fijos; sin shell de login si no es necesaria.
- **Root filesystem:** de solo lectura cuando la aplicación lo permita; directorios escribibles limitados a logs/tmp/runtime.
- **Tini o init mínimo:** evaluar `--init` de Docker o `tini` para señales y zombies; no asumir que el core hace shutdown limpio hasta probarlo.

### 5.2 Esquema orientativo de `Dockerfile` (no creado)

```dockerfile
# BORRADOR — los paquetes de runtime se ajustan tras revisar `ldd` del primer build
FROM ubuntu:24.04@sha256:<digest-verificado>

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates tini libstdc++6 \
      libssl3t64 libboost-filesystem1.83.0 libboost-program-options1.83.0 \
      libboost-iostreams1.83.0 libboost-regex1.83.0 libboost-locale1.83.0 \
      libmysqlclient21 libreadline8t64 libbz2-1.0 zlib1g libc-bin \
 && rm -rf /var/lib/apt/lists/* \
 && groupadd --gid 10001 wow \
 && useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin wow

WORKDIR /opt/wow
COPY --chown=root:root bin/ /opt/wow/bin/
COPY --chown=root:root etc/ /opt/wow/etc/

RUN install -d -o wow -g wow /var/lib/wow/logs /var/run/wow
USER wow:10001
STOPSIGNAL SIGTERM
# El entrypoint/healthcheck se definen por servicio en el compose.
```

**Advertencia:** los nombres exactos de paquetes de runtime (`libssl3t64`, `libmysqlclient21`, versiones de Boost, etc.) son **hipótesis** y deben derivarse del `ldd` del binario compilado en Ubuntu 24.04 ARM64. No copiar el borrador sin verificarlos.

### 5.3 Estructura de directorios y volúmenes

| Ruta | Contenido | Modo |
|---|---|---|
| `/opt/wow/bin` | `authserver`, `worldserver` | Solo lectura, root |
| `/opt/wow/etc` | Plantillas/configuraciones no secretas; configuración final generada al arrancar | Solo lectura, root |
| `/opt/wow/data` | DBC, mapas, vmaps, mmaps (datos privados del cliente) | Solo lectura, montado desde volumen privado |
| `/var/lib/wow/logs` | Logs de AuthServer/WorldServer | Lectura/escritura, usuario `wow` |
| `/tmp` | Archivos temporales | `tmpfs`, no persistente |
| `/var/lib/wow/runtime` | PIDs/sockets si fueran necesarios | `tmpfs` o volumen pequeño |

No incluir datos de cliente en `COPY`. El servidor debe configurarse con rutas absolutas (`DataDir`, `LogsDir`) para no depender del `WORKDIR`.

### 5.4 Señales, salud y apagado

- `authserver`: comprobar proceso/puerto 3724 internamente; el healthcheck HTTP no aplica.
- `worldserver`: el arranque completo puede tardar; usar `start_period` amplio y comprobar proceso/puerto 8085, no un simple `curl`.
- Evaluar si el core atiende `SIGTERM` de forma limpia; si no, documentar el riesgo para la persistencia de personajes y usar el mecanismo de parada que se valide (sin asumir `SIGKILL` como normal).
- `SOAP` y `RA` desactivados por defecto en el compose; `Console.Enable` según necesidad operativa, nunca expuesto por red.
- No ejecutar múltiples réplicas de WorldServer contra la misma BD/volumen: no está soportado por el diseño del core.

---

## 6. Riesgos específicos del build

| Riesgo | Mitigación | Criterio de parada |
|---|---|---|
| `-march=native` genera imagen incompatible con Ampere Altra | `BUILD_DEPLOY=0` y revisar flags con `-v`/CMake cache | Cualquier `-march=native` en flags de release |
| Boost/OpenSSL/MySQL no cumplen requisitos | Registrar versiones; fallback documentado a Boost ≥ 1.85; usar OpenSSL 3.0.x y cliente MySQL 8.0 | Fallo de configure/enlace no resuelto |
| Disco de 14 GB insuficiente | Medir `df` antes/después; desactivar PCH; una línea por job; runner mayor si se aprueba | Disco lleno o builds inestables |
| Memoria de 16 GB insuficiente con `-j4` | Empezar con `-j2`; medir pico; ajustar | OOM del runner |
| Runner ARM64 no disponible en repo privado | Decidir visibilidad o runner mayor antes de implementar | No existe runner válido |
| Caché envenenada | Sin ccache inicial; si se añade, aislar por rama/PR | Caché compartida con PR no confiables |
| Código o datos propietarios en la imagen | Lista de comprobación de contexto; `.dockerignore`; revisión de capas | Cualquier archivo prohibido detectado |
| Workflow con permisos excesivos | Permisos mínimos, actions fijadas por SHA, sin secretos en PR | Hallazgo de seguridad abierto |
| Falsa confianza por `--version` | No declarar compatibilidad funcional hasta QA de arranque/login | Sin evidencia de runtime |

---

## 7. Lista de comprobación para la primera compilación (futura)

### Antes de ejecutar

- [ ] Repositorio creado y visibilidad decidida.
- [ ] Workflow revisado y aprobado.
- [ ] Commit fijado y verificado.
- [ ] Permisos de GHCR y nombre de imagen confirmados (visibilidad privada inicial).
- [ ] Environment de release con revisores, si se va a publicar.
- [ ] Confirmado que no hay archivos de cliente en el repo.

### Durante/después del primer build

- [ ] `uname -m` = `aarch64`.
- [ ] Versiones de GCC, CMake, Boost, OpenSSL y MySQL client registradas.
- [ ] Configuración CMake sin `-march=native`.
- [ ] Compilación completada y logs archivados.
- [ ] `file` confirma `ELF 64-bit ... ARM aarch64`.
- [ ] `ldd` sin bibliotecas faltantes.
- [ ] `authserver --version` y `worldserver --version` con código 0.
- [ ] Imagen `linux/arm64` construida y smoke ejecutado dentro del contenedor.
- [ ] Imagen sin datos propietarios, secretos ni `.git`.
- [ ] Resultado documentado y decisión de pasar a la Fase 4 (laboratorio) tomada.

---

## 8. Estado de ejecución

- **Compilación realizada:** no.
- **Workflow creado:** no.
- **Imagen construida:** no.
- **Publicación en GHCR:** no.
- **VPS utilizado:** no.

La siguiente acción posible, una vez aprobada, es crear el workflow y ejecutar la primera compilación en un runner `ubuntu-24.04-arm`, sin publicar imagen estable y sin tocar el VPS.
