# ADR-006 — MCP local y acceso inicialmente de solo lectura

| Campo | Valor |
|---|---|
| Estado | **Aceptada como arquitectura inicial — no implementada** |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto |
| Documentos relacionados | [`MCP_ARCHITECTURE.md`](../MCP_ARCHITECTURE.md), [`PROJECT_SPEC.md`](../PROJECT_SPEC.md), [`DEVELOPMENT_WORKFLOW.md`](../DEVELOPMENT_WORKFLOW.md) |

## Contexto

Se quiere usar OpenCode con MCP para diagnosticar misiones, NPC, hechizos, loot, errores SQL/C++, scripts y regresiones. El VPS aloja servicios críticos de The Nexus y no debe recibir carga ni exposición innecesaria por herramientas de IA. Existe además riesgo de prompt injection desde textos de BD/logs, fuga de PII o ejecución de SQL peligroso.

No hay ningún MCP implementado; esta ADR fija la arquitectura inicial.

## Decisión

1. Los primeros MCP se ejecutarán **en el PC de desarrollo**, iniciados por OpenCode por **stdio**, sin abrir puertos ni escuchar en red.
2. Trabajarán sobre **copias locales saneadas**: snapshot de BD sin datos de cuentas/PII, logs rotados y redactados, clon Git local y resultados locales de build/QA.
3. La cuenta de BD local será de **solo lectura** (`SELECT`) y la herramienta aplicará validación con parser SQL, lista blanca de tablas/columnas, timeout, límite de filas y bloqueo de escritura/DDL/`INTO OUTFILE`/`LOAD_FILE`/funciones peligrosas.
4. Seis módulos: Database MCP, Quest MCP, Core MCP, Logs MCP, Git MCP y Testing MCP, con herramientas acotadas.
5. Prohibido en la fase inicial: root, socket de Docker, API de Coolify, credenciales de producción, SQL de escritura, despliegue, push/merge automático y acceso a recursos propietarios del cliente.
6. Git MCP podrá crear ramas/parches locales; la persona revisa, hace push/PR, aprueba y despliega.
7. Testing MCP solo ejecutará pruebas autorizadas en local/laboratorio y devolverá evidencia; no podrá desplegar.
8. La conexión remota de solo lectura se pospone a una revisión de seguridad; preferentemente mediante snapshots periódicos y, si no basta, un gateway acotado con autorización.
9. Integrar la IA como rol de apoyo, nunca como aprobador de sus propios cambios.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| MCP conectados directamente a MySQL de producción | Riesgo de carga, exfiltración, errores y superficie de red; incompatible con la prioridad de proteger The Nexus |
| Cuenta de escritura o root para "arreglar" datos | Riesgo inaceptable de daño a datos y servicios; los cambios van por rama/PR/SQL revisado |
| Acceso de MCP al socket Docker/Coolify | Permitiría escalar a toda la infraestructura y afectar otros servicios |
| Herramienta única con SQL libre y shell | Demasiado privilegio; difícil de auditar y vulnerable a prompt injection |

## Consecuencias

- Positivas: cero consumo de recursos del VPS en la fase inicial, bajo riesgo de seguridad, consultas libres sobre copias, trazabilidad de cambios.
- Negativas: los snapshots no son en tiempo real; hay que mantener un procedimiento de exportación/saneado; se necesita implementar y revisar cada MCP antes de usarlo.
- Obligaciones: sanitizar PII, redactar logs, no enviar material propietario innecesario al modelo, registrar auditoría local y probar intentos de escritura/injection antes de usar.
- Riesgos relacionados: `R-19`, `R-25`, `R-17`.

## Seguimiento

- Estado real: diseño documentado; sin MCP ejecutables ni cambios en la configuración de OpenCode.
