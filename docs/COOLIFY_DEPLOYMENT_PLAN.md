# Plan de despliegue futuro en Coolify — WoW MoP 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Diseño de Fase 0 — no ejecutado; gobierno en [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) y [`PROJECT_SPEC.md`](PROJECT_SPEC.md)** |
| Fecha | 2026-12-19 |
| Objetivo | Definir cómo desplegar de forma aislada AuthServer, WorldServer y MySQL dedicado en el VPS con Coolify, protegiendo los servicios existentes de The Nexus |
| Premisa | Coolify y Docker ARM64 ya están operativos en el VPS según el encargo; no se accedió al VPS para auditarlo |
| ADR aplicables | [ADR-005](adr/ADR-005-despliegue-aislado-coolify.md), [ADR-008](adr/ADR-008-proteccion-servicios-the-nexus.md) |
| Documento principal | [`WOW_MOP_548_TECHNICAL_PLAN.md`](WOW_MOP_548_TECHNICAL_PLAN.md) |
| Relacionados | [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md) · [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md) · [`RISK_REGISTER.md`](RISK_REGISTER.md) |

> **Prohibición vigente:** en esta fase no se crea ningún proyecto, stack, contenedor, volumen, base de datos, secreto, regla de red ni cambio en Coolify. Este documento no autoriza ninguna acción sobre el VPS.

---

## 1. Principios no negociables

1. **Cero impacto en servicios existentes:** Coolify, Odoo, PostgreSQL, Cal.com, webs de clientes y cualquier otro contenedor actual tienen prioridad absoluta.
2. **Aislamiento completo:** proyecto, red, volúmenes, base de datos, usuarios y secretos exclusivos para WoW.
3. **Sin cambios globales:** no modificar la configuración global de Docker ni de Coolify, no reiniciar contenedores ajenos, no borrar imágenes/volúmenes/contenedores, no ejecutar `prune`.
4. **Sin reutilización de BD:** prohibido usar las bases de Odoo, Cal.com o PostgreSQL, o compartir usuarios/credenciales.
5. **Sin despliegue público:** primero laboratorio, luego alpha cerrada, solo después apertura pública con criterios de capacidad.
6. **Cambios manuales y autorizados:** auto-deploy desactivado para producción; imagen fijada por digest; backup previo y rollback probado.
7. **Datos de cliente fuera de Git y GHCR:** DBC, MPQ, mapas, mallas y SQL world con datos propietarios solo en volúmenes privados.
8. **Sin secretos en texto plano:** ni en el repositorio, ni en documentos, ni en compose, ni en logs.

---

## 2. Prerrequisitos e información a confirmar antes de cualquier acción

| Dato | Por qué se necesita | Estado |
|---|---|---|
| Versión exacta de Coolify y de Docker instalados | Validar soporte de stacks, healthchecks, secretos, límites y publicación TCP cruda | No verificado |
| Proyecto/servidor Coolify y mecanismo de secretos disponible | Diseñar variables y despliegue sin tocar configuración global | No verificado |
| CPU, RAM y disco libres reales del host, y uso actual de los servicios | Evitar contención y llenado de disco | No verificado |
| Puertos 3724/TCP y 8085/TCP (o alternativos) libres en el host y alcanzables | El juego usa TCP crudo, no solo HTTP | No verificado |
| Mecanismo de exposición TCP sin Traefik HTTP | Coolify/Traefik está orientado a HTTP; hay que confirmar cómo se publican puertos TCP crudos | **Riesgo abierto** |
| IP pública/FQDN del reino y política de acceso | Configurar `realmlist` y restringir la alpha cerrada | No decidido |
| Destino de backups fuera del VPS y cifrado | Backup independiente y restaurable | No decidido |
| Imagen ARM64 de GHCR y su digest | Despliegue reproducible | No existe todavía |
| Procedimiento aprobado de importación de BD | Evitar pérdida o mezcla de datos | Diseñado en este documento, no ejecutado |

---

## 3. Arquitectura objetivo

```text
                         Internet / clientes autorizados
                                      │
                     TCP 3724 (auth)  │  TCP 8085 o puerto acordado (world)
                                      ▼
                ┌───────────────────────────────────────────┐
                │ VPS Oracle ARM64 — Coolify (proyecto      │
                │ aislado "wow-mop-548")                    │
                │                                           │
                │  ┌──────────────┐   ┌────────────────┐    │
                │  │ AuthServer   │   │ WorldServer    │    │
                │  │ 0.25 CPU     │   │ 1.00 CPU       │    │
                │  │ 256 MiB      │   │ 2560 MiB       │    │
                │  └──────┬───────┘   └───────┬────────┘    │
                │         │ red interna         │             │
                │         └─────────┬───────────┘             │
                │                   ▼                         │
                │         ┌───────────────────┐               │
                │         │ MySQL 8.0 dedicado│               │
                │         │ 0.50 CPU / 1024MiB│               │
                │         │ sin puerto público│               │
                │         └─────────┬─────────┘               │
                │                   ▼                         │
                │           volumen wow-db                    │
                │                                           │
                │  Auth/World: configs por secreto,           │
                │  /opt/wow/data RO (volumen privado),        │
                │  logs en volúmenes separados                │
                └───────────────────────────────────────────┘
```

- La red del proyecto no comparte servicio con las aplicaciones existentes.
- Solo AuthServer y WorldServer tienen puertos publicados; MySQL no.
- SOAP (7878), consola remota (3443) y consola interactiva no se publican.

---

## 4. Servicios del stack

| Servicio | Imagen / ejecutable | CPU máx. tentativa | Memoria máx. tentativa | Puertos | Volúmenes |
|---|---|---:|---:|---|---|
| `authserver` | GHCR ARM64 fijada por digest; `/opt/wow/bin/authserver` | 0.25 | 256 MiB | 3724/TCP interno y publicado | logs auth; config secreta |
| `worldserver` | Misma imagen GHCR; `/opt/wow/bin/worldserver` | 1.00 | 2560 MiB | 8085/TCP interno y publicado (o puerto acordado) | logs world; datos RO; config secreta |
| `mysql` | `mysql:8.0.x` oficial ARM64 fijado por digest | 0.50 | 1024 MiB | 3306 solo red interna | `wow-db` |
| Overhead | — | — | 256 MiB de margen | — | — |

Los valores son **límites máximos de laboratorio**, no reservas. Si WorldServer no cabe en 2.5 GiB o el host muestra presión, se detiene la prueba y se replantea el presupuesto; no se amplía sin autorización.

### Orden de arranque

1. `mysql` sana (`mysqladmin ping` interno o comprobación equivalente).
2. `authserver` inicia y escucha 3724.
3. `worldserver` inicia cuando la BD esté disponible; su `start_period` debe ser amplio porque la carga inicial tarda.
4. No hay más de una réplica de ninguno de los tres servicios.

---

## 5. Red, puertos y exposición

- **Red interna del proyecto:** `authserver`, `worldserver` y `mysql` se comunican por nombre de servicio DNS interno.
- **MySQL:** sin `ports:` publicados; solo alcanzable desde la red del stack. No montar en la red de Odoo, Cal.com ni otras aplicaciones.
- **AuthServer:** 3724/TCP necesario para el cliente. Publicar solo si se autoriza la apertura; para alpha cerrada, restringir por firewall/VPN o acceso de origen si se aprueba.
- **WorldServer:** 8085/TCP o puerto alternativo; debe coincidir con la columna `port` de `realmlist` y con el puerto anunciado al cliente. No asumir que el puerto por defecto está libre.
- **SOAP:** `SOAP.Enabled=0` propuesto. Si se activa, permanece interno, con credenciales fuertes y sin puerto publicado.
- **Consola remota:** `Ra.Enable=0`.
- **Consola interactiva:** `Console.Enable=0` en contenedor salvo necesidad operativa; los logs van a los volúmenes.
- **Coolify/Traefik:** no asumir que el proxy HTTP pueda publicar TCP crudo de juego. Antes de implementar hay que verificar en la versión instalada si se usan puertos directos del contenedor o si hace falta otro mecanismo; cualquier cambio de proxy, firewall, DNS o puertos requiere autorización.
- **Cambios de red prohibidos en Fase 1:** no se abre ningún puerto, no se modifica `ufw`/`iptables`/Cloudflare/OCI, no se toca SSH.

---

## 6. Configuración y secretos

El core lee archivos `.conf`, no variables de entorno nativas. La estrategia futura es una plantilla de configuración renderizada al arrancar por un entrypoint propio (a implementar y probar en su fase) o archivos montados desde el gestor de secretos de Coolify. **No se ha decidido ni implementado el mecanismo exacto**; la capacidad real de la versión de Coolify debe verificarse.

### Claves relevantes

| Servicio | Clave | Valor objetivo |
|---|---|---|
| AuthServer | `LoginDatabaseInfo` | `mysql;3306;<usuario_auth>;<secreto>;auth` |
| AuthServer | `RealmServerPort` | `3724` |
| AuthServer | `BindIP` | `0.0.0.0` dentro del contenedor (necesario para el puerto publicado) |
| AuthServer | `LogsDir` | `/var/lib/wow/logs` |
| AuthServer | `Updates.EnableDatabases` | `0` (actualizaciones manuales controladas) |
| WorldServer | `LoginDatabaseInfo`, `WorldDatabaseInfo`, `CharacterDatabaseInfo` | Host `mysql`, puerto `3306`, BD `auth`, `world`, `characters` y usuarios respectivos |
| WorldServer | `WorldServerPort` | `8085` o puerto acordado |
| WorldServer | `BindIP` | `0.0.0.0` dentro del contenedor |
| WorldServer | `DataDir` | `/opt/wow/data` (volumen de solo lectura) |
| WorldServer | `LogsDir` | `/var/lib/wow/logs` |
| WorldServer | `Updates.EnableDatabases` | `0` (no autoactualizar en caliente) |
| WorldServer | `SOAP.Enabled`, `Ra.Enable`, `Console.Enable` | `0` en la configuración inicial |
| WorldServer | `PlayerbotsDatabaseInfo` | No definir en producción inicial; solo laboratorio con Playerbots aprobado |

**Formato de conexión:** el core usa cadenas separadas por `;`. Las contraseñas generadas no deben contener `;` ni caracteres que rompan el parser. Se generarán aleatorias, largas y alfanuméricas/seguras para ese formato.

### Secretos y usuarios de BD

- Secreto de root de MySQL solo para inicialización/mantenimiento; no se inyecta en AuthServer ni WorldServer.
- Usuarios de aplicación distintos de root y con privilegios mínimos:
  - `wow_auth`: acceso a `auth` para AuthServer.
  - `wow_world`: acceso a `auth`, `world` y `characters` según las necesidades reales de WorldServer; validar permisos exactos en QA y reducir al mínimo.
- Un usuario de migraciones separado para importar/actualizar SQL, usado solo en ventanas de mantenimiento.
- Secretos gestionados por Coolify o archivos privados con permisos restringidos; nunca en Git, imágenes, capturas, logs ni documentación.
- Rotación documentada y procedimiento de actualización de secreto + reinicio controlado del servicio afectado.

### `realmlist`

- La tabla `realmlist` de la BD `auth` debe apuntar al FQDN/IP público y al puerto de WorldServer elegido.
- No usar `127.0.0.1` ni el nombre interno del contenedor como dirección anunciada al cliente.
- No confundir la dirección anunciada con la dirección de escucha interna (`BindIP=0.0.0.0`).

---

## 7. Volúmenes y persistentes

| Volumen | Uso | Permisos / notas |
|---|---|---|
| `wow-db` | Datos de MySQL (`auth`, `characters`, `world`) | Escribible solo por MySQL; backup obligatorio |
| `wow-data` | DBC, mapas, vmaps, mmaps y recursos privados del cliente | Montado **solo lectura** en WorldServer; nunca en Git/GHCR; copia desde fuente privada confiable |
| `wow-config` o secretos montados | Configuraciones renderizadas | Solo lectura; secretos con permisos restringidos |
| `wow-logs-auth` | Logs de AuthServer | Escribible por `wow`; rotación y retención |
| `wow-logs-world` | Logs de WorldServer | Escribible por `wow`; rotación y retención |
| `wow-backup-staging` (opcional) | Staging temporal para dumps | No es un backup por sí mismo; copia fuera del VPS |

- No usar bind mounts a directorios globales de Coolify/Docker ni rutas compartidas con otros proyectos.
- No almacenar backups únicamente en un volumen del mismo VPS.
- Los datos de cliente son privados y pesados; no se copian a imágenes, artifacts de CI ni repositorios.

---

## 8. Inicialización de la base de datos (procedimiento futuro)

> Este procedimiento se ejecutará solo en un contenedor MySQL nuevo y vacío, tras aprobación. No se ejecuta ahora.

### 8.1 Decisión de versión

- **MySQL 8.0.x oficial ARM64**, fijado por digest.
- No usar MySQL 8.4/9.x ni MariaDB sin una validación específica: el README del core declara 5.7 / 8.0–8.1 y el CI del fork de Playerbots usa `mysql:8.0`.
- No usar la imagen `latest`.
- No reutilizar el MySQL de Odoo ni instalar MySQL en el host.

### 8.2 Secuencia

1. **Preparar el contenedor vacío** con volumen `wow-db` nuevo y sin puerto público. Configurar `character_set_server=utf8mb4` y parámetros de memoria conservadores dentro del propio contenedor, sin tocar configuración global del host.
2. **Crear bases dedicadas:** `auth`, `characters`, `world` (y `mop_playerbots` solo si en el futuro se aprueba Playerbots). No usar nombres de bases existentes de otros servicios.
3. **Importar el esquema base del core fijado:**
   - `sql/base/auth.sql`
   - `sql/base/characters.sql`
   El árbol verificado no contiene `sql/base/world*.sql`; la base `world` no debe inventarse.
4. **Obtener la base `world` desde el release upstream correspondiente** (`WDB20231230`/`WORLD_DB`), en descarga privada, verificando checksum y procedencia. El release tiene años respecto al HEAD actual, así que después hay que aplicar las actualizaciones incrementales.
5. **Inspeccionar el SQL antes de importarlo:** la issue upstream #205 reportó que el script de release contenía `CREATE DATABASE world_548`. No ejecutar el archivo a ciegas; adaptar una copia en staging para importar en la base `world` dedicada y revisar que no toque otras bases.
6. **Aplicar actualizaciones incrementales** de `sql/updates/` con el procedimiento que se valide (updater del core o ejecución controlada archivo por archivo), registrando nombre, hash, orden, duración y errores. Comprobar tablas `updates`/`updates_include`.
7. **Crear usuario de prueba con privilegios mínimos**, nunca `root/root`. Insertar la fila de `realmlist` con la dirección pública y el puerto elegido.
8. **Validar** con consultas de conteo, arranque de AuthServer/WorldServer y smoke de login en laboratorio.
9. **Backup baseline inmediato** tras una inicialización correcta, antes de exponer nada.

### 8.3 Riesgos de la importación

- Mezclar base de release con actualizaciones puede fallar por cambios de esquema o datos; debe probarse en laboratorio antes del VPS.
- El actualizador automático del core (`Updates.EnableDatabases`) se deja desactivado en runtime; las actualizaciones serán procedimiento de mantenimiento con backup previo.
- MariaDB y MySQL 8.4/9.x no están cubiertos por la declaración del core; cualquier cambio de versión exige prueba de importación y regresión.
- La base `world` y los datos de juego no se publican en GitHub.

---

## 9. Recursos y protección de los servicios existentes

| Recurso | Límite tentativo | Protección |
|---|---|---|
| CPU | 1.75 OCPU en total (caps por contenedor) | Sin reservas de CPU; el host conserva 4 OCPU compartidas; se mide throttling y latencia de servicios existentes |
| Memoria | 4 GiB total incluyendo overhead | Límites de cgroup por contenedor; medir presión del host; nunca asumir que el OOM queda aislado si el host ya está saturado |
| Disco | Sin cuota asignada aún | Medir espacio libre real, tamaño de BD/datos/logs y backups; definir umbral de alerta y margen |
| Red | Puertos 3724 y world | Solo los necesarios; sin MySQL/SOAP/RA públicos |
| Logs | Rotación por servicio | Retención acotada; no crecer sin límite en el disco compartido |

**Ventana de pruebas:** realizar las primeras cargas fuera del horario de mayor uso de The Nexus, con línea base de CPU/RAM/latencia de los servicios existentes y parada inmediata si hay degradación.

---

## 10. Backups independientes

| Elemento | Método propuesto | Frecuencia / retención tentativa | Verificación |
|---|---|---|---|
| MySQL (`auth`, `characters`, `world`) | Dump lógico consistente (`mysqldump --single-transaction` u opción validada), comprimido y cifrado, fuera del VPS | Diario; 14 diarios + 4 semanales + 3 mensuales como propuesta inicial | Restauración de prueba en laboratorio y comprobación de arranque |
| Configuración y secretos | Exportación cifrada del gestor o bóveda de secretos, nunca en Git | Tras cada cambio | Prueba de recuperación |
| Datos de cliente | Copia desde fuente privada original, con checksum | Bajo demanda | Verificación de integridad |
| Imágenes | GHCR por digest + registro del digest desplegado | Por release | Redespliegue de prueba |
| Pre-migración | Backup obligatorio antes de cualquier actualización SQL | Antes de cada cambio | Confirmar restauración antes de migrar |

- Cifrado en tránsito y en reposo; clave fuera del VPS.
- No ejecutar backup dentro de la ventana de mayor carga sin medir impacto de I/O.
- No considerar backup válido uno que nunca se ha restaurado.

---

## 11. Despliegue, actualización y rollback

### 11.1 Despliegue inicial (solo tras aprobación)

1. Preflight de solo lectura en el VPS con autorización expresa.
2. Crear proyecto/stack aislado en Coolify (manual).
3. Desplegar MySQL nuevo, inicializar BD y hacer backup baseline.
4. Desplegar AuthServer y WorldServer con imagen por digest y acceso restringido (alpha cerrada).
5. Ejecutar smoke y QA de arranque/login.
6. Confirmar que Odoo, PostgreSQL, Cal.com, webs y Coolify no muestran degradación.
7. Solo entonces decidir apertura progresiva.

### 11.2 Actualización

1. Aprobar release, leer notas y revisar migraciones SQL.
2. Backup obligatorio y verificación de restauración.
3. Programar ventana y congelar cambios de BD.
4. Detener WorldServer de forma controlada (verificar señales).
5. Aplicar migraciones con usuario de mantenimiento y registrar resultado.
6. Desplegar nueva imagen por digest; arrancar AuthServer/WorldServer.
7. Ejecutar smoke/QA; si falla, rollback.

### 11.3 Rollback

- **Solo imagen:** volver al digest anterior si el esquema de BD sigue siendo compatible.
- **Con migración de esquema:** no asumir rollback inverso; restaurar el backup pre-migración en un entorno aislado y verificar antes de sustituir.
- Conservar el digest anterior, la configuración anterior y el backup hasta que la release lleve tiempo estable.
- No borrar volúmenes ni imágenes antiguas para “hacer sitio” sin autorización y procedimiento.

---

## 12. Logs, monitorización y operación

- Logs separados para AuthServer, WorldServer, MySQL y build/CI; no publicar logs con contraseñas, tokens, IPs de jugadores ni datos personales.
- Rotación y retención; vigilar disco.
- Métricas mínimas: CPU/throttling, memoria/RSS, OOM, PSI, disco, red, disponibilidad de puertos, errores/crashes, latencia de BD.
- Alertas propuestas: OOM, caída de proceso, disco > umbral acordado, errores de conexión a BD, aumento de crashes.
- No usar la consola remota ni SOAP como mecanismo de administración expuesto; para emergencias, acceso controlado y auditado.
- No modificar el proxy ni el firewall globales para monitorización.

---

## 13. Seguridad operativa

- Solo el equipo autorizado accede a Coolify, secretos y volúmenes.
- Contenedores no-root, sin privilegios, con `no-new-privileges` y capabilities reducidas cuando el runtime lo permita.
- Imagen fijada por digest; comprobar SBOM y vulnerabilidades antes de producción.
- Sin `root/root` ni credenciales por defecto del core.
- `SOAP.Enabled=0`, `Ra.Enable=0`, `Console.Enable=0` en la configuración inicial de producción.
- No exponer MySQL, SOAP ni consola remota; comprobar puertos desde fuera antes de abrir.
- No reutilizar secretos de otras aplicaciones.
- No ejecutar código de PR no confiable en el VPS ni descargar imágenes de PR.
- Documentar y aprobar cualquier cambio de firewall, DNS, puertos, proxy o SSH.

---

## 14. Lista de comprobación previa a la primera acción en el VPS (futura, solo lectura)

- [ ] Autorización explícita para el preflight y para cada cambio.
- [ ] `uname -m`, versión de Ubuntu y kernel registradas.
- [ ] `df -h`, `free -h`, `docker system df`, uso de CPU y memoria de servicios existentes medidos.
- [ ] Puertos 3724 y 8085 (o alternativos) comprobados con `ss -ltnp`.
- [ ] Versión de Coolify y mecanismo de publicación TCP confirmados.
- [ ] Backup externo y destino de logs definidos.
- [ ] Digest de imagen GHCR y versión de MySQL confirmados.
- [ ] Procedimiento de importación SQL probado en laboratorio.
- [ ] Restauración de backup probada.
- [ ] Ventana de mantenimiento y responsable de aprobación definidos.
- [ ] Criterios de parada aceptados: degradación de servicios existentes, OOM, disco lleno, errores críticos.

---

## 15. Decisiones pendientes

1. Confirmar si el despliegue será en Coolify como Docker Compose stack o servicios individuales; el stack aislado es la opción recomendada.
2. Confirmar cómo se publicarán los puertos TCP crudos 3724/8085 con la versión instalada de Coolify.
3. Aprobar nombre del proyecto, red, volúmenes y usuarios de BD.
4. Aprobar el mecanismo de renderizado de configuración desde secretos.
5. Aprobar el presupuesto de 4 GiB como límite de laboratorio y el criterio de parada por degradación.
6. Definir acceso de alpha cerrada (VPN/firewall/permitlist) antes de cualquier apertura pública.
7. Aprobar destino de backups, cifrado y política de retención.

**Estado de ejecución:** no se creó nada en Coolify, no se conectó al VPS, no se importó ninguna BD y no se publicó ningún puerto.
