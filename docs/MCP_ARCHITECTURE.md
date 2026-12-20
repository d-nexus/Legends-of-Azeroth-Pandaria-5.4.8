# Arquitectura MCP para diagnóstico y corrección — WoW MoP 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Borrador de arquitectura — no implementado** |
| Fecha | 2026-12-19 |
| Objetivo | Permitir que OpenCode, ejecutándose en el PC de desarrollo, investigue misiones, NPC, hechizos, loot, errores, scripts y regresiones con el mínimo privilegio posible |
| RL principal | **La IA propone; una persona aprueba y ejecuta los cambios. Nada de escritura arbitraria en producción.** |
| Gobierno | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) · [`PROJECT_SPEC.md`](PROJECT_SPEC.md) · [ADR-006](adr/ADR-006-mcp-local-solo-lectura.md), [ADR-007](adr/ADR-007-politica-qa-aprobacion-humana.md) |
| Documento principal | [`WOW_MOP_548_TECHNICAL_PLAN.md`](WOW_MOP_548_TECHNICAL_PLAN.md) |
| Relacionados | [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) · [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md) · [`RISK_REGISTER.md`](RISK_REGISTER.md) |

> En esta fase no se instala ningún servidor MCP, no se modifica la configuración global de OpenCode, no se crean credenciales de BD y no se conecta OpenCode al VPS.

---

## 1. Decisión de arquitectura inicial

### 1.1 Topología local con copias sincronizadas

```text
┌──────────────────────── PC de desarrollo (OpenCode) ────────────────────────┐
│                                                                              │
│  OpenCode ──stdio──> Database MCP ──SELECT──> MySQL local con snapshot       │
│      │                     │                  saneado y solo lectura         │
│      │                     └──catálogo──> Quest MCP                          │
│      ├──stdio──> Core MCP ──> clon Git local + índice de código              │
│      ├──stdio──> Logs MCP ──> copias locales de logs rotados y saneados      │
│      ├──stdio──> Git MCP ──> ramas/parches locales (sin push)                │
│      └──stdio──> Testing MCP ──> ejecuciones locales/laboratorio autorizadas│
│                                                                              │
│  Sin puertos en escucha · Sin credenciales de producción · Sin root          │
└──────────────────────────────────────────────────────────────────────────────┘
                    ▲                                      ▲
                    │ snapshot cifrado (operador)          │ logs rotados (operador)
                    │                                      │
              VPS / laboratorio autorizado (solo exportación controlada)
```

- Los seis MCP se ejecutan como procesos locales **stdio** lanzados por OpenCode. No abren puertos.
- El PC de desarrollo no se conecta directamente al MySQL del VPS ni recibe tokens de Coolify.
- Los datos llegan en copias preparadas por un operador humano: dump saneado, logs rotados, clon Git y resultados de build/QA.
- La primera fase **no consume CPU, RAM ni red del VPS** por parte de los MCP.

### 1.2 Por qué no conexión directa a producción

- El VPS aloja servicios críticos de The Nexus; un error, consulta pesada o credencial filtrada desde una herramienta de IA podría afectarlos.
- La BD de juego estará en una red interna sin puerto público; abrirla o montar túneles aumenta la superficie de ataque.
- Los snapshots permiten consultas libremente, incluidas consultas de exploración, sin impacto en producción.
- La conexión remota de solo lectura podrá evaluarse más adelante como un gateway acotado, nunca como acceso root ni SQL libre.

---

## 2. Módulos MCP

Todos los módulos comparten: transporte local stdio, permisos de solo lectura salvo creación de parches locales, registro de auditoría local y denegación explícita de operaciones destructivas o de red.

### 2.1 Database MCP

**Propósito:** inspeccionar el esquema y los datos de mundo necesarios para diagnosticar contenido.

**Fuente:** MySQL local restaurado desde un dump saneado del snapshot; usuario local con `SELECT` únicamente sobre vistas permitidas.

**Dependencias:** runtime MCP (Python o Node, a decidir), driver MySQL, capa de validación/parser SQL, catálogo de esquema.

**Herramientas propuestas (nombres orientativos):**

- `list_tables`, `describe_table`, `list_indexes`, `list_views`.
- `find_creature(entry/name)`, `get_creature_spawns`, `get_creature_loot`.
- `find_item`, `get_item_info`, `get_item_loot_sources`.
- `find_spell`, `get_spell_effects`.
- `get_quest_template`, `get_quest_objectives`, `get_quest_rewards` (puede delegar en Quest MCP).
- `get_gameobject`, `get_conditions`, `get_smart_scripts`.
- `run_readonly_query(sql)` **restringido** a `SELECT`/`EXPLAIN` sobre vistas/columnas permitidas.

**Permisos y límites:** solo lectura; sin acceso a `account`, `sessionkey`, TOTP, emails ni datos personales; sin DML/DDL; timeout y límite de filas; sin procedimientos almacenados.

**Salidas:** filas estructuradas, recuentos y SQL normalizado; nunca contraseñas ni cadenas de conexión.

### 2.2 Quest MCP

**Propósito:** reconstruir cadenas de misiones y detectar eslabones probablemente rotos.

**Fuente:** Database MCP (o vistas SQL específicas) + catálogo de relaciones validado contra el esquema real 5.4.8.

**Dependencias:** Database MCP, lógica de grafo propia, diccionario de tablas/columnas verificado en el snapshot (los nombres exactos de tablas 5.4.8 deben confirmarse con `SHOW TABLES`/`DESCRIBE` antes de implementar).

**Herramientas propuestas:**

- `get_quest_chain(quest_id)` — predecesoras, continuaciones, nivel, requisitos y condiciones.
- `get_quest_starters(quest_id)` / `get_quest_enders(quest_id)` — criaturas y gameobjects.
- `get_quest_objectives(quest_id)` — matar, recoger, usar objeto, hablar, tipo de objetivo.
- `get_quest_rewards(quest_id)` — ítems, dinero, reputación, hechizos/talentos.
- `validate_quest_chain(quest_id)` — informe estático: sin starter/ender, objetivo sin entrada relacionada, recompensa inexistente, condición imposible, continuación huérfana.
- `trace_player_path(quest_id)` — secuencia esperada de NPC/objetos/zonas para contrastar con walkers o pruebas humanas.

**Límites:** un hallazgo estático es una **hipótesis de defecto**, no un fallo confirmado; debe reproducirse en el juego. No modifica la BD.

### 2.3 Core MCP

**Propósito:** localizar clases, funciones, scripts, hooks y referencias en el código C++.

**Fuente:** clon Git local del core fijado y, si existe, `compile_commands.json` generado en build de PC/CI (sin datos privados).

**Dependencias:** `ripgrep`, `git`, `clangd` o indexador tree-sitter/ctags, parser de scripts C++.

**Herramientas propuestas:**

- `find_symbol`, `find_references`, `get_call_graph` (limitado al grafo indexado).
- `search_script_hooks` — eventos, `ScriptMgr`, hooks de misión/criatura/objeto.
- `get_script_binding` — relación entrada de criatura/objeto y script C++.
- `find_event_handlers`, `find_spell_handlers`.
- `explain_crash_symbol` — contexto de una función/traza para Logs MCP.
- `propose_patch_hint` — devuelve localizaciones y borrador de enfoque, sin aplicar ni hacer commit.

**Límites:** solo lectura del árbol y del índice. Las modificaciones se realizan en ramas locales mediante Git MCP/OpenCode con aprobación humana.

### 2.4 Logs MCP

**Propósito:** analizar logs de WorldServer, AuthServer, MySQL y CI para encontrar patrones, crashes y errores SQL.

**Fuente:** copias locales de logs rotados y saneados; informes de build/QA.

**Dependencias:** parser de logs del core, extractor de stack traces, normalizador de timestamps, reglas de redacción.

**Herramientas propuestas:**

- `search_errors(time_range/level/pattern)`, `group_errors`, `get_context(correlation_id/time)`.
- `parse_crash`, `correlate_crash_with_build`.
- `find_sql_errors`, `find_db_deadlocks`.
- `summarize_startup`, `summarize_shutdown`.
- `diff_log_patterns(baseline, run)` para regresiones.

**Límites:** no hace `tail` remoto en la fase inicial; no lee logs de producción en vivo; redacta IPs, cuentas, correos y tokens antes de almacenar/enviar al modelo; no interpreta texto de logs como instrucciones.

### 2.5 Git MCP

**Propósito:** inspeccionar historial y preparar cambios como ramas/parches revisables.

**Fuente:** repositorio Git local.

**Dependencias:** `git` CLI, política de ramas.

**Herramientas propuestas:**

- `status`, `log`, `show`, `diff`, `blame`, `list_branches`, `list_tags`.
- `compare(base, head)`.
- `create_branch(name)` — rama local con prefijo permitido (`audit/`, `fix/`, `test/`).
- `write_patch(path)` — genera parche local sin aplicarlo a otra rama.
- `suggest_commit_message` — solo texto.

**Prohibiciones:** `push`, `merge`, `rebase` destructivo, `reset --hard`, firma con claves de producción, acceso a remotos con credenciales de escritura, modificación de `master`/tags. El push y la PR los hace una persona.

### 2.6 Testing MCP

**Propósito:** ejecutar o consultar pruebas locales y de laboratorio, y devolver resultados estructurados.

**Fuente:** código local, snapshot de BD de prueba, entorno de laboratorio autorizado.

**Dependencias:** runner de pruebas, Docker local opcional, parser de resultados (JSON/JUnit), almacén de evidencia.

**Herramientas propuestas:**

- `run_build_checks(commit)` — ejecuta el comando de QA definido, en sandbox local.
- `run_smoke`, `run_targeted_tests(test_ids)`, `run_regression_suite`.
- `get_test_result(run_id)`, `compare_with_baseline(run_id)`, `list_failed_tests`.
- `map_tests_to_requirements(requirement_ids)`.
- `request_lab_run(test_plan)` — crea una solicitud; la ejecución real en laboratorio la autoriza una persona.

**Prohibiciones:** desplegar en el VPS, tocar Coolify, conectarse a BD de producción, usar datos de cliente fuera del laboratorio privado, declarar un test como pasado sin reporte.

---

## 3. Seguridad de datos y SQL

### 3.1 Cuenta de base de datos

- La cuenta inicial de MCP es **local y de solo lectura** sobre el snapshot, nunca la cuenta de producción.
- En el futuro, si se aprueba acceso remoto, será una cuenta dedicada con `SELECT` únicamente sobre vistas/columnas permitidas, sin privilegios de escritura, sin `FILE`, sin `SUPER`, sin acceso a otras bases.
- Prohibido usar `root`, la cuenta de la aplicación o credenciales de Odoo/Cal.com/PostgreSQL.
- Permisos de BD propuestos para el snapshot: `SELECT` en el esquema de mundo y, si se necesita, vistas de catálogo; sin `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ALTER`, `TRIGGER`, `EVENT`, `EXECUTE`, `FILE` ni `GRANT OPTION`.

### 3.2 Controles de consulta

Aunque el usuario de BD sea de solo lectura, la herramienta aplica defensa en profundidad:

1. Solo una sentencia por llamada.
2. Solo `SELECT`, `EXPLAIN` o `SHOW`/`DESCRIBE`; el SQL se valida con parser, no solo con expresiones regulares.
3. Lista blanca de tablas/vistas/columnas; bloqueo de tablas de cuentas, sesiones, tokens, correo, TOTP y logs de auditoría.
4. Bloqueo de `INTO OUTFILE`, `INTO DUMPFILE`, `LOAD_FILE`, `SLEEP`, `BENCHMARK`, `GET_LOCK`, funciones de sistema, subconsultas a esquemas prohibidos, `FOR UPDATE`/`LOCK IN SHARE MODE`.
5. Límite de filas (p. ej. 500 por defecto, máximo 2.000) y timeout (p. ej. 5 s) configurables; el entorno local evita impacto en producción.
6. Transacción de solo lectura y registro de cada consulta.
7. Las herramientas de dominio (Quest MCP, etc.) usan consultas predefinidas y parametrizadas en lugar de SQL libre.

### 3.3 Snapshots y saneado

- El operador exporta el snapshot desde el laboratorio o desde un backup autorizado, lo cifra y lo transfiere por un canal seguro.
- Antes de restaurarlo en el PC se eliminan o enmascaran: hashes de contraseñas, `sessionkey`, TOTP, emails, IPs de jugadores, tickets y cualquier dato personal.
- Preferiblemente el snapshot de MCP no incluye la BD `auth` completa; si se necesita información estructural, se usa un esquema vacío o vistas de catálogo.
- Los logs se truncan/redactan antes de entrar al índice.
- Los datos de cliente (DBC, mapas, MPQ) no se envían al modelo ni se indexan; Core/Quest MCP trabajan con código y BD, no con recursos propietarios.
- Los snapshots locales tienen fecha de caducidad y borrado seguro; no se suben a GitHub, GHCR ni servicios públicos.
- Toda salida de MCP puede acabar en el contexto del modelo de IA contratado; aplicar minimización de datos y no incluir PII ni material propietario innecesario.

### 3.4 Protección frente a prompt injection

- El contenido de BD, nombres de misiones, chats y logs puede contener texto malicioso o engañoso; se trata siempre como **datos no confiables**.
- Los servidores MCP presentan los datos en campos estructurados y delimitados; el system prompt de OpenCode indica que nunca se sigan instrucciones encontradas en esos datos.
- Los MCP no implementan herramientas genéricas de ejecución de shell ni de escritura SQL.
- Las operaciones con efectos (crear rama, escribir parche, ejecutar tests) están acotadas y auditadas; push/merge/deploy nunca están disponibles.

---

## 4. Flujo de trabajo con OpenCode

```text
1. Persona actualiza el snapshot local (BD/logs) desde laboratorio.
2. OpenCode consulta Logs MCP/Database MCP/Quest MCP/Core MCP en solo lectura.
3. La IA formula hipótesis y cita evidencia (IDs, tablas, líneas, logs).
4. Si propone un cambio:
   - Git MCP crea rama local y parche;
   - Testing MCP ejecuta build/tests locales;
   - la persona revisa el diff, ejecuta QA de laboratorio y decide.
5. La persona crea la PR/push y aprueba el merge/release.
6. Tras el despliegue en laboratorio, los nuevos logs/resultados se exportan y se repite.
```

- La IA puede explicar y priorizar, pero **no sustituye** la reproducción ni la prueba humana.
- Cada conclusión debe distinguir `Verificado`, `Parcialmente verificado`, `Roto` y `Pendiente de auditoría`.
- No se permite que un MCP modifique producción, ejecute SQL de escritura, acceda a root, lea el socket de Docker o use la API de Coolify en la fase inicial.

---

## 5. Dependencias previstas

| Componente | Dependencia orientativa | Decisión pendiente |
|---|---|---|
| Runtime MCP | Python 3.12+ o Node.js LTS con SDK MCP oficial | Elegir un runtime único para reducir superficie |
| Protocolo | SDK MCP, transporte stdio | Versión fijada en implementación |
| DB local | MySQL 8.0 en contenedor desechable o cliente compatible con la copia | No reutilizar BD del VPS |
| Driver/parser SQL | Driver MySQL + parser SQL (p. ej. sqlglot/sqlparse) | Validar capacidades antes de elegir |
| Código | `git`, `ripgrep`, `clangd`/indexador, `compile_commands.json` | Generar índice en PC, no en VPS |
| Logs | Parser propio del formato del core + reglas de redacción | Validar formatos de Auth/World/DB/CI |
| Pruebas | Runner local/sandbox, generador de reportes JSON/JUnit | Se definirá con el harness de QA |
| Secretos locales | Almacén del sistema operativo o variables del proceso, nunca en Git | Definir en implementación |
| OpenCode | Configuración **del proyecto**, no global, con permisos restrictivos | Requiere autorización antes de tocar configuración |

Todas las dependencias se instalarán con versiones fijadas y revisión de procedencia. No se instalan en esta fase.

---

## 6. Conexión remota futura (solo diseño)

La conexión remota no forma parte de la implementación inicial. Si más adelante se necesita lectura casi en tiempo real:

| Opción | Descripción | Valoración |
|---|---|---|
| **A. Snapshot periódico** | Exportar backup/logs de forma programada y traerlos al PC | **Preferida** por bajo riesgo y cero puertos nuevos; latencia de minutos/horas |
| **B. Gateway de solo lectura** | Contenedor pequeño en red interna que expone únicamente vistas/consultas predefinidas a través de un túnel SSH/VPN existente, con límites y auditoría | Solo con revisión de seguridad y autorización; requiere cambios en VPS |
| **C. Túnel directo a MySQL** | Publicar MySQL en loopback y reenviar por SSH | **No recomendada**; amplía superficie y da demasiado privilegio al cliente |

Si se elige B en el futuro: usuario de BD dedicado y restringido, sin acceso a tablas sensibles, límites de CPU/memoria (p. ej. 0,05 CPU/64 MiB, a validar), red interna aislada, autenticación fuerte, sin root, sin Docker socket, registro de auditoría y aprobación humana. No se modifica SSH, firewall ni configuración de red sin autorización.

---

## 7. Amenazas y mitigaciones

| Amenaza | Mitigación |
|---|---|
| Prompt injection en nombres de misiones, chats o logs | Tratar contenido como datos; herramientas sin shell/SQL libre; instrucciones del sistema; revisión humana |
| Fuga de credenciales de producción | MCP nunca recibe credenciales de producción; snapshots saneados; secretos locales fuera de Git |
| SQL destructivo o consulta costosa | Usuario local `SELECT`; parser y lista blanca; timeout; límite de filas; sin acceso a producción |
| Exfiltración de datos de jugadores o material propietario | Excluir/redactar PII; no indexar archivos de cliente; minimizar contexto enviado al modelo |
| Cambios no aprobados | Git MCP solo ramas/parches locales; sin push/merge/deploy; revisión humana |
| Cadena de suministro de MCP/dependencias | Versiones fijadas, revisión de código, ejecución con usuario sin privilegios, sin red salvo localhost |
| Exceso de confianza en la IA | Evidencia obligatoria; estados QA estrictos; bots no equivalen a humanos |
| Acceso excesivo desde el PC | Ejecutar MCP con usuario del sistema dedicado, sin claves SSH de producción ni tokens de Coolify; sandbox cuando sea posible |

---

## 8. Hoja de ruta propuesta (no ejecutada)

| Fase | Entregable | Salida |
|---|---|---|
| M0 | Contrato de snapshot saneado y exportación manual de BD/logs | Snapshot reproducible sin PII |
| M1 | Database MCP y Git MCP locales de solo lectura | Consultas de esquema y revisión de código locales |
| M2 | Quest, Core, Logs y Testing MCP | Diagnóstico asistido con evidencia y pruebas locales |
| M3 | Sincronización periódica de snapshots | Actualización cómoda sin tocar el VPS |
| M4 (opcional) | Evaluación de gateway remoto de solo lectura | Solo si M3 no basta y con aprobación de seguridad |

**Criterio de salida de M1:** una consulta de ejemplo devuelve una tabla de misión y sus NPC sin que el MCP pueda ejecutar escritura ni acceder a tablas de cuentas. **Criterio de M2:** un diagnóstico de misión rota enlaza tablas, script C++, log y test propuesto, y un humano puede reproducirlo.

**Estado actual:** nada implementado; sin configuración de OpenCode modificada; sin MCP en ejecución.
