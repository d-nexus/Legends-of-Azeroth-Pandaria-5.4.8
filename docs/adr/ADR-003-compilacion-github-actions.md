# ADR-003 — Compilación mediante GitHub Actions

| Campo | Valor |
|---|---|
| Estado | **Aceptada como diseño — no implementada** |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto |
| Documentos relacionados | [`ARM64_BUILD_PLAN.md`](../ARM64_BUILD_PLAN.md), [`PROJECT_SPEC.md`](../PROJECT_SPEC.md), [`DEVELOPMENT_WORKFLOW.md`](../DEVELOPMENT_WORKFLOW.md) |

## Contexto

El core no debe compilarse en el VPS productivo. Se necesita un entorno reproducible, ARM64 nativo, con logs, puertas de calidad y publicación controlada de artefactos.

La cuenta `d-nexus` tiene plan gratuito y el repositorio es público. Según la documentación oficial consultada, el runner estándar `ubuntu-24.04-arm` (4 vCPU, 16 GB RAM, 14 GB SSD) está disponible para repositorios públicos. Los repositorios privados requerirían runners mayores de pago u otra alternativa.

El historial del core está fijado en `dd2b603...`; aún no existe workflow en el repositorio.

## Decisión

1. Compilar en **GitHub Actions** usando `ubuntu-24.04-arm` nativo.
2. No usar el VPS como runner ni QEMU como estrategia principal.
3. Separar jobs: preflight, build/verificación de binarios, imagen y publicación; las puertas de compilación y smoke son obligatorias antes de publicar.
4. La compilación se hace en el runner (CMake + make) y la imagen Docker solo empaqueta los binarios instalados.
5. Opciones base: `Release`, `BUILD_DEPLOY=0`, `SCRIPTS=1`, `TOOLS=0`, `ELUNA=0`, `PLAYERBOTS=0`, prefijo de instalación temporal.
6. Política de etiquetas: (`sha-<full>`, `edge`, `vX.Y.Z-rc.N`, `vX.Y.Z`); `latest` no se genera automáticamente; estable solo con environment/aprobación humana y QA.
7. Actions fijadas por SHA, permisos mínimos, sin secretos en PR de forks, logs/artefactos evidenciales.
8. No crear el workflow en Fase 1; se implementará en Fase 2 tras aprobación.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Compilar en el VPS | Prohibido: riesgo de CPU/RAM/disco y de afectar servicios de The Nexus |
| Runner self-hosted en el PC/VPS | Añade mantenimiento y superficie; el runner estándar del repo público es suficiente inicialmente |
| QEMU cross-build en x64 | Lento y menos fiel; se reserva como fallback solo si el runner nativo falla y con aprobación |
| Build dentro de Docker en cada job | Más lento y difícil de cachear/auditar; se prefiere compilar fuera y empaquetar después |

## Consecuencias

- Positivas: compilación nativa sin tocar el VPS; logs y artefactos auditables; reproducibilidad por commit; sin coste inicial en repo público.
- Negativas: dependencia de GitHub Actions y de la disponibilidad del runner; disco de 14 GB y 16 GB de RAM pueden ser justos para PCH/objetos; cualquier cambio a repo privado obliga a revisar el runner.
- Obligaciones: no almacenar datos de cliente ni secretos; fijar actions por SHA; no publicar imágenes estables automáticamente; mantener el workflow fuera del alcance de Fase 1.
- Riesgos relacionados: `R-03` (mitigado por repositorio público), `R-04`, `R-07`, `R-20`, `R-23`.

## Seguimiento

- Verificado: repositorio público creado; runner oficial documentado para repos públicos.
- Pendiente: crear workflow en Fase 2, ejecutar primer build, medir disco/memoria y archivar logs.
