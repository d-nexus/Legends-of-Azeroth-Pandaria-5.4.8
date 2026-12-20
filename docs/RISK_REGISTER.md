# Registro de riesgos — WoW MoP 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Abierto — revisado en Fase 1 (gobierno del repositorio)** |
| Fecha | 2026-12-19 |
| Propietario del registro | Coordinator del proyecto |
| Prioridad rectora | Proteger los servicios existentes de The Nexus por encima de cualquier avance del servidor WoW |
| Gobierno | [`PROJECT_CONSTITUTION.md`](PROJECT_CONSTITUTION.md) · [`PROJECT_SPEC.md`](PROJECT_SPEC.md) · [`DEVELOPMENT_WORKFLOW.md`](DEVELOPMENT_WORKFLOW.md) · [ADR-008](adr/ADR-008-proteccion-servicios-the-nexus.md) |
| Documento principal | [`WOW_MOP_548_TECHNICAL_PLAN.md`](WOW_MOP_548_TECHNICAL_PLAN.md) |
| Relacionados | [`ARM64_BUILD_PLAN.md`](ARM64_BUILD_PLAN.md) · [`COOLIFY_DEPLOYMENT_PLAN.md`](COOLIFY_DEPLOYMENT_PLAN.md) · [`MCP_ARCHITECTURE.md`](MCP_ARCHITECTURE.md) · [`QA_AND_REGRESSION_PLAN.md`](QA_AND_REGRESSION_PLAN.md) |

## Metodología

- **Probabilidad (P):** 1 raro · 2 improbable · 3 posible · 4 probable · 5 casi seguro.
- **Impacto (I):** 1 mínimo · 2 menor · 3 moderado · 4 mayor · 5 crítico (puede afectar a servicios existentes, datos o seguridad).
- **Nivel = P × I:** 1–4 bajo · 5–9 medio · 10–14 alto · 15–25 crítico.
- Un riesgo `crítico` o `alto` no puede quedar sin mitigación antes de pasar de fase.
- Los riesgos se revisan al cerrar cada fase y antes de cualquier cambio en el VPS.
- **Ningún riesgo se considera aceptado sin aprobación humana explícita.**

---

## Registro

| ID | Categoría | Riesgo y evidencia | P | I | Nivel | Mitigación / control | Disparador / criterio de parada | Responsable | Estado |
|---|---|---|---:|---:|---:|---|---|---|---|
| **R-01** | Técnico / ARM64 | La compilación Linux ARM64 no está demostrada. El README la declara, pero solo consta CI macOS arm64 y Linux x64; no hay workflow `ubuntu-24.04-arm` ni build previo | 5 | 4 | **20 crítico** | Primer build nativo en `ubuntu-24.04-arm`; verificar ELF, `ldd`, `--version`; no declarar compatibilidad hasta evidencia completa | Fallo de configure/build/enlace no resuelto | Implementer + Reviewer | Abierto / no verificado |
| **R-02** | Portabilidad / ARM64 | `BUILD_DEPLOY=1` (por defecto) añade `-march=native`; la imagen puede contener instrucciones no soportadas por la CPU Ampere Altra del VPS y fallar con `SIGILL` | 4 | 5 | **20 crítico** | Compilar siempre con `-DBUILD_DEPLOY=0`; prohibir `-march=native`/`-mtune=native`; revisar flags y ejecutar en CPU objetivo antes de publicar | Aparece `-march=native` en cache/flags o fallo de instrucción en VPS | Implementer | Abierto / mitigación definida |
| **R-03** | CI/CD | Runner estándar `ubuntu-24.04-arm` solo está disponible para repositorios públicos según la documentación consultada; si el repo fuese privado el pipeline no podría ejecutarse como está diseñado. El fork autorizado ya es público, por lo que el supuesto de privacidad queda descartado para esta fase | 2 | 4 | **8 medio** | Mantener el repositorio público; no cambiar visibilidad sin revisar runner; comprobar en Fase 2 que el job `ubuntu-24.04-arm` se ejecuta realmente; **nunca usar el VPS como runner** | Repo privado o runner no disponible | Coordinator + DevOps | Mitigación aplicada (repo público verificado) — verificación de ejecución pendiente en Fase 2 |
| **R-04** | Dependencias | Discrepancias de requisitos: Boost ≥ 1.81 (README) vs ≥ 1.85 (`AGENTS.md`) vs búsqueda ≥ 1.71; CMake 3.27.2 vs mínimo 3.16; posible incompatibilidad OpenSSL/MySQL client en Ubuntu 24.04 ARM64 | 4 | 4 | **16 crítico** | Registrar versiones reales en el primer build; usar OpenSSL 3.0.x y MySQL client 8.0.x; fallback documentado a Boost ≥ 1.85 si falla; no mezclar versiones sin prueba | Error de configure, headers o enlace | Implementer + Reviewer | Abierto |
| **R-05** | Datos / BD | `sql/base` no contiene la base `world`; procede de un release asset antiguo (`WDB20231230`) y después hay ~99 archivos de actualizaciones. Importar mal o mezclar versiones puede corromper datos o dejar el mundo inconsistente | 4 | 5 | **20 crítico** | Procedimiento de importación aislado en laboratorio; verificar procedencia/checksum; inspeccionar SQL antes de ejecutar (issue #205 por `CREATE DATABASE` en el dump); importar a BD dedicada; probar desde cero y desde copia; backup previo | Error SQL, tablas faltantes o diferencias de versión no explicadas | Implementer + DBA + Tester | Abierto |
| **R-06** | Base de datos | Elegir MySQL 8.4/9.x o MariaDB sin validar. El README declara MySQL 5.7 / 8.0–8.1; MariaDB no está declarada y 8.4/9.x quedan fuera del rango documentado | 3 | 4 | **12 alto** | Fijar MySQL 8.0.x oficial ARM64 por digest; probar importación y regresión antes de cambiar de versión; no reutilizar BD de otros servicios | Fallo de SQL, autenticación o comportamiento con otra versión | DBA + Implementer | Abierto / decisión propuesta |
| **R-07** | CI/CD | Runner ARM64 estándar con 14 GB de SSD y 16 GB RAM; el árbol del core es grande y PCH/objetos/enlaces pueden agotar disco o memoria y provocar fallos intermitentes | 4 | 4 | **16 crítico** | Medir `df`/memoria; empezar con `--parallel 2`; desactivar PCH si es necesario; una línea por job; si no basta, runner mayor de pago aprobado, nunca VPS | Disco lleno, OOM o timeout del job | Implementer | Abierto |
| **R-08** | Calidad del core | Bugs conocidos del upstream: issue abierta #235 (crash aleatorio al cargar pools), #538 (shutdown en Windows), misiones/objetos/pets/movimiento con reportes abiertos. No están reproducidos en nuestro entorno y pueden aparecer en carga | 4 | 4 | **16 crítico** | QA de arranque, soak y regresión; clasificar bugs con reproducción; fijar commit; no usar `latest` del core; no declarar estable con crash abierto | Crash reproducible, pérdida de datos o error crítico en logs | Tester + Implementer Critical | Abierto |
| **R-09** | Recursos / VPS | El presupuesto de 4 GiB (World 2.5 GiB + MySQL 1 GiB + Auth 256 MiB + margen) puede ser insuficiente para WorldServer/BD y provocar OOM; la presión de memoria puede afectar a servicios existentes | 4 | 5 | **20 crítico** | Medir línea base del host y consumo real en laboratorio; límites de cgroup; criterio de parada; no ampliar ni desplegar sin margen medido y autorización | OOM, swap thrashing, PSI elevado o degradación de servicios existentes | Coordinator + Tester | Abierto / no validado |
| **R-10** | Recursos / VPS | Contención de CPU/E/S con Odoo, PostgreSQL, Cal.com y webs: 1.75 OCPU de límites no reservan núcleos y compiten con la carga real del VPS | 4 | 5 | **20 crítico** | Límites estrictos; pruebas en ventana de baja carga; medir latencia/PSI de servicios existentes; parada inmediata si hay degradación; no reservar CPU sin autorización | Aumento de latencia/CPU/PSI en servicios existentes | Coordinator + DevOps | Abierto |
| **R-11** | Disco / VPS | Los ~193 GB son capacidad total, no espacio libre verificado. Imágenes, datos de cliente, BD, logs y backups pueden llenar el disco y romper servicios existentes | 4 | 5 | **20 crítico** | Preflight de espacio real; medir crecimiento; retención de imágenes/logs/backups; no `docker prune` global; backup fuera del VPS; umbral de alerta | Uso de disco por encima del umbral acordado | DevOps + DBA | Abierto |
| **R-12** | Operaciones | Un cambio accidental en configuración global de Docker/Coolify, reinicio de contenedores ajenos o limpieza de recursos puede afectar a The Nexus | 2 | 5 | **10 alto** | Prohibición expresa; proyecto/stack aislado; revisión por pares antes de tocar el VPS; sin `prune`, sin reinicios globales; autorización explícita | Cualquier cambio fuera del proyecto WoW | Coordinator + Implementer Critical | Abierto / control preventivo |
| **R-13** | Red / Coolify | Coolify/Traefik está orientado a HTTP; publicar TCP crudo 3724/8085 puede no funcionar como se espera. Puertos ocupados, firewall/DNS o proxy pueden romper el acceso o forzar cambios no autorizados | 3 | 4 | **12 alto** | Verificar versión de Coolify y mecanismo TCP antes de diseñar el compose; comprobar puertos con `ss`; cambios de firewall/DNS/proxy solo con autorización; alternativa de acceso cerrado si hace falta | No hay forma verificada de publicar TCP sin tocar configuración global | DevOps | Abierto |
| **R-14** | Seguridad | Credenciales por defecto (`root/root`), secretos filtrados en logs/configs, SOAP/consola remota expuestos o contraseñas con `;` rompiendo la configuración | 3 | 5 | **15 crítico** | Eliminar credenciales por defecto; usuarios de BD mínimos; secretos en Coolify/bóveda; `SOAP.Enabled=0`, `Ra.Enable=0`, `Console.Enable=0`; no publicar 3306/7878/3443; auditoría de logs | Secreto en Git/log o puerto administrativo accesible | Implementer Critical + Reviewer | Abierto |
| **R-15** | Legal / datos | Subir a GitHub/GHCR/artifacts MPQ, DBC, mapas, mallas, datos de cliente o dumps con datos de Blizzard; posible infracción de derechos de autor y exposición de material propietario | 3 | 5 | **15 crítico** | `.gitignore`/`.dockerignore`; lista de comprobación de contexto; revisión de capas de imagen; datos solo en volumen privado; nunca en CI público | Cualquier archivo propietario detectado en repo/imagen/artifact | Reviewer + Coordinator | Abierto |
| **R-16** | Legal / licencias | Incumplimiento de GPL-2.0 al distribuir imágenes/binarios sin fuente, avisos o licencia; mezcla de código con licencias incompatibles | 3 | 4 | **12 alto** | Conservar `COPYING`/avisos; publicar fuente correspondiente y tag exacto; revisar licencias de forks/backports; asesoría legal antes de distribución pública | Publicación de imagen sin cumplir obligaciones | Coordinator + Reviewer | Abierto |
| **R-17** | QA | Falsa confianza: tratar walkers/Playerbots como equivalentes a pruebas humanas o dar por buenas cifras del README de `quietpatcher` (1.039 misiones, 962 superadas, etc.) no verificadas. Una misión no probada puede darse por rota o por buena erróneamente | 4 | 4 | **16 crítico** | Taxonomía de estados; evidencia obligatoria; separar pruebas sintéticas y humanas; no reportar `Verificado` sin reproducción; muestreo humano de misiones/mazmorras/eventos | Informe sin evidencia o que declare verificado solo con bots | Tester + Reviewer | Abierto |
| **R-18** | Mantenimiento | Divergencia excesiva si se integran forks (Playerbots, quietpatcher) sin control: conflictos, regresiones, dependencia de ramas ajenas y pérdida de trazabilidad | 3 | 4 | **12 alto** | Core principal como fuente de verdad; backports pequeños con rama, justificación, licencia, test y revisión; no sincronizaciones completas automáticas | PR con cambios masivos no explicados o sin pruebas | Reviewer + Implementer | Abierto |
| **R-19** | Seguridad / IA | MCP con privilegios excesivos, SQL de escritura, credenciales de producción, prompt injection desde BD/logs, exfiltración de datos o configuración global de OpenCode alterada | 3 | 5 | **15 crítico** | MCP locales, snapshots saneados, usuario local `SELECT`, parser/lista blanca, timeouts, sin root/Docker socket/Coolify, sin push/deploy, tratar datos como no confiables, revisión humana | Cualquier herramienta MCP con escritura/red o acceso a credenciales de producción | Implementer Critical + Reviewer | Abierto / diseño |
| **R-20** | Cadena de suministro | Actions o dependencias comprometidas, caché envenenada, PR no confiable con acceso a secretos, imagen GHCR alterada | 3 | 5 | **15 crítico** | Actions fijadas por SHA; permisos mínimos; sin `pull_request_target`; secretos solo en jobs autorizados; caché aislada por rama; imágenes por digest; protección de rama/environment | Cambio de acción sin revisión o secreto expuesto en PR | DevOps + Reviewer | Abierto |
| **R-21** | Recuperación | Backup inexistente, corrupto, en el mismo VPS o nunca restaurado; pérdida de personajes/datos tras fallo o migración | 3 | 5 | **15 crítico** | Backup externo cifrado; verificación de restauración antes de cada migración; retención; documentar RPO/RTO; no considerar backup un volumen local | Backup no restaurable o sin copia externa | DBA + DevOps | Abierto |
| **R-22** | Operaciones / BD | Dejar `Updates.EnableDatabases=1` o aplicar actualizaciones SQL automáticamente contra producción sin backup ni validación; un update defectuoso puede corromper datos o impedir el arranque | 3 | 5 | **15 crítico** | Desactivar auto-update en runtime; migraciones manuales con backup, prueba en laboratorio y rollback; congelar durante ventana | Actualización aplicada sin backup/validación | DBA + Implementer Critical | Abierto |
| **R-23** | Seguridad / imagen | Imagen con vulnerabilidades, paquetes de más, base `latest` o sin mantenimiento; dependencias de build dentro del runtime | 3 | 4 | **12 alto** | Base fijada por digest; runtime mínimo; sin compiladores; escaneo/SBOM; reconstrucción periódica con revisión; sin `latest` | Vulnerabilidad crítica sin plan o imagen no reproducible | DevOps + Reviewer | Abierto |
| **R-24** | Rendimiento | Afirmar que el VPS soporta 100+ jugadores sin pruebas reales, o extrapolar de las cifras de bots de terceros o de una prueba sintética | 5 | 4 | **20 crítico** | Prohibido afirmar sin medición; rampa con clientes de alta fidelidad; criterios de la sección 17 del plan; parada por degradación de servicios; no ampliar recursos por iniciativa propia | Cualquier declaración de capacidad sin informe de carga | Coordinator + Tester | Abierto |
| **R-25** | Privacidad | Uso de datos reales de jugadores/cuentas en pruebas, MCP o logs compartidos; fuga de PII o credenciales | 3 | 4 | **12 alto** | Datos de prueba sintéticos; snapshots saneados; excluir hashes/TOTP/emails/IPs; redacción de logs; no usar BD de producción para QA | PII detectada en artefacto, log o índice MCP | Reviewer + Tester | Abierto |
| **R-26** | Recursos / Playerbots | Activar Playerbots en producción o en el mismo presupuesto: cientos de bots multiplican CPU, memoria, consultas y riesgo de crash | 4 | 5 | **20 crítico** | No habilitar en producción; solo laboratorio aislado con presupuesto propio aprobado; no confundir bots con jugadores | Playerbots activado fuera de laboratorio | Coordinator + Implementer | Abierto |
| **R-27** | Continuidad / Coolify | Actualización o fallo de Coolify/Docker ajeno al proyecto puede afectar al stack; no se controla ni se debe tocar la infraestructura global | 2 | 4 | **8 medio** | Stack aislado, backups externos, procedimiento de recuperación; no depender de una única copia local; coordinar ventanas con el responsable del VPS | Indisponibilidad de Coolify o del host | DevOps + Coordinator | Abierto |

---

## Riesgos críticos prioritarios (resumen)

1. **R-01** — ARM64 Linux sin verificar.
2. **R-02** — `-march=native` y portabilidad de la imagen.
3. **R-05** — importación de la base `world` ausente/desactualizada.
4. **R-09 / R-10 / R-11** — memoria, CPU/E/S y disco compartidos con servicios reales.
5. **R-14 / R-15 / R-20** — secretos, datos propietarios y cadena de suministro.
6. **R-24 / R-26** — capacidad no demostrada y riesgo de Playerbots.
7. **R-17** — falsa confianza en bots/walkers.

## Riesgos materializados

Ninguno registrado en esta fase. No se ejecutaron cambios ni pruebas que pudieran materializarlos.

## Riesgos aceptados

Ninguno. La aceptación de cualquier riesgo residual requiere registro escrito y aprobación humana.

## Reglas de revisión y bloqueo

- **Antes de Fase 2 (build):** R-01, R-02, R-04 y R-07 deben tener responsable y plan de validación aprobados; R-03 mantiene la mitigación de repositorio público y requiere comprobar la ejecución real del runner.
- **Antes de Fase 4 (laboratorio):** R-05, R-06, R-08, R-09, R-21 y R-22 deben estar mitigados o explícitamente aceptados con evidencia.
- **Antes de Fase 5 (VPS):** R-10, R-11, R-12, R-13, R-14, R-15 y R-16 requieren preflight y autorización; cualquier degradación de servicios existentes es bloqueo absoluto.
- **Antes de Fase 7 (capacidad):** R-24 y R-26 deben estar cerrados con informe de carga reproducible.
- **Antes de MCP en M2/M3:** R-19 y R-25 requieren revisión de seguridad específica.
- Un riesgo crítico sin mitigar **impide avanzar de fase**.
