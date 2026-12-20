# ADR-008 — Protección de los servicios existentes de The Nexus

| Campo | Valor |
|---|---|
| Estado | **Aceptada — vigente como restricción prioritaria** |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto |
| Documentos relacionados | [`PROJECT_CONSTITUTION.md`](../PROJECT_CONSTITUTION.md), [`WOW_MOP_548_TECHNICAL_PLAN.md`](../WOW_MOP_548_TECHNICAL_PLAN.md), [`COOLIFY_DEPLOYMENT_PLAN.md`](../COOLIFY_DEPLOYMENT_PLAN.md), [`RISK_REGISTER.md`](../RISK_REGISTER.md) |

## Contexto

El único VPS de producción es Oracle Cloud ARM64 (Ubuntu 24.04, 4 OCPU, 24 GB RAM, ~193 GB de disco) y aloja aplicaciones reales de The Nexus: Coolify y sus servicios internos, Odoo, PostgreSQL, Cal.com, webs de clientes y otros contenedores administrados por Coolify. Estas aplicaciones son prioritarias y no deben verse afectadas.

El VPS es también el futuro destino del servidor WoW, pero no debe usarse para compilar ni para experimentos sin control. El margen real de CPU, memoria, disco y red no se ha auditado.

## Decisión

1. **La protección de los servicios existentes es la prioridad absoluta**, por encima de cualquier avance del servidor WoW.
2. Prohibido en Fase 1: crear otra VM, ampliar recursos Oracle, compilar en el VPS, modificar configuración global de Docker/Coolify, reiniciar contenedores ajenos, eliminar imágenes/volúmenes/contenedores, modificar bases existentes, reutilizar bases de Odoo/Cal.com/PostgreSQL, cambiar firewall/SSH/red/puertos sin autorización, ejecutar comandos destructivos, desplegar un servidor público o publicar recursos propietarios/credenciales.
3. Cualquier acción sobre el VPS requiere autorización explícita previa, explicación de impacto y, cuando aplique, preflight de solo lectura.
4. El despliegue futuro usará un stack aislado con red, BD, volúmenes, secretos y límites propios; sin cambios globales ni `prune`.
5. Presupuesto tentativo de laboratorio: 1 CPU WorldServer, 0.25 AuthServer, 0.5 MySQL, máximo 4 GiB de memoria total con overhead; son límites no validados, no reservas.
6. Criterios de parada inmediata: degradación medible de servicios existentes, OOM, saturación de disco, errores críticos o pérdida de datos. Ante ellos se detiene la prueba y se revierte.
7. Los backups son externos, cifrados y con restauración probada; los datos de cliente y bases de juego permanecen privados.
8. No se declara compatibilidad de 100 jugadores ni se amplían recursos sin medición real y aprobación humana.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Probar el servidor directamente en el VPS con los servicios activos | Riesgo inaceptable de degradar Odoo, Cal.com, PostgreSQL o webs de clientes |
| Reutilizar PostgreSQL/MySQL existentes o redes compartidas | Mezcla de datos/credenciales y mayor radio de impacto |
| Ajustar Docker/Coolify globalmente para "hacer sitio" | Puede afectar a todos los proyectos; prohibido sin autorización y fuera del alcance del proyecto |
| Ampliar recursos Oracle o crear otra VM | Prohibido en esta fase y no resuelve por sí solo los riesgos de arquitectura |
| Desplegar público cuanto antes | Contradice la prioridad de estabilidad y la política de QA |

## Consecuencias

- Positivas: los servicios críticos quedan protegidos; el proyecto avanza con límites medibles y reversibles; cualquier impacto se detecta y detiene.
- Negativas: el desarrollo es más lento; las pruebas funcionales requieren un laboratorio aislado o una ventana autorizada; el presupuesto de 4 GiB puede resultar insuficiente y bloquear el despliegue hasta replantear.
- Obligaciones: mantener el registro de riesgos; medir línea base del host; no ejecutar cambios no autorizados; documentar cada aprobación.
- Riesgos relacionados: `R-09`, `R-10`, `R-11`, `R-12`, `R-13`, `R-21`, `R-22`, `R-24`, `R-26`, `R-27`.

## Seguimiento

- Estado real: no se realizó ninguna modificación en el VPS, Docker, Coolify, firewall, SSH ni bases de datos. Solo se creó un fork público en GitHub y documentación local/remota del proyecto.
