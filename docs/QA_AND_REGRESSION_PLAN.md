# Plan de QA y regresión — WoW MoP 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Diseño de Fase 0 — ninguna prueba funcional ejecutada** |
| Fecha | 2026-12-19 |
| Objetivo | Definir un sistema de calidad verificable para el core, la base de datos, el despliegue y las regresiones, sin confundir ausencia de pruebas con fallo |
| Gobierno | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) · [`PROJECT_SPEC.md`](PROJECT_SPEC.md) · [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) · [ADR-007](adr/ADR-007-politica-qa-aprobacion-humana.md) |
| Documento principal | [`WOW_MOP_548_TECHNICAL_PLAN.md`](WOW_MOP_548_TECHNICAL_PLAN.md) |
| Relacionados | [`MCP_ARCHITECTURE.md`](MCP_ARCHITECTURE.md) · [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md) · [`RISK_REGISTER.md`](RISK_REGISTER.md) |

> En esta fase no existe código del servidor en el proyecto local, no hay entorno de laboratorio desplegado y no se ejecutó ninguna prueba de juego. Todo resultado funcional es **pendiente de auditoría**.

---

## 1. Evidencia disponible y sus límites

### Verificado remotamente durante la auditoría

| Evidencia | Qué demuestra | Qué NO demuestra |
|---|---|---|
| CI del core `Legends-of-Azeroth/...-5.4.8`: runs `50473927321` (GCC), `50473927335` (Clang) y `50473927319` (macOS arm64) en `success` el 2026-12-19 | El código de `master` compila y `authserver --version` / `worldserver --version` se ejecutan en x64 Linux y macOS arm64 | Que compile en Linux ARM64, que arranque con BD, que el juego funcione |
| Workflows del core: compilación, instalación y `--version` | Existe una base mínima de CI | No se observó suite unitaria ni funcional en los workflows |
| Workflow de BD del fork `1LineAtaTime` sobre `mysql:8.0` | Hay experiencia aplicando actualizaciones SQL en un job | No es nuestro código, no es ARM64 y no prueba gameplay |
| README de `quietpatcher`: walkers, BotLife y cifras de misiones/mazmorras | Existen herramientas y metodología de prueba por ruta de jugador | Las cifras son afirmaciones no auditadas por nosotros; no equivalen a prueba humana ni a nuestro entorno |

### No verificado / no ejecutado

- Compilación ARM64 Linux e imagen Docker ARM64.
- Arranque real de AuthServer/WorldServer con base de datos y datos privados.
- Cualquier prueba de login, mundo, misión, hechizo, combate, loot, mazmorra, evento, persistencia o carga.
- Cualquier rendimiento o número de jugadores concurrentes.

---

## 2. Taxonomía de estados

| Estado | Definición | Requisito para usarlo |
|---|---|---|
| **Verificado** | Comportamiento comprobado en nuestro entorno con evidencia reproducible | Enlace a ejecución/log, commit y versión de datos; pasó el criterio de aceptación; revisión |
| **Parcialmente verificado** | Se comprobó una parte del flujo o en otro entorno/plataforma | Declarar exactamente qué parte falta (p. ej. “compila en macOS arm64, no en Linux ARM64”) |
| **Roto** | Fallo reproducido en nuestro entorno con comportamiento incorrecto o crash | Pasos mínimos, resultado esperado vs. real, log/traza y versión |
| **Pendiente de auditoría** | No se ha probado o falta evidencia suficiente | Es el estado por defecto; **no implica que esté defectuoso** |

### Reglas de lenguaje y evidencia

1. Una misión o sistema **no probado** se reporta como `Pendiente de auditoría`, nunca como roto ni como funcional.
2. Un resultado de bot/walker se etiqueta como **prueba automatizada sintética**, no como “verificado por jugador humano”.
3. Una prueba humana es necesaria para declarar `Verificado` en experiencia de juego (interacción real, movimiento percibido, cadenas complejas, mazmorras, eventos).
4. Un bot que completa una misión no demuestra que un jugador pueda completarla por la interfaz; puede usar rutas o créditos distintos. Por eso se valora la “ruta de jugador” de los walkers, pero sigue siendo automatización.
5. Cada resultado debe registrar: fecha UTC, commit SHA, digest de imagen, versión de BD/actualizaciones aplicadas, snapshot de datos, entorno y logs saneados.
6. Un test que no se ejecutó no se marca como pasado por inferencia.

### Cómo se clasificarían los datos actuales

- `Verificado` (solo build upstream): compilación x64 y macOS arm64 + `--version` en los runs citados.
- `Parcialmente verificado`: ARM64 (macOS arm64 sí, Linux ARM64 no; Docker no); base SQL (archivos presentes, importación no probada).
- `Roto`: **ninguno reproducido por nosotros**. Los issues abiertos del upstream son reportes de terceros, no fallos reproducidos en nuestro entorno.
- `Pendiente de auditoría`: todo el QA funcional, de arranque real, persistencia, seguridad de despliegue y carga.

---

## 3. Arquitectura de calidad

### 3.1 Entornos

| Entorno | Propósito | Datos | Reglas |
|---|---|---|---|
| **CI de compilación (GitHub)** | Compilar ARM64, verificar ELF/`ldd`/`--version`, construir imagen y smoke de imagen | Sin datos de cliente; sin BD de mundo | Sin secretos en PR; sin publicación no autorizada |
| **Laboratorio aislado (futuro)** | Arranque real, importación de BD, pruebas funcionales y de persistencia | BD desechable, cuentas/personajes de prueba, datos privados del cliente montados en solo lectura | Fuera de producción; puede ser un host de laboratorio o un entorno aislado autorizado; nunca mezclar con BD reales |
| **Alpha cerrada (futuro, VPS)** | Validación con usuarios autorizados y recogida de métricas | BD propia del proyecto, copias de seguridad | Solo tras preflight y autorización; límites de recursos; sin auto-deploy |
| **Producción (futuro)** | Servicio a jugadores | BD de producción y backups | Cambios solo por release aprobada; sin experimentos |

### 3.2 Capas de prueba

1. **Estática y build:** compilación, arquitectura, enlaces, imagen, licencias, datos prohibidos y secretos.
2. **Humo de arranque:** AuthServer escucha; WorldServer carga BD y datos hasta estado listo; sin crashes; apagado controlado.
3. **Protocolo/integración:** login, realmlist, entrada al mundo, movimiento, persistencia.
4. **Funcional:** misiones, cadenas, NPC, hechizos, combate, loot, economía, mazmorras, eventos.
5. **Regresión:** repetición reproducible de la matriz tras cada parche.
6. **Carga y soak:** rampa de concurrencia y estabilidad prolongada.
7. **Aceptación humana:** cliente real y revisión de experiencia.

### 3.3 Herramientas candidatas

| Herramienta | Origen | Uso propuesto | Estado |
|---|---|---|---|
| CI upstream (`--version`) | Core principal | Verificación mínima de binarios | Verificado en CI upstream; no ejecutado por nosotros |
| Playerbots | Fork `1LineAtaTime/LoA-Pandaria-Playerbots` | Bots de grupo, mazmorras, BG, arenas, chat; base para pruebas de carga sintéticas | Referencia; no integrado |
| BotLife + walkers | Fork `quietpatcher/...` | `.botlife walk add/remove/clear/status`: fijar bots a zona/cadena; `.botlife qt ...`: recorrer handlers de paquetes de jugador; `.botlife lfgtest`: mazmorras | Referencia; no integrado; requiere revisión de código y pruebas propias |
| Cliente headless / automatización de cliente | No identificado en los repositorios inspeccionados | Ejercitar el cliente real y el protocolo con mayor fidelidad | Pendiente de investigar; no asumir disponibilidad ni licencia |
| Orquestador de QA | A diseñar | Preparar BD/fixtures, lanzar escenarios, recoger logs y clasificar resultados | No implementado |

Advertencia sobre los comandos `.botlife`: son comandos de desarrollador en un fork de referencia. Si se integran, deben quedar restringidos a builds/realms de prueba y a RBAC de nivel adecuado; nunca habilitados en producción pública.

---

## 4. Matriz de pruebas

Todos los casos parten de un entorno de laboratorio limpio salvo indicación. La columna “Estado inicial” refleja la auditoría actual, no un resultado de ejecución.

### 4.1 Build, imagen y seguridad básica

| ID | Caso | Criterio de aceptación | Método | Estado inicial |
|---|---|---|---|---|
| QA-BLD-001 | Configurar y compilar core baseline en Ubuntu 24.04 ARM64 | CMake y build terminan con código 0; flags sin `-march=native`; log completo archivado | GitHub Actions `ubuntu-24.04-arm` / laboratorio | Pendiente de auditoría |
| QA-BLD-002 | Verificar binarios ARM64 | `file` = ELF 64-bit ARM aarch64; `ldd` sin `not found`; `authserver --version` y `worldserver --version` código 0 | Runner ARM64 | Parcialmente verificado solo en x64 Linux y macOS arm64 upstream; ARM64 pendiente |
| QA-BLD-003 | Construir y ejecutar imagen ARM64 | Imagen `linux/arm64`; smoke `--version` dentro del contenedor; sin datos propietarios ni secretos | Docker Buildx nativo | Pendiente de auditoría |
| QA-BLD-004 | Revisar imagen y cadena de suministro | SBOM/provenance generados; usuario no-root; sin `.git`, MPQ, DBC, mapas ni SQL world | Inspección de imagen, escáner | Pendiente de auditoría |

### 4.2 Servidor, autenticación y mundo

| ID | Caso | Criterio de aceptación | Método | Estado inicial |
|---|---|---|---|---|
| QA-SRV-001 | Inicio de AuthServer con BD limpia | Proceso estable; escucha 3724 interno; sin errores críticos de BD | Contenedor de laboratorio | Pendiente de auditoría |
| QA-SRV-002 | Inicio de WorldServer con BD y datos privados | Carga completa hasta estado listo en tiempo registrado; sin crash; logs sin errores críticos no justificados | Laboratorio | Pendiente de auditoría |
| QA-SRV-003 | Apagado y reinicio controlado | El proceso se detiene de forma controlada o se documenta el comportamiento real; no corrompe personajes; vuelve a arrancar | Laboratorio | Pendiente de auditoría |
| QA-SEC-001 | Exposición de puertos | Desde fuera solo responden los puertos de juego autorizados; MySQL, SOAP, RA y consola no accesibles | Escaneo autorizado desde exterior/laboratorio | Pendiente de auditoría |
| QA-AUTH-001 | Login con cuenta de prueba válida | Cliente/headless recibe realmlist y conecta al mundo; personaje visible | Cliente real o headless | Pendiente de auditoría |
| QA-AUTH-002 | Login inválido | Contraseña incorrecta rechazada; sin filtración de detalles; comportamiento de bloqueo conforme a configuración | Cliente/headless | Pendiente de auditoría |
| QA-WLD-001 | Creación/entrada de personaje | Personaje nuevo aparece en la localización inicial correcta con raza/clase/nivel esperados | Cliente real + headless | Pendiente de auditoría |
| QA-MOV-001 | Movimiento y navegación | Caminar/correr, giro, salto, transporte/teletransporte y colisión funcionan sin desincronización; sin caídas del servidor | Cliente real; caminos automáticos como apoyo | Pendiente de auditoría |

### 4.3 NPC, misiones, hechizos, combate y loot

| ID | Caso | Criterio de aceptación | Método | Estado inicial |
|---|---|---|---|---|
| QA-NPC-001 | Interacción con NPC | Gossip, menús, vendedor, entrenador y questgiver responden correctamente; opciones condicionadas respetan requisitos | Cliente real + `.botlife qt` si se integra | Pendiente de auditoría |
| QA-QST-001 | Aceptar, completar y entregar misión | Estados de misión correctos; objetivos de matar, recoger, usar objeto y hablar cuentan; recompensa se entrega una sola vez | Cliente real; walkers como apoyo | Pendiente de auditoría |
| QA-QST-002 | Cadenas de misiones y requisitos | Prerrequisitos, nivel, facción, condiciones, fases y continuaciones permiten/bloquean correctamente; sin saltos ni bloqueos | Cliente real + walkers; muestreo por zonas | Pendiente de auditoría |
| QA-QST-003 | Misiones con scripts/vehículos/escoltas/eventos | La misión se puede completar por la ruta del jugador y no solo por crédito directo de bot | Cliente real; `.botlife qt` como apoyo | Pendiente de auditoría |
| QA-SPL-001 | Aprender y usar hechizos/talentos | Aprender en entrenador, talentos, acción en barra, recurso, GCD, cooldown y efecto correctos según clase | Cliente real + headless | Pendiente de auditoría |
| QA-CBT-001 | Combate básico y muerte | Daño cuerpo a cuerpo/distancia/hechizo, curación, aggro, muerte, liberación y reaparición funcionan sin crash | Cliente real + headless | Pendiente de auditoría |
| QA-LOT-001 | Loot de criatura y objeto | Loot normal, dinero, ítems de misión y reparto en grupo funcionan; sin ítems duplicados ni pérdidas | Cliente real | Pendiente de auditoría |
| QA-ECO-001 | Economía básica | Compra/venta, correo, banco y subasta básica conservan ítems/dinero correctamente | Cliente real | Pendiente de auditoría |
| QA-PRO-001 | Profesiones | Aprender profesión, fabricar/recoger y subir habilidad funciona y persiste | Cliente real | Pendiente de auditoría |

### 4.4 Mazmorras, eventos, persistencia y regresión

| ID | Caso | Criterio de aceptación | Método | Estado inicial |
|---|---|---|---|---|
| QA-DGN-001 | Entrada y salida de mazmorra | Cola/entrada, asignación de instancia, salida y reintento funcionan | Cliente real + bots de grupo en laboratorio | Pendiente de auditoría |
| QA-DGN-002 | Encuentros de mazmorra | Al menos una muestra representativa de jefes ejecuta fases, habilidades y recompensas; sin crash ni bloqueo | Cliente real; bots como apoyo, no como única prueba | Pendiente de auditoría |
| QA-EVT-001 | Eventos y scripts de mundo | Inicio, fases, respawn y finalización de eventos/scripts seleccionados funcionan; sin errores en logs | Laboratorio con reloj/fases controladas si es posible | Pendiente de auditoría |
| QA-PER-001 | Persistencia de personajes | Logout/login conserva nivel, equipo, inventario, misiones, dinero, habilidades y posición | Cliente real + consultas de solo lectura al snapshot | Pendiente de auditoría |
| QA-PER-002 | Persistencia tras reinicio del servidor | Tras apagado/arranque controlado, los personajes y el mundo conservan el estado esperado; sin pérdida ni duplicación | Laboratorio | Pendiente de auditoría |
| QA-REG-001 | Regresión tras parche | Cada cambio se somete a build, smoke y matriz de regresión definida; resultados comparados con la línea base | Pipeline de QA | Pendiente de auditoría |
| QA-PERF-001 | Soak/carga | Ejecución estable con la rampa y umbrales aprobados; métricas y logs archivados | Laboratorio; ver plan técnico sección 17 | Pendiente de auditoría |

---

## 5. Criterios de aceptación por nivel

### Nivel 0 — Build

- Compila sin errores en ARM64 con las opciones aprobadas.
- Binarios AArch64, sin bibliotecas faltantes, `--version` correcto.
- Imagen ARM64 sin secretos ni datos prohibidos.
- Cualquier fallo bloquea la publicación de imagen.

### Nivel 1 — Humo de laboratorio

- AuthServer y WorldServer arrancan con BD limpia y datos privados.
- No hay crash ni OOM en una ventana inicial acordada (p. ej. 15–30 minutos) y los logs no muestran errores críticos.
- Un login de prueba y entrada al mundo funcionan.
- Se registra el tiempo de arranque como línea base; no se fija un máximo arbitrario antes de medir.

### Nivel 2 — Funcional

- Cada caso de la matriz tiene evidencia y resultado explícito.
- Un caso solo es `Verificado` si cumple todos sus pasos y no deja errores críticos en logs.
- Para misiones/cadenas, mazmorras y eventos se exige muestra humana además de bots/walkers.
- Los bugs encontrados pasan a estado `Roto` con reproducción y se corrigen en rama propia con prueba de regresión.

### Nivel 3 — Release

- Cero fallos críticos abiertos; los no críticos están clasificados y aceptados por el responsable.
- Regresión completa en verde.
- Backup y restauración verificados.
- Aprobación humana registrada.

---

## 6. Estrategia de regresión por parche

```text
Cambio propuesto (PR)
   │
   ├─ 1. Clasificar: build / C++ core / script / SQL / configuración / documentación
   ├─ 2. CI: compilar ARM64 + estático + tests específicos
   ├─ 3. Laboratorio: imagen nueva + snapshot de BD limpio y restaurado
   ├─ 4. Smoke + prueba objetivo del cambio
   ├─ 5. Regresión de la matriz afectada (+ matriz completa en releases)
   ├─ 6. Comparar logs/métricas con línea base
   ├─ 7. Resultado: Verificado / Roto / Pendiente; nunca “verificado por compilar”
   └─ 8. Aprobación humana → merge/release
```

Reglas:

1. **SQL:** todo cambio de datos/esquema se prueba primero en una BD desechable creada desde cero y en una copia restaurada de la versión anterior. Registrar si el update es idempotente y su efecto. El core principal ignora `sql/**` en CI (`paths-ignore`), por lo que el CI de compilación **no** valida SQL; el QA de BD es obligatorio.
2. **C++/scripts:** pruebas específicas más smoke; si toca un sistema compartido (hechizos, combate, movimiento, quests), ampliar a los flujos relacionados.
3. **Integración de forks:** cada backport requiere justificación, autoría/licencia, prueba de regresión y revisión; no sincronizar ramas completas sin auditoría.
4. **Datos privados:** nunca usar la BD de producción para probar parches. Restaurar un backup saneado en laboratorio si hace falta reproducción.
5. **Baseline:** conservar los resultados de la última versión aprobada para comparar.
6. **Rollback:** si la regresión falla, no se publica; si ya está en alpha, volver al digest anterior y restaurar BD si hubo migración.

---

## 7. Gestión de datos y fixtures de prueba

- Base de datos desechable creada desde cero con el procedimiento aprobado.
- Snapshot inicial (“fixture base”) después de importar el esquema y crear cuentas/personajes de prueba.
- Restauración del fixture antes de cada ejecución completa para que los resultados sean comparables.
- Cuentas de prueba con credenciales aleatorias de laboratorio, nunca cuentas reales; no incluir datos personales.
- Logs y dumps saneados antes de compartirlos: quitar contraseñas, tokens, correos, IPs y datos de cuentas.
- Prohibido subir a GitHub/GHCR/artifacts: MPQ, DBC, mapas, mallas, SQL world con datos de Blizzard, dumps de personajes reales.
- Retención de artifacts de QA acorde con privacidad; los logs públicos de CI no deben contener información sensible.

---

## 8. Plantilla de resultado de prueba

```text
ID: QA-...
Título:
Estado: Verificado | Parcialmente verificado | Roto | Pendiente de auditoría
Commit:
Imagen (digest):
BD / snapshot / actualizaciones:
Entorno:
Pasos ejecutados:
Resultado esperado:
Resultado obtenido:
Evidencia (logs, capturas, salida de comandos):
Fecha UTC:
Revisor:
Observaciones / riesgos residuales:
```

Un resultado sin evidencia verificable no puede pasar a `Verificado`.

---

## 9. Relación con MCP y automatización

- El futuro **Testing MCP** solo orquestará builds y pruebas en el PC/laboratorio autorizado y leerá resultados; no tendrá acceso de escritura a producción ni podrá desplegar.
- La automatización debe producir reportes estructurados (JSON/JUnit o equivalente) y adjuntar logs; el MCP puede resumirlos, pero no sustituir la evidencia.
- Las pruebas de carga con bots deben etiquetarse como sintéticas y no presentarse como jugadores humanos.
- La aprobación de cambios y releases sigue siendo humana.

---

## 10. Estado actual y próximos pasos

- **Pruebas ejecutadas en esta fase:** ninguna.
- **Comando de tests del proyecto:** no existe; el proyecto local solo contiene documentación. No se inventa un comando como si ya funcionara. En la fase de implementación se definirá un comando único de QA tras crear el harness.
- **Entorno de laboratorio:** no existe todavía.
- **Datos privados de cliente:** no disponibles en el proyecto local por diseño.

Próximos pasos, una vez aprobados:

1. Obtener el primer build ARM64 y la imagen (Fases 2–3).
2. Preparar laboratorio aislado con MySQL 8.0 dedicado, datos privados y fixture base.
3. Ejecutar humo mínimo y registrar línea base.
4. Evaluar e integrar de forma selectiva (o reproducir de forma independiente) las herramientas de walkers/Playerbots que se aprueben.
5. Completar la matriz funcional y la regresión antes de cualquier alpha en el VPS.
