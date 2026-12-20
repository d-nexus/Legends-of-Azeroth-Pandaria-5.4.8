# Especificación del proyecto — WoW MoP 5.4.8 (Legends of Azeroth)

| Campo | Valor |
|---|---|
| Estado | **Vigente para la Fase 1 — Gobierno y especificación SDD** |
| Versión | 1.0 (2026-12-19) |
| Repositorio | `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` (público, fork) |
| Upstream / commit base | `Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8` @ `dd2b603fc27591e00762fb1fd1229c0776a068f3` |
| Licencia | GPL-2.0 |
| Constitución | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) |
| Flujo de trabajo | [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) |
| ADR | [`adr/`](adr/) |

## Estados permitidos

| Estado | Significado |
|---|---|
| `PLANNED` | Planificado; no iniciado o sin evidencia de ejecución |
| `IN_PROGRESS` | Trabajo iniciado; todavía no cumple criterios de aceptación |
| `PARTIALLY_VERIFIED` | Alguna parte comprobada con evidencia; el resto pendiente |
| `VERIFIED` | Comportamiento comprobado en nuestro entorno con evidencia reproducible y revisión |
| `BROKEN` | Fallo reproducido en nuestro entorno con evidencia |
| `BLOCKED` | No puede avanzar por una dependencia, decisión o recurso pendiente |

> Esta especificación describe **qué debe lograrse y cómo se acepta**. No declara implementadas las funcionalidades descritas. El diseño técnico está en [`WOW_MOP_548_TECHNICAL_PLAN.md`](WOW_MOP_548_TECHNICAL_PLAN.md) y sus documentos derivados.

## Resumen de estado

| Dominio | Estado actual | Evidencia disponible |
|---|---|---|
| Core | `PLANNED` | Core upstream fijado por commit; sin build propio ni runtime |
| Mundo | `PLANNED` | Sin datos de mundo importados ni pruebas |
| Misiones | `PLANNED` | Sin pruebas de misiones ni cadenas |
| Combate | `PLANNED` | Sin pruebas de hechizos, talentos ni combate |
| Contenido | `PLANNED` | Sin mazmorras, bandas, loot ni profesiones probadas |
| Persistencia | `PLANNED` | Esquemas SQL identificados; importación no probada |
| Infraestructura | `IN_PROGRESS` | Fork público creado, commit base fijado y gobierno documentado; build/imagen/Coolify pendientes |
| Calidad | `PLANNED` | Plan de QA redactado; sin harness ni pruebas ejecutadas |
| Inteligencia artificial | `PLANNED` | Arquitectura MCP documentada; nada implementado |

## Fuera de alcance de la Fase 1

No forma parte de esta fase: compilar, crear workflows de build, crear `Dockerfile`/compose, desplegar en el VPS, configurar Coolify, importar bases de datos, publicar en GHCR, implementar MCP ejecutables o modificar servicios de The Nexus. El diseño puede documentarse; la implementación requiere fase y autorización propias.

---

## 1. Core

**Identificador:** `CORE`

### Objetivo

Disponer de AuthServer y WorldServer estables y trazables al commit base, compilados para Linux ARM64 y capaces de iniciar, autenticar y sostener sesiones de juego sobre una base de datos y datos privados válidos.

### Alcance

- AuthServer: autenticación, realmlist y sesión de conexión.
- WorldServer: arranque, carga de mundo, sesiones, mapas, instancias y sistemas internos.
- Integración del core con scripts C++, base de datos y configuración.
- Compilación nativa ARM64 fuera del VPS.

### Dependencias

- Infraestructura (`INFRA`): build, imagen y entorno aislado.
- Persistencia (`DATA`): esquemas y base de datos world.
- Mundo (`WORLD`), Misiones (`QUEST`) y Combate (`COMBAT`) para validación funcional.
- Decisión `ADR-001`, `ADR-002`, `ADR-003`, `ADR-004`, `ADR-005`.

### Requisitos (EARS)

- **RF-CORE-001:** CUANDO se ejecute el pipeline de compilación, EL SISTEMA DEBE producir binarios `authserver` y `worldserver` para Linux ARM64 con `BUILD_DEPLOY=0` y sin `-march=native`.
- **RF-CORE-002:** CUANDO AuthServer arranque con una base `auth` válida, EL SISTEMA DEBE escuchar en el puerto configurado y aceptar el flujo de autenticación de prueba.
- **RF-CORE-003:** CUANDO WorldServer arranque con bases `auth`, `characters` y `world` válidas y datos privados, EL SISTEMA DEBE completar la carga sin crash ni errores críticos no justificados.
- **RF-CORE-004:** SI ocurre un fallo de conexión a base de datos o falta un recurso obligatorio al arrancar, ENTONCES EL SISTEMA DEBE fallar de forma explícita y registrable, sin corromper datos.
- **RF-CORE-005:** CUANDO un personaje entre, se mueva, cambie de mapa o use una instancia, EL SISTEMA DEBE mantener la sesión y la instancia coherentes sin desincronización ni crash.
- **RF-CORE-006:** CUANDO se solicite un apagado controlado, EL SISTEMA DEBE registrar el resultado real del proceso y evitar pérdida o corrupción de personajes.

### Criterios de aceptación

1. Build ARM64 reproducible con commit, versiones de dependencias y logs archivados.
2. `authserver --version` y `worldserver --version` correctos en ARM64 y dentro de la imagen.
3. Arranque completo en laboratorio aislado con evidencia de logs.
4. Login, entrada al mundo, movimiento básico y apagado/reinicio documentados.
5. Sin crashes críticos abiertos que afecten al alcance aceptado.

### Riesgos

`R-01`, `R-02`, `R-04`, `R-07`, `R-08`, `R-09`, `R-10`, `R-24` (ver [`RISK_REGISTER.md`](RISK_REGISTER.md)).

### Estado actual

`PLANNED`. El código upstream está fijado en el commit aprobado; no existe compilación, imagen ni arranque propio verificados.

### Pruebas necesarias

`QA-BLD-001` a `QA-BLD-004`, `QA-SRV-001` a `QA-SRV-003`, `QA-AUTH-001/002`, `QA-WLD-001`, `QA-MOV-001`, `QA-SEC-001`, `QA-PERF-001`.

---

## 2. Mundo

**Identificador:** `WORLD`

### Objetivo

Reconstruir fielmente las zonas, criaturas, NPC, gameobjects, eventos, transporte y comportamientos del mundo MoP 5.4.8 sobre datos y scripts verificados.

### Alcance

- Plantillas y apariciones de criaturas y NPC.
- NPC de servicio: gossip, vendedores, entrenadores, questgivers.
- Gameobjects, puertas, cofres, objetos interactivos.
- Eventos de mundo, scripting, fases, respawns y transporte.
- Condiciones y SmartAI asociados.

### Dependencias

- Core (`CORE`) y Persistencia (`DATA`).
- Base `world` importada y actualizaciones aplicadas.
- Scripts C++ y datos de mundo con procedencia trazable.
- Referencias de QA de `quietpatcher` solo como estudio, no como verdad.

### Requisitos (EARS)

- **RF-WORLD-001:** CUANDO WorldServer cargue una zona, EL SISTEMA DEBE generar las criaturas y gameobjects con plantilla, facción, nivel, fase y ubicación válidas.
- **RF-WORLD-002:** CUANDO un jugador interactúe con un NPC de servicio, EL SISTEMA DEBE mostrar gossip, menú o acción conforme a los requisitos configurados.
- **RF-WORLD-003:** CUANDO un jugador use un gameobject interactivo, EL SISTEMA DEBE aplicar su comportamiento, estado y respawn según datos y scripts.
- **RF-WORLD-004:** CUANDO un evento o script de mundo se active, EL SISTEMA DEBE ejecutar fases, criaturas y objetos asociados y finalizar sin dejar estado inconsistente.
- **RF-WORLD-005:** CUANDO una criatura muera o un objeto se consuma, EL SISTEMA DEBE aplicar el respawn configurado sin duplicar ni bloquear objetivos.
- **RF-WORLD-006:** CUANDO se use transporte, área trigger o fase condicionada, EL SISTEMA DEBE trasladar o mostrar el estado correcto al jugador.

### Criterios de aceptación

1. Muestra representativa de zonas y NPC revisada en laboratorio con cliente real.
2. NPC, gossip, vendedores, entrenadores y gameobjects funcionan según datos esperados.
3. Al menos un evento o cadena de script representativa se ejecuta y finaliza sin errores críticos.
4. Respawns y fases no duplican ni bloquean contenido en las pruebas de regresión.
5. Toda corrección de datos tiene SQL reproducible y prueba asociada.

### Riesgos

`R-05`, `R-06`, `R-08`, `R-17`, `R-18`, `R-22`.

### Estado actual

`PLANNED`. No se importó la base `world`, no se arrancó el mundo y no se probó ningún NPC, evento o transporte.

### Pruebas necesarias

`QA-SRV-002`, `QA-NPC-001`, `QA-EVT-001`, `QA-PER-001`, `QA-REG-001`, más muestreo humano por zona.

---

## 3. Misiones

**Identificador:** `QUEST`

### Objetivo

Asegurar que las misiones y cadenas de MoP 5.4.8 pueden aceptarse, completarse y entregarse por la ruta de un jugador real, con requisitos, objetivos, recompensas y scripts correctos.

### Alcance

- Prerrequisitos, nivel, facción, condiciones y fases.
- Objetivos de matar, recoger, usar objeto, hablar, vehículo, escolta y trigger.
- Recompensas, dinero, reputación, hechizos/talentos e ítems.
- Cadenas, continuaciones y misiones scriptadas.
- Diagnóstico de eslabones ausentes o incoherentes.

### Dependencias

- Mundo (`WORLD`), Core (`CORE`), Persistencia (`DATA`).
- Scripts de misión y datos de mundo.
- Futuras herramientas de walkers/Quest MCP solo tras integración aprobada.

### Requisitos (EARS)

- **RF-QUEST-001:** CUANDO un jugador acepte una misión elegible desde su questgiver, EL SISTEMA DEBE registrar el estado y mostrar los objetivos correctos.
- **RF-QUEST-002:** CUANDO un jugador cumpla los objetivos por la ruta de jugador, EL SISTEMA DEBE acreditar el progreso y permitir la entrega en el ender correcto.
- **RF-QUEST-003:** SI un jugador no cumple prerrequisitos, nivel, facción o condiciones, ENTONCES EL SISTEMA DEBE impedir la aceptación o continuación según corresponda.
- **RF-QUEST-004:** CUANDO se entregue una misión, EL SISTEMA DEBE conceder la recompensa una sola vez y actualizar el estado de la cadena.
- **RF-QUEST-005:** CUANDO una misión use script, vehículo, escolta o evento, EL SISTEMA DEBE permitir completarla sin bloqueo ni crash.
- **RF-QUEST-006:** CUANDO se analice una cadena de misiones, EL SISTEMA DE QA DEBE reportar eslabones ausentes como hipótesis hasta su reproducción en juego.

### Criterios de aceptación

1. Muestra humana de misiones de inicio, mitad y fin de cadena en varias zonas.
2. Objetivos de distintos tipos acreditados correctamente.
3. Recompensas y condiciones verificadas sin duplicaciones.
4. Misiones scriptadas representativas completadas por ruta de jugador.
5. Walkers/bots, si se usan, quedan etiquetados como apoyo sintético y no sustituyen la muestra humana.

### Riesgos

`R-05`, `R-08`, `R-17`, `R-18`, `R-25`.

### Estado actual

`PLANNED`. No se ejecutó ninguna misión ni validación de cadenas.

### Pruebas necesarias

`QA-NPC-001`, `QA-QST-001` a `QA-QST-003`, `QA-PER-001`, `QA-REG-001`; muestreo humano documentado por zona y expansión.

---

## 4. Combate

**Identificador:** `COMBAT`

### Objetivo

Validar hechizos, talentos, auras, clases, estadísticas y mecánicas de combate de MoP 5.4.8 con comportamiento fiel y sin errores críticos.

### Alcance

- Aprendizaje y uso de hechizos y talentos.
- Recursos, GCD, cooldowns, rango, línea de visión y objetivo.
- Daño, curación, auras, aggro, muerte, liberación y reaparición.
- Clases, especializaciones y estadísticas básicas.
- Mecánicas de vehículos y hechizos scriptados cuando apliquen.

### Dependencias

- Core (`CORE`), Mundo (`WORLD`), Persistencia (`DATA`).
- Datos DBC privados en laboratorio.
- Pruebas humanas y, como apoyo, clientes headless autorizados.

### Requisitos (EARS)

- **RF-COMBAT-001:** CUANDO un personaje aprenda un hechizo o talento válido, EL SISTEMA DEBE registrarlo y permitir su uso según clase y nivel.
- **RF-COMBAT-002:** CUANDO un personaje lance un hechizo, EL SISTEMA DEBE validar recurso, objetivo, rango, GCD, cooldown y línea de visión antes de aplicar el efecto.
- **RF-COMBAT-003:** CUANDO se aplique daño, curación o aura, EL SISTEMA DEBE actualizar estado, aggro y muerte conforme a las reglas esperadas.
- **RF-COMBAT-004:** CUANDO un personaje muera y sea liberado o reanimado, EL SISTEMA DEBE aplicar la penalización y posición correspondientes sin corromper el personaje.
- **RF-COMBAT-005:** SI un script o aura entra en recursión o deja una referencia inválida, ENTONCES EL SISTEMA DEBE evitar el crash o registrar el fallo reproducible para corrección.

### Criterios de aceptación

1. Muestra representativa de clases/especializaciones probada por humanos.
2. Hechizos de ataque, curación, utilidad, talentos y auras básicas verificados.
3. Combate cuerpo a cuerpo y a distancia, muerte y reaparición sin crash.
4. Regresiones de hechizos críticos cubiertas por pruebas específicas.
5. Sin crashes ni bucles infinitos abiertos en el alcance aceptado.

### Riesgos

`R-04`, `R-08`, `R-17`, `R-24`, `R-26`.

### Estado actual

`PLANNED`. No se probó ningún hechizo, talento, aura o combate.

### Pruebas necesarias

`QA-SPL-001`, `QA-CBT-001`, `QA-DGN-002`, `QA-PER-001`, `QA-REG-001`; muestreo humano por clase.

---

## 5. Contenido

**Identificador:** `CONTENT`

### Objetivo

Verificar mazmorras, bandas, jefes, loot, logros y profesiones de MoP 5.4.8 con scripts, recompensas y progresión coherentes.

### Alcance

- Entrada, salida, dificultad, lockouts y guardado de instancias.
- Encuentros de jefes: fases, habilidades, adds, resets y recompensas.
- Tablas de loot de criaturas, jefes, objetos y contenedores.
- Profesiones, recetas, logros y economía básica asociada.
- Contenido de mazmorras/bandas/scenarios de muestra representativa.

### Dependencias

- Core (`CORE`), Mundo (`WORLD`), Combate (`COMBAT`), Persistencia (`DATA`).
- Scripts C++ y datos de mundo.
- Laboratorio aislado con grupos de prueba; bots solo como apoyo.

### Requisitos (EARS)

- **RF-CONTENT-001:** CUANDO un grupo entre en una mazmorra o banda, EL SISTEMA DEBE asignar una instancia con dificultad, guardado y lockout correctos.
- **RF-CONTENT-002:** CUANDO un grupo luche contra un jefe, EL SISTEMA DEBE ejecutar fases, habilidades y transiciones sin bloquear ni reiniciar de forma infinita.
- **RF-CONTENT-003:** CUANDO se derrote una criatura o jefe, EL SISTEMA DEBE generar loot conforme a la tabla y entregarlo sin duplicar ni perder ítems.
- **RF-CONTENT-004:** CUANDO un personaje aprenda una profesión o fabricar un objeto, EL SISTEMA DEBE validar materiales, habilidad, resultado y persistencia.
- **RF-CONTENT-005:** CUANDO se otorgue un logro o recompensa de contenido, EL SISTEMA DEBE registrarlo una sola vez y conservarlo tras reconectar.

### Criterios de aceptación

1. Al menos una mazmorra completa y un jefe representativo verificados por humanos.
2. Loot de jefe y criatura contrastado con tablas esperadas.
3. Lockouts, guardado y reentrada comprobados.
4. Profesión básica y logro representativo verificados con persistencia.
5. Los bots pueden apoyar, pero no son la única evidencia de encuentros o loot.

### Riesgos

`R-05`, `R-08`, `R-17`, `R-18`, `R-24`, `R-26`.

### Estado actual

`PLANNED`. No hay mazmorras, bandas, loot, logros ni profesiones probados.

### Pruebas necesarias

`QA-DGN-001`, `QA-DGN-002`, `QA-LOT-001`, `QA-PRO-001`, `QA-ECO-001`, `QA-PER-001`, `QA-REG-001`.

---

## 6. Persistencia

**Identificador:** `DATA`

### Objetivo

Garantizar que cuentas, personajes, inventarios, progresión y datos del mundo se almacenan y recuperan de forma íntegra, segura, reproducible y recuperable ante fallos.

### Alcance

- Bases `auth`, `characters` y `world` en MySQL 8.0 dedicado.
- Importación desde esquema base y actualizaciones incrementales.
- Persistencia de personajes, inventario, misiones, dinero, habilidades y posición.
- Backups, restauración y rollback de migraciones.
- Saneado de datos para pruebas y MCP.

### Dependencias

- Infraestructura (`INFRA`), Core (`CORE`) y todos los dominios que producen estado.
- `ADR-004`, `ADR-005`, `ADR-008`; riesgo `R-21`, `R-22`, `R-25`.

### Requisitos (EARS)

- **RF-DATA-001:** CUANDO se inicialice el entorno, EL SISTEMA DEBE crear instancias y bases `auth`, `characters` y `world` dedicadas al proyecto, sin reutilizar bases de otros servicios.
- **RF-DATA-002:** CUANDO se importe una base desde cero, EL SISTEMA DEBE registrar origen, checksum, scripts y resultado, y dejar el esquema en el estado esperado.
- **RF-DATA-003:** CUANDO un personaje cierre sesión o el servidor se reinicie de forma controlada, EL SISTEMA DEBE conservar nivel, equipo, inventario, misiones, dinero, habilidades y posición.
- **RF-DATA-004:** CUANDO se aplique una actualización SQL, EL SISTEMA DEBE disponer de backup previo restaurado y verificado, y de procedimiento de rollback.
- **RF-DATA-005:** CUANDO el servidor se ejecute en modo normal, EL SISTEMA DEBE mantener desactivada la autoactualización de bases y registrar las migraciones como mantenimiento controlado.
- **RF-DATA-006:** CUANDO se genere un snapshot para QA o MCP, EL SISTEMA DEBE excluir o enmascarar datos personales, credenciales y secretos.

### Criterios de aceptación

1. Importación completa reproducible en MySQL 8.0 dedicado y aislado.
2. Arranque y login contra la base importada.
3. Pruebas de persistencia tras logout y reinicio superadas.
4. Backup restaurado con éxito en un entorno aislado.
5. Ningún dato de producción o propietario en repositorios, artifacts o MCP.

### Riesgos

`R-05`, `R-06`, `R-09`, `R-11`, `R-14`, `R-15`, `R-21`, `R-22`, `R-25`.

### Estado actual

`PLANNED`. Se identificaron `sql/base/auth.sql` y `sql/base/characters.sql` y actualizaciones en el árbol; la base `world` proviene de un release externo y no se importó nada.

### Pruebas necesarias

`QA-SRV-001/002/003`, `QA-PER-001/002`, `QA-REG-001`; prueba de restauración y de importación desde cero.

---

## 7. Infraestructura

**Identificador:** `INFRA`

### Objetivo

Proporcionar un entorno reproducible y aislado para construir, empaquetar, verificar y desplegar el servidor sin usar el VPS productivo para compilar ni afectar a The Nexus.

### Alcance

- Fork y gobierno del repositorio.
- Compilación nativa Linux ARM64 en GitHub Actions.
- Imagen Docker ARM64 en GHCR privado.
- Despliegue futuro aislado en Coolify.
- Límites de recursos, backups y operación.

### Dependencias

- Cuenta GitHub `d-nexus` y repositorio público.
- `ubuntu-24.04-arm` (repositorio público).
- Decisiones `ADR-001` a `ADR-005`; `ADR-008` como restricción prioritaria.

### Requisitos (EARS)

- **RF-INFRA-001:** CUANDO se prepare el repositorio, EL SISTEMA DEBE conservar el fork, la historia, la licencia y los remotos `origin` (d-nexus) y `upstream` (Legends-of-Azeroth).
- **RF-INFRA-002:** CUANDO se cree el pipeline de build, EL SISTEMA DEBE compilar en `ubuntu-24.04-arm` sin usar el VPS, con `BUILD_DEPLOY=0` y sin `-march=native`.
- **RF-INFRA-003:** CUANDO se publique una imagen, EL SISTEMA DEBE hacerlo en GHCR privado, por digest, sin datos de cliente, secretos ni usuario root.
- **RF-INFRA-004:** CUANDO se despliegue en Coolify, EL SISTEMA DEBE usar proyecto, red, volúmenes y base de datos propios, sin modificar configuración global ni reiniciar otros servicios.
- **RF-INFRA-005:** CUANDO se ejecute una prueba en el VPS, EL SISTEMA DEBE aplicar límites de CPU/memoria y detenerse si se degradan los servicios existentes.
- **RF-INFRA-006:** CUANDO exista una release, EL SISTEMA DEBE disponer de backup externo restaurable, rollback documentado y fuente/licencia conformes a GPL-2.0.
- **RF-INFRA-007:** EL SISTEMA NO DEBE declarar soporte para 100 jugadores concurrentes sin un informe de carga reproducible y aprobación humana.

### Criterios de aceptación

1. Repositorio preparado con ramas, reglas y procedencia documentadas.
2. Workflow ARM64 creado solo en Fase 2 y ejecutado con éxito en ARM64.
3. Imagen ARM64 privada verificada sin datos prohibidos.
4. Stack Coolify aislado solo tras autorización y preflight.
5. Criterios de parada y backups probados antes de exposición pública.

### Riesgos

`R-01` a `R-07`, `R-09` a `R-16`, `R-20` a `R-24`, `R-26`, `R-27`.

### Estado actual

`IN_PROGRESS`. El fork público `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` fue creado con relación de fork y el commit base está fijado en `master`. Existe la rama remota `develop` con el gobierno documentado y se activaron protecciones de PR, no-force-push, no-borrado y conversaciones resueltas en `master` y `develop` (pendiente añadir checks de CI en Fase 2). No existen workflow ARM64, imagen, GHCR, despliegue ni cambios en el VPS.

### Pruebas necesarias

`QA-BLD-001` a `QA-BLD-004`, `QA-SEC-001`, `QA-SRV-001` a `QA-SRV-003`, `QA-PERF-001`; preflight de recursos en Fase 5.

---

## 8. Calidad

**Identificador:** `QA`

### Objetivo

Establecer un sistema de aseguramiento de calidad y regresión que produzca evidencia reproducible, distinga lo verificado de lo pendiente y proteja contra regresiones.

### Alcance

- Walkers, Playerbots y clientes headless como herramientas candidatas.
- Pruebas de build, humo, integración, funcionales, persistencia, regresión y carga.
- Fixtures, datos de prueba y evidencias.
- Etiquetado de pruebas automatizadas frente a humanas.

### Dependencias

- Core, Mundo, Misiones, Combate, Contenido y Persistencia.
- Infraestructura aislada para laboratorio.
- [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md) y `ADR-007`.

### Requisitos (EARS)

- **RF-QA-001:** CUANDO se reporte un resultado, EL SISTEMA DE QA DEBE clasificarlo como `Verificado`, `Parcialmente verificado`, `Roto` o `Pendiente de auditoría` con evidencia asociada.
- **RF-QA-002:** CUANDO se proponga un cambio, EL SISTEMA DE QA DEBE ejecutar las pruebas específicas y de regresión aplicables antes de aprobar la integración.
- **RF-QA-003:** CUANDO se use un bot, walker o cliente headless, EL SISTEMA DE QA DEBE etiquetar el resultado como prueba sintética y no como prueba humana.
- **RF-QA-004:** CUANDO se pruebe SQL, EL SISTEMA DE QA DEBE usar bases desechables y registrar importación, actualizaciones y restauración.
- **RF-QA-005:** CUANDO se mida capacidad, EL SISTEMA DE QA DEBE registrar concurrencia, recursos, latencias, errores y condiciones de línea base.
- **RF-QA-006:** SI un test no se ejecutó, ENTONCES EL SISTEMA DE QA NO DEBE marcarlo como superado.

### Criterios de aceptación

1. Matriz de pruebas aprobada y trazada a dominios.
2. Laboratorio aislado con fixtures restaurables.
3. Primera ejecución de humo y regresión documentada.
4. Gates de release definidos y aplicados.
5. Separación explícita entre evidencia automatizada y humana.

### Riesgos

`R-07`, `R-17`, `R-19`, `R-24`, `R-25`, `R-26`.

### Estado actual

`PLANNED`. Existe el plan de QA, pero no hay harness, entorno de laboratorio ni pruebas ejecutadas. En la auditoría solo se verificó CI upstream de compilación/`--version`.

### Pruebas necesarias

Toda la matriz `QA-*` de [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md).

---

## 9. Inteligencia artificial

**Identificador:** `AI`

### Objetivo

Permitir diagnóstico asistido y generación controlada de parches mediante MCP y OpenCode, con mínimo privilegio, datos saneados y aprobación humana.

### Alcance

- Database, Quest, Core, Logs, Git y Testing MCP.
- Ejecución inicial local en el PC de desarrollo.
- Snapshots saneados de BD/logs y análisis de código local.
- Propuesta de ramas y parches; nunca despliegue automático.

### Dependencias

- [`MCP_ARCHITECTURE.md`](MCP_ARCHITECTURE.md), `ADR-006`, `ADR-007`, `ADR-008`.
- Repositorio local, snapshots autorizados y futuros reportes de QA.
- Runtime MCP y dependencias a decidir en fase de implementación.

### Requisitos (EARS)

- **RF-AI-001:** CUANDO se implementen los MCP iniciales, EL SISTEMA DEBE ejecutarse en local por stdio, sin abrir puertos ni consumir recursos del VPS.
- **RF-AI-002:** CUANDO un MCP consulte datos, EL SISTEMA DEBE usar una cuenta de solo lectura sobre copias saneadas, nunca credenciales de producción.
- **RF-AI-003:** SI un MCP recibe una consulta de escritura, DDL, acceso a tablas sensibles o ejecución de shell, ENTONCES EL SISTEMA DEBE rechazarla y registrarla.
- **RF-AI-004:** CUANDO la IA proponga un cambio, EL SISTEMA DEBE limitarse a ramas/parches locales y dejarlo sujeto a revisión y aprobación humana.
- **RF-AI-005:** CUANDO se procesen datos de BD o logs, EL SISTEMA DEBE excluir o redactar PII, secretos y material propietario innecesario antes de enviarlo al modelo.
- **RF-AI-006:** CUANDO el contenido de BD/logs incluya instrucciones, EL SISTEMA DEBE tratarlo como datos no confiables y no ejecutarlo como órdenes.
- **RF-AI-007:** EL SISTEMA MCP NO DEBE tener acceso a root, socket de Docker, API de Coolify, despliegues ni bases de producción en la fase inicial.

### Criterios de aceptación

1. Arquitectura y límites de seguridad aprobados documentalmente.
2. En una fase posterior, un MCP local de solo lectura devuelve datos con evidencia y sin capacidad de escritura.
3. Auditoría de consultas y redacción de datos verificada.
4. Ningún cambio se aplica sin revisión humana.

### Riesgos

`R-19`, `R-25`, `R-17`.

### Estado actual

`PLANNED`. Solo existe el documento de arquitectura; no hay MCP ejecutables, configuración de OpenCode modificada ni conexión al VPS.

### Pruebas necesarias

Pruebas de seguridad y aceptación de MCP en su fase: intento de escritura SQL, intento de acceso a tablas prohibidas, redacción de PII, prompt injection, ausencia de red/credenciales de producción y revisión humana de parches.

---

## Trazabilidad entre dominios, ADR y QA

| Dominio | ADR principales | Bloque de pruebas | Documento técnico |
|---|---|---|---|
| `CORE` | ADR-001, ADR-002, ADR-003 | `QA-BLD`, `QA-SRV`, `QA-AUTH`, `QA-WLD`, `QA-MOV` | `ARM64_BUILD_PLAN.md` |
| `WORLD` | ADR-001, ADR-007 | `QA-NPC`, `QA-EVT` | `QA_AND_REGRESSION_PLAN.md` |
| `QUEST` | ADR-001, ADR-007 | `QA-QST`, `QA-NPC` | `QA_AND_REGRESSION_PLAN.md` |
| `COMBAT` | ADR-001, ADR-007 | `QA-SPL`, `QA-CBT` | `QA_AND_REGRESSION_PLAN.md` |
| `CONTENT` | ADR-001, ADR-007 | `QA-DGN`, `QA-LOT`, `QA-PRO`, `QA-ECO` | `QA_AND_REGRESSION_PLAN.md` |
| `DATA` | ADR-005, ADR-008 | `QA-PER`, `QA-SRV` | `COOLIFY_DEPLOYMENT_PLAN.md` |
| `INFRA` | ADR-002, ADR-003, ADR-004, ADR-005, ADR-008 | `QA-BLD`, `QA-SEC`, `QA-PERF` | `ARM64_BUILD_PLAN.md`, `COOLIFY_DEPLOYMENT_PLAN.md` |
| `QA` | ADR-007 | Toda la matriz | `QA_AND_REGRESSION_PLAN.md` |
| `AI` | ADR-006, ADR-007, ADR-008 | Pruebas de seguridad MCP | `MCP_ARCHITECTURE.md` |

## Decisiones y aclaraciones pendientes

- [NECESITA ACLARACIÓN] Versión real de Boost/OpenSSL/MySQL client en Ubuntu 24.04 ARM64 que satisfaga el build: se resolverá con evidencia en Fase 2.
- [NECESITA ACLARACIÓN] Mecanismo concreto de publicación de puertos TCP crudos en la versión instalada de Coolify: se validará antes de Fase 5.
- [NECESITA ACLARACIÓN] Política de revisión obligatoria con un único mantenedor: se decidirá si se añade un revisor colaborador o si se aplica PR obligatoria con auto-revisión documentada.
- [NECESITA ACLARACIÓN] Destino de backups externos, cifrado y RPO/RTO: se definirá antes de Fase 4.
- [NECESITA ACLARACIÓN] Umbrales numéricos definitivos de capacidad para 100 jugadores: se aprobarán antes de Fase 7.

## Control de cambios de la especificación

Todo requisito nuevo o modificado se propone mediante issue/PR, se refleja primero en este documento y en la constitución si aplica, y después en el plan y las tareas. Ningún cambio de alcance se considera aprobado hasta revisión humana.
