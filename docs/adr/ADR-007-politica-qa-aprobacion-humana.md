# ADR-007 — Política de QA y aprobación humana

| Campo | Valor |
|---|---|
| Estado | **Aceptada como política — no ejecutada** |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto |
| Documentos relacionados | [`QA_AND_REGRESSION_PLAN.md`](../QA_AND_REGRESSION_PLAN.md), [`DEVELOPMENT_WORKFLOW.md`](../DEVELOPMENT_WORKFLOW.md), [`PROJECT_SPEC.md`](../PROJECT_SPEC.md) |

## Contexto

El core solo tiene CI de compilación y `--version`; no se identificó suite funcional automatizada. Existen forks de referencia con walkers y bots, pero sus resultados son afirmaciones de terceros no verificadas y no equivalen a pruebas humanas. Una misión no probada no debe confundirse con una misión rota ni con una funcionalidad terminada.

## Decisión

1. Todo resultado de QA se clasifica como `Verificado`, `Parcialmente verificado`, `Roto` o `Pendiente de auditoría`, con evidencia reproducible.
2. La matriz de [`QA_AND_REGRESSION_PLAN.md`](../QA_AND_REGRESSION_PLAN.md) es la referencia mínima; cubre build, arranque, login, mundo, NPC, misiones/cadenas, hechizos, combate, loot, economía, profesiones, mazmorras, eventos, persistencia, reinicios, regresión y carga.
3. Los bots, walkers y clientes headless producen **prueba automatizada sintética**; no sustituyen la aceptación humana de misiones, combate, mazmorras y eventos.
4. Un test no ejecutado no puede marcarse como superado por inferencia.
5. Las pruebas SQL se realizan en bases desechables desde cero y sobre copia restaurada, con backup/rollback.
6. Las pruebas de regresión se ejecutan tras cada parche y se comparan con la línea base aprobada.
7. La publicación de una release estable requiere CI en verde, QA aplicable aprobada, ausencia de fallos críticos abiertos y aprobación humana registrada.
8. Las pruebas de capacidad para 100 jugadores usan rampa con clientes de alta fidelidad, métricas propias y criterios aprobados; no se extrapola de bots de terceros.
9. Los cambios críticos requieren revisión reforzada y pruebas específicas según [`DEVELOPMENT_WORKFLOW.md`](../DEVELOPMENT_WORKFLOW.md).

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Confiar solo en compilación + `--version` | No detecta fallos funcionales, de datos ni de persistencia |
| Aceptar resultados de bots como equivalentes a humanos | Pueden usar rutas/créditos distintos y no reflejan la experiencia real |
| Probar directamente en el VPS de producción | Riesgo de corrupción de datos y de afectar servicios existentes |
| Declarar capacidad de 100 jugadores sin medición | Contradice la política de evidencia y puede inducir decisiones erróneas de recursos |

## Consecuencias

- Positivas: afirmaciones sustentadas en evidencia, regresiones detectables, menor riesgo de releases defectuosas, separación clara entre lo probado y lo pendiente.
- Negativas: más tiempo de ciclo; requiere laboratorio, fixtures, herramientas y esfuerzo humano de aceptación; la ausencia de CI funcional inicial ralentiza la validación.
- Obligaciones: mantener evidencia saneada, registrar versión/commit/digest, no publicar estable sin QA, no usar datos reales de producción en pruebas.
- Riesgos relacionados: `R-17`, `R-24`, `R-25`, `R-26`.

## Seguimiento

- Estado real: plan redactado; sin harness, sin laboratorio y sin pruebas propias ejecutadas. La primera verificación será el build ARM64 y el smoke de laboratorio en fases posteriores.
