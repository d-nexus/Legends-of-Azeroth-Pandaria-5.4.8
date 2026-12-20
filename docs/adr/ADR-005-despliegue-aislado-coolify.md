# ADR-005 — Despliegue aislado mediante Coolify

| Campo | Valor |
|---|---|
| Estado | **Aceptada como arquitectura — no desplegada** |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto |
| Documentos relacionados | [`COOLIFY_DEPLOYMENT_PLAN.md`](../COOLIFY_DEPLOYMENT_PLAN.md), [`PROJECT_SPEC.md`](../PROJECT_SPEC.md), [`RISK_REGISTER.md`](../RISK_REGISTER.md) |

## Contexto

El VPS Oracle ARM64 con Coolify ya aloja aplicaciones reales de The Nexus: Coolify y sus servicios internos, Odoo, PostgreSQL, Cal.com, webs de clientes y otros contenedores. El futuro servidor WoW necesita AuthServer, WorldServer, MySQL dedicado y volúmenes persistentes sin poner en riesgo esos servicios.

La versión exacta de Coolify/Docker, los puertos libres, el margen de recursos y el soporte de puertos TCP crudos no se han verificado en el VPS. Aún no se ha desplegado nada.

## Decisión

1. Desplegar en el futuro un **proyecto/stack aislado de Coolify** para WoW, con red, volúmenes, usuarios de BD y secretos propios.
2. Usar **MySQL 8.0.x dedicado** (imagen oficial ARM64 fijada por digest), sin puerto público y sin reutilizar bases de datos existentes.
3. Publicar únicamente los puertos TCP necesarios para el juego (Auth 3724 y World 8085 o alternativo acordado); mantener internos MySQL, SOAP, RA y consola.
4. No modificar la configuración global de Docker ni de Coolify, no reiniciar contenedores ajenos y no ejecutar `prune`.
5. Desactivar auto-deploy en producción; desplegar manualmente imágenes fijadas por digest con backup previo y rollback documentado.
6. Mantener `Updates.EnableDatabases=0` en runtime; las migraciones SQL son mantenimiento controlado.
7. Aplicar límites de CPU/memoria (presupuesto tentativo de 4 GiB) y detenerse ante cualquier degradación de servicios existentes.
8. Validar antes de implementar el mecanismo de publicación TCP crudo de la versión instalada de Coolify y obtener autorización para cualquier cambio de puertos, firewall, DNS o proxy.
9. Cualquier acción sobre el VPS requiere autorización explícita y preflight de solo lectura.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Reutilizar el PostgreSQL o MySQL existente | Prohibido: riesgo de mezclar datos/credenciales y afectar servicios de The Nexus |
| Instalar el servidor directamente en el host | Aumenta el riesgo de configuración, dependencias y contaminación del host; se prefiere contenedores aislados |
| Publicar MySQL/SOAP/RA | Amplía innecesariamente la superficie de ataque |
| Desplegar con auto-deploy | Cambios no revisados en producción; prohibido por la constitución |
| Usar el Traefik de Coolify para TCP crudo sin verificar | El proxy está orientado a HTTP; asumirlo podría romper el acceso o exigir cambios globales |

## Consecuencias

- Positivas: aislamiento de datos y recursos, despliegue reproducible, límites acotados, rollback por digest, menor riesgo para The Nexus.
- Negativas: requiere coordinación con el responsable del VPS, preflight, validación de Coolify/TCP y mayor consumo de disco (datos, BD, logs, backups). El presupuesto de 4 GiB puede ser insuficiente y obligará a replantear.
- Obligaciones: no desplegar en Fase 1; probar importación de BD en laboratorio; verificar backups/restauración; medir líneas base; autorización por cada cambio de infraestructura.
- Riesgos relacionados: `R-05`, `R-06`, `R-09` a `R-14`, `R-21`, `R-22`, `R-27`.

## Seguimiento

- Estado real: ningún proyecto, stack, volumen, contenedor o puerto creado; sin acceso al VPS. Depende de Fases 2–4 y de autorización para preflight de Fase 5.
