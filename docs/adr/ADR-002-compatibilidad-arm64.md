# ADR-002 — Compatibilidad ARM64 como requisito obligatorio

| Campo | Valor |
|---|---|
| Estado | **Aceptada como requisito — verificación pendiente** |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto |
| Documentos relacionados | [`PROJECT_CONSTITUTION.md`](../PROJECT_CONSTITUTION.md), [`PROJECT_SPEC.md`](../PROJECT_SPEC.md), [`ARM64_BUILD_PLAN.md`](../ARM64_BUILD_PLAN.md), [`RISK_REGISTER.md`](../RISK_REGISTER.md) |

## Contexto

La infraestructura futura de ejecución es un VPS Oracle Cloud ARM64 (Ampere Altra / Neoverse N1, 4 OCPU, 24 GB RAM, Ubuntu 24.04). El core declara soporte AMD64/AArch64, pero solo existe evidencia de CI Linux x64 y macOS arm64; no hay compilación Linux ARM64 propia.

El core añade `-march=native` cuando `BUILD_DEPLOY=1` (valor por defecto). Una imagen compilada en un runner ARM64 con esa bandera podría usar instrucciones no presentes en la CPU del VPS.

## Decisión

1. **Linux ARM64 (`aarch64`) es la arquitectura objetivo obligatoria** para artefactos de ejecución.
2. La compilación se hará de forma nativa en un runner Linux ARM64; no se usará emulación QEMU como método principal.
3. Los builds de release usarán **`-DBUILD_DEPLOY=0`** y banderas portables (`-fno-strict-aliasing` explícito, sin `-march=native` ni `-mtune=native`).
4. Ninguna variante con optimizaciones específicas de CPU podrá etiquetarse como estable sin prueba en la CPU objetivo.
5. La compatibilidad solo se declarará `VERIFIED` tras compilar, verificar ELF AArch64, ejecutar `--version` y realizar arranque/pruebas básicas en ARM64 Linux.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Compilar con QEMU en x64 | Emulación lenta y arriesgada para un core grande; no es build nativo |
| Compilar con `-march=native` en el runner | Riesgo de `SIGILL`/incompatibilidad en Ampere Altra; portabilidad incierta |
| Mantener solo x86-64 | Incompatible con el VPS Oracle ARM64 existente |
| Compilar en el VPS | Prohibido por el riesgo para servicios de producción; consume CPU/RAM/disco del host crítico |

## Consecuencias

- Positivas: artefactos ejecutables en la infraestructura prevista; menor riesgo de fallo por instrucciones específicas; portabilidad razonable entre CPUs ARM64.
- Negativas: posibles fallos de compilación o dependencias exclusivos de ARM64 Linux; renuncia inicial a optimizaciones específicas de microarquitectura; puede requerir ajustes o parches upstream aprobados.
- Obligaciones: registrar versiones de compilador/bibliotecas; incluir `file`, `ldd` y `--version` como puertas de CI; no afirmar compatibilidad antes de evidencia completa.
- Riesgos relacionados: `R-01`, `R-02`, `R-04`, `R-07`.

## Seguimiento

- Estado real: compilación ARM64 Linux **no ejecutada**; sin workflow ni imagen. La decisión es normativa, no una verificación técnica.
