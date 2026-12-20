# ADR-004 — Imágenes Docker en GHCR privado

| Campo | Valor |
|---|---|
| Estado | **Aceptada como política — imagen no creada ni publicada** |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto |
| Documentos relacionados | [`ARM64_BUILD_PLAN.md`](../ARM64_BUILD_PLAN.md), [`COOLIFY_DEPLOYMENT_PLAN.md`](../COOLIFY_DEPLOYMENT_PLAN.md), [`PROJECT_SPEC.md`](../PROJECT_SPEC.md) |

## Contexto

Los binarios ARM64 deben distribuirse de forma reproducible hacia el VPS y Coolify. El paquete futuro autorizado es privado en GitHub Container Registry (GHCR). El core es GPL-2.0 y los datos de cliente no pueden incluirse en la imagen.

Aún no existe `Dockerfile` ni imagen construida; esta decisión fija la política y el diseño de alto nivel.

## Decisión

1. Publicar las imágenes futuras en **GHCR con visibilidad privada**, bajo un nombre de paquete a confirmar (`ghcr.io/d-nexus/...`).
2. Usar **una imagen de runtime con ambos binarios** (`authserver` y `worldserver`) y dos servicios/contenedores que ejecutan el suyo.
3. Base Ubuntu 24.04 ARM64 fijada por digest; runtime mínimo, sin compiladores ni herramientas de build.
4. Ejecutar como usuario no-root; sin privilegios añadidos; root filesystem de solo lectura cuando sea viable; `/tmp` tmpfs.
5. Prohibido incluir secretos, MPQ, DBC, mapas, mallas, SQL de mundo o datos de Blizzard en capas de imagen.
6. Configuración inyectada en runtime mediante secretos/plantillas; datos de cliente montados en solo lectura desde volumen privado.
7. Fijar despliegues por **digest**, no por `latest`; etiquetas inmutables; estable solo tras QA y aprobación humana.
8. Cumplir GPL-2.0 al distribuir imágenes: fuente correspondiente, commit/tag, licencia y avisos disponibles.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Imagen pública en GHCR/Docker Hub | Exposición innecesaria de binarios y riesgo de datos propietarios; el paquete autorizado es privado |
| Dos imágenes separadas (auth/world) | Duplica dependencias, tamaño y publicación sin beneficio inicial; se reevaluará solo si aporta aislamiento real |
| Imagen `latest` mutable | Despliegues no reproducibles; prohibido como política |
| Incluir datos de cliente en la imagen | Violaría la prohibición de distribuir recursos propietarios y aumentaría enormemente el tamaño |

## Consecuencias

- Positivas: despliegue reproducible por digest, aislamiento de secretos/datos, menor superficie de ataque, trazabilidad entre commit e imagen.
- Negativas: Coolify necesitará credenciales de solo lectura para descargar el paquete privado; el runtime debe incluir bibliotecas dinámicas correctas; el cumplimiento GPL exige mantener fuente/avisos accesibles.
- Obligaciones: escanear imagen/SBOM antes de producción; verificar que no contiene archivos prohibidos; no crear el paquete en Fase 1.
- Riesgos relacionados: `R-14`, `R-15`, `R-16`, `R-20`, `R-23`.

## Seguimiento

- Estado real: sin `Dockerfile`, sin paquete GHCR, sin imagen; solo diseño y política aprobados.
