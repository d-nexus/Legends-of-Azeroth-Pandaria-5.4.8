# Flujo de desarrollo y calidad — WoW MoP 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Vigente — Fase 1** |
| Fecha | 2026-12-19 |
| Base normativa | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) |
| Especificación | [`PROJECT_SPEC.md`](PROJECT_SPEC.md) |
| Repositorio | `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` |

Este documento define cómo se planifica, implementa, revisa, prueba y aprueba cualquier cambio. Se aplica tanto a personas como a agentes de IA. Ninguna urgencia justifica saltarse la aprobación humana ni las puertas de calidad.

---

## 1. Roles y secuencia obligatoria

Los roles se ejecutan en este orden. Un mismo agente o persona puede cubrir varios roles en tareas pequeñas solo si no revisa ni aprueba su propio trabajo; los cambios críticos requieren separación efectiva de Implementer, Reviewer e Implementer Critical.

| Orden | Rol | Responsabilidad | No puede |
|---:|---|---|---|
| 1 | **Coordinator** | Recibe la petición, verifica alcance, dependencias, riesgos y estado del repositorio; asigna tarea y archivos; verifica que no exista trabajo paralelo sobre los mismos archivos | Aprobar cambios técnicos sin revisión |
| 2 | **Planner** | Investiga, redacta especificación/plan/tareas, define criterios de aceptación y pruebas; identifica ADR afectados | Modificar código o infraestructura |
| 3 | **Implementer** | Implementa exactamente el plan aprobado en la rama asignada, con pruebas primero cuando aplique; registra archivos y resultados | Ampliar alcance, tocar producción, aprobar su PR |
| 4 | **Reviewer** | Revisa la especificación como QA y el diff como código; comprueba licencia, seguridad, rendimiento, pruebas y documentación; emite observaciones | Modificar el código revisado sin devolverlo al Implementer |
| 5 | **Implementer Critical** | Corrige hallazgos críticos o implementa cambios marcados `[crítica]`: autenticación, persistencia, economía, migraciones SQL, seguridad, ARM64, despliegue | Omitir pruebas ni aprobar su propio cambio |
| 6 | **Tester** | Ejecuta validaciones en entorno autorizado, archiva evidencia y clasifica resultados con la taxonomía de QA | Declarar verificado sin evidencia |
| 7 | **Aprobación humana** | Responsable del proyecto revisa el paquete completo y aprueba, rechaza o pide cambios | Delegar la aprobación final en un agente |

### Regla de exclusión de escritura simultánea

- Antes de empezar, el Coordinator asigna la lista de archivos o directorios que puede tocar la tarea.
- Mientras una tarea está en `IN_PROGRESS`, ningún otro rol modifica esos archivos.
- Si dos tareas necesitan el mismo archivo, se ejecutan en secuencia o se dividen por archivo/rama.
- El Reviewer no edita el código que revisa; devuelve observaciones al Implementer.
- Las herramientas MCP o agentes de análisis trabajan en solo lectura salvo la rama/parche local asignado.

### Flujo secuencial

```text
Petición
  → Coordinator (alcance, dependencias, archivos, riesgos)
  → Planner (spec/plan/tareas + criterios + pruebas)
  → [Aclaración humana si falta una decisión]
  → Implementer (rama propia, tests primero, implementación)
  → Reviewer (revisión de spec y diff)
      ├─ cambios menores → Implementer
      ├─ hallazgos críticos o tarea [crítica] → Implementer Critical
      └─ aprobado → Tester
  → Tester (evidencia, clasificación QA)
  → Aprobación humana
  → Merge / release según política de ramas
```

Si el plan es incorrecto o imposible, el Implementer se detiene y lo comunica; no improvisa un cambio de alcance.

---

## 2. Registro obligatorio de cada tarea

Toda tarea debe tener una ficha verificable. No se considera terminada hasta completar todos los campos.

| Campo | Contenido mínimo |
|---|---|
| **Identificador** | `T-NNN` (y `RF-*`/`QA-*` relacionados) |
| **Descripción** | Qué se quiere conseguir, en una o dos frases |
| **Objetivo** | Resultado esperado y justificación |
| **Archivos afectados** | Lista exacta de archivos o directorios; declarar “ninguno” si es solo análisis |
| **Riesgos** | Riesgos nuevos o existentes afectados (`R-NN`) y mitigación |
| **Dependencias** | Tareas, ADR, decisiones, servicios o datos necesarios |
| **Criterios de aceptación** | Condiciones medibles y verificables |
| **Pruebas** | Pruebas específicas, de regresión y evidencia esperada |
| **Resultado** | Qué se hizo realmente, estado QA y desviaciones |
| **Aprobación** | Revisor, tester, aprobador humano y fecha UTC |

Plantilla breve:

```markdown
### T-NNN — Título
- **Estado:** PLANNED | IN_PROGRESS | BLOCKED | DONE
- **Rol actual:**
- **Descripción / objetivo:**
- **Archivos afectados:**
- **Riesgos:**
- **Dependencias:**
- **Criterios de aceptación:**
- **Pruebas requeridas:**
- **Resultado y evidencia:**
- **Aprobación humana:**
```

---

## 3. Ramas y sincronización con upstream

### 3.1 Ramas permanentes

| Rama | Propósito | Reglas |
|---|---|---|
| `master` | Base estable del core y espejo de upstream mientras no haya release propia | Sin commits directos no aprobados, sin force-push, sin reescritura de historia |
| `develop` | Integración de cambios propios aprobados y documentación de gobierno | Base de PR de trabajo; sin commits directos no aprobados |

### 3.2 Ramas de trabajo

| Patrón | Uso | Base | Integración |
|---|---|---|---|
| `feature/<id>-<slug>` | Funcionalidad nueva | `develop` | PR a `develop` |
| `fix/<id>-<slug>` | Corrección de bug | `develop` | PR a `develop` |
| `qa/<id>-<slug>` | Pruebas, fixtures y harness | `develop` | PR a `develop` |
| `release/<version>` | Preparación de release | `develop` | PR a `master` + tag |
| `chore/sync-upstream-YYYYMMDD` | Sincronización con upstream | `develop` | PR a `develop`; `master` se actualiza con upstream según política |

- Nombres en minúsculas, ASCII, sin espacios; una rama por tarea.
- Ramas cortas; se eliminan tras el merge (la remota solo si está integrada).
- No se hace force-push a `master`, `develop`, `release/*` ni ramas compartidas.
- El historial de upstream no se modifica. Los commits propios se integran con squash en `develop`; las releases y sincronizaciones upstream usan merge commit para conservar ascendencia.

### 3.3 Sincronización con upstream

1. `git fetch upstream --tags`.
2. Comprobar `upstream/master` y registrar el SHA incorporado.
3. Crear `chore/sync-upstream-YYYYMMDD` desde `develop`.
4. Integrar `upstream/master` con merge (nunca rebase sobre historial público).
5. Resolver conflictos conservando cambios upstream y propios; documentar cada conflicto.
6. Ejecutar build y regresión aplicables; los conflictos en SQL, scripts o C++ crítico se tratan como `[crítica]`.
7. PR a `develop`; actualizar `docs/` de procedencia y registrar el SHA de upstream.
8. `master` refleja upstream mientras no tenga releases propias; tras una release, la sincronización se integra a `develop` y llega a `master` en la siguiente release aprobada, o mediante merge directo de `upstream/master` si no hay conflicto con el historial propio.

Prohibido: descartar cambios de upstream sin justificación, reescribir commits del upstream, eliminar `COPYING.md`, avisos de autoría o el remoto `upstream`.

---

## 4. Commits

Formato recomendado, claro y buscable:

```text
<type>(<scope>): <resumen imperativo en inglés>

<por qué y contexto; qué cambia; RF/Task; riesgos>
```

- `type`: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`, `build`, `perf`.
- `scope`: `core`, `world`, `quest`, `combat`, `content`, `db`, `infra`, `qa`, `ai`, `docs`, etc.
- Resumen en inglés, imperativo, ≤ 72 caracteres; cuerpo en el idioma del equipo si aporta contexto (español permitido).
- Un commit = un cambio lógico; no mezclar refactor masivo con fix funcional.
- No incluir secretos, datos personales, MPQ/DBC/mapas ni SQL de mundo con datos de Blizzard.
- No declarar pruebas no ejecutadas; indicar `tests: not run` y el motivo si aplica.
- No atribuir autoría falsa ni eliminar `Signed-off-by`/avisos de licencia existentes.

---

## 5. Pull requests y revisión

### 5.1 Reglas de PR

1. Todo cambio a `develop` o `master` entra por PR; no hay push directo a ramas permanentes.
2. La PR enlaza tarea `T-NNN`, requisito `RF-*` y riesgos si existen.
3. Debe indicar: objetivo, archivos, riesgos, pruebas ejecutadas con evidencia, pruebas no ejecutadas y motivo, impacto en licencia/datos/seguridad y plan de rollback cuando aplique.
4. CI debe estar en verde cuando exista pipeline; si no hay CI todavía, el Tester ejecuta las validaciones manuales definidas.
5. Revisión humana obligatoria de al menos una persona distinta del autor lógico. Mientras el proyecto tenga un único mantenedor, se documenta esta limitación y se exige checklist de auto-revisión + aprobación humana explícita antes del merge; no se simula una revisión independiente.
6. Los cambios `[crítica]` requieren revisión reforzada (`Reviewer` + `Implementer Critical` + Tester + aprobación humana).
7. No se hace merge de una PR con errores críticos abiertos, secretos, datos propietarios o tests requeridos sin ejecutar.
8. No se aprueba una PR por el mero hecho de compilar.

### 5.2 Checklist de revisión

- [ ] Cumple la constitución, la especificación y el ADR aplicable.
- [ ] Alcance limitado; no mezcla cambios no relacionados.
- [ ] Sin secretos, tokens, credenciales ni datos personales.
- [ ] Sin MPQ, DBC, mapas, mallas ni dumps de mundo propietarios.
- [ ] Licencias, autoría y avisos preservados; procedencia indicada si viene de otro fork.
- [ ] C++/scripts: lógica correcta, sin UB evidente, sin `-march=native`, sin cambios de API no justificados.
- [ ] SQL: reversible/seguro, probado en base desechable y desde copia, sin `CREATE DATABASE` no previsto ni borrados peligrosos.
- [ ] Configuración: claves válidas, valores seguros por defecto, sin secretos, rutas correctas.
- [ ] Pruebas añadidas/actualizadas y evidencia adjunta; regresión definida.
- [ ] Documentación, ADR o spec actualizados.
- [ ] Impacto en servicios existentes evaluado; sin cambios al VPS en fases no autorizadas.

---

## 6. Validaciones específicas por tipo de cambio

| Tipo | Validaciones mínimas obligatorias |
|---|---|
| **C++ del core** | Compilación ARM64 con flags aprobados; revisión de concurrencia, memoria y errores; pruebas unitarias/integración disponibles; smoke de arranque cuando aplique; regresión del sistema afectado; prohibido `-march=native` |
| **Scripts C++** | Compilación; revisión de hooks, eventos y condiciones; prueba funcional del script y de flujos relacionados; comprobar crashes/recursión; muestra humana si afecta a misión, jefe o evento |
| **SQL / migraciones** | Probar desde base vacía y desde copia restaurada de la versión anterior; registrar orden, hash, duración y errores; comprobar idempotencia si se declara; backup/restauración previa; sin auto-update en runtime; no usar BD de producción para experimentar |
| **Datos de mundo** | Procedencia y licencia; SQL reproducible; validar claves foráneas/condiciones; muestra en laboratorio; walkers/bots solo como apoyo; muestra humana para misiones, encuentros o eventos |
| **Configuración** | Diff revisado contra `.conf.dist`; sin secretos; valores por defecto seguros (`SOAP`, `RA`, consola, credenciales); probar arranque en laboratorio; no afectar configuración global |
| **Infraestructura / CI / Docker** | Revisión de seguridad y permisos; actions por SHA; sin datos propietarios; build nativo ARM64; imagen no-root; prueba de humo; no usar VPS para compilar; no publicar estable sin QA |
| **Documentación / gobierno** | Enlaces y referencias correctos; coherencia con constitución/spec/ADR; sin afirmar pruebas no ejecutadas; sin secretos |
| **MCP / IA** | Solo lectura por defecto; sin credenciales de producción, root, Docker socket ni Coolify; pruebas de intento de escritura, prompt injection y redacción de PII; aprobación humana de cambios |

---

## 7. Etiquetado y releases

- Versionado semántico `vMAJOR.MINOR.PATCH`; pre-releases `vX.Y.Z-rc.N`.
- Un tag se crea solo desde un commit en `master` (release estable) o desde `release/*` aprobado para pre-release; nunca se mueve ni se reescribe un tag publicado.
- Antes de crear un tag: CI ARM64 en verde, QA aplicable aprobada, changelog/notas de release, licencia y fuente verificadas, backup/restore si hay BD.
- Las etiquetas de imagen siguen [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md): `sha-<full>`, `edge`, `vX.Y.Z-rc.N`, `vX.Y.Z`; `latest` no es automática y las imágenes se fijan por digest.
- Un tag no implica permiso para desplegar en el VPS; el despliegue requiere aprobación y preflight propios.
- Las releases deben conservar la procedencia del upstream y la lista de cambios propios.

---

## 8. Gestión de conflictos y cambios críticos

1. Un conflicto se resuelve en rama propia y PR; nunca directamente en `master`.
2. En SQL/scripts/core, el conflicto se trata como `[crítica]` y se prueba en laboratorio antes de integrar.
3. Si el conflicto implica pérdida de datos, cambio de licencia o comportamiento no previsto, se detiene y se consulta al responsable humano.
4. Los cambios `[crítica]` incluyen, como mínimo: autenticación, cifrado, contraseñas, persistencia, inventario/equipamiento, economía, migraciones SQL, permisos/RBAC, scripts de jefes, flags ARM64, Docker/CI/CD y cualquier cambio en el VPS.
5. Un cambio crítico no se aprueba con un solo revisor ni con pruebas solo sintéticas.

---

## 9. Protección de ramas y configuración remota

Reglas objetivo:

- `master`: prohibido force-push y borrado; PR obligatoria (con excepción controlada de sincronización upstream revisada); checks de CI obligatorios cuando existan; historial lineal o merges de release permitidos según política; aprobación humana.
- `develop`: prohibido force-push y borrado; PR obligatoria; CI obligatoria cuando exista; aprobación humana.
- Ramas `release/*`: protegidas durante la ventana de release; solo correcciones revisadas.

**Estado en Fase 1 (2026-12-19):** se comprobaron las capacidades de la cuenta (`d-nexus`, propietario con permiso de administración sobre el fork público) y se activaron protecciones clásicas en `master` y `develop`:

- Pull request obligatoria antes de integrar cambios, con resolución obligatoria de conversaciones.
- Prohibido force-push, borrado de rama y creación directa de referencias.
- Reglas aplicadas también a administradores (`enforce_admins=true`).
- `required_approving_review_count=0` porque el único mantenedor no puede aprobar su propia PR; se elevará a 1 cuando exista un revisor colaborador.
- Sin checks de estado obligatorios todavía, porque el workflow de CI pertenece a la Fase 2; se añadirán como required status checks al crearlo.
- `required_linear_history=false` para permitir merges de sincronización con upstream y de release; las ramas de trabajo se integran con squash.

No se configuraron protecciones sobre otras ramas heredadas del upstream. Cualquier cambio futuro de estas reglas requiere aprobación humana y revisión de capacidades.

---

## 10. Seguridad del proceso

- Los secretos viven en el gestor de secretos, nunca en ramas, PR, logs o artifacts.
- Las PR de forks no reciben secretos; no se usa `pull_request_target` para ejecutar código no confiable.
- Las releases se aprueban mediante environment protegido cuando el CI exista.
- El repositorio público no contiene datos de cliente ni información personal.
- Los agentes de IA no reciben permisos de escritura en `master`, publicación, despliegue ni infraestructura.
- Cualquier excepción a estas reglas requiere aprobación humana explícita y queda registrada como riesgo.

---

## 11. Criterio de finalización de una tarea

Una tarea pasa a `DONE` solo si:

1. Se cumplen todos los criterios de aceptación.
2. Las pruebas requeridas se ejecutaron y su evidencia está enlazada.
3. Reviewer y Tester registraron su resultado.
4. La documentación afectada está actualizada.
5. No hay secretos, datos propietarios ni errores críticos abiertos.
6. La aprobación humana está registrada.
7. El merge se realizó en la rama correcta según esta política.

Si falta cualquiera de estos puntos, la tarea permanece `IN_PROGRESS`, `BLOCKED` o `PENDING_APPROVAL`, nunca `DONE` por inferencia.
