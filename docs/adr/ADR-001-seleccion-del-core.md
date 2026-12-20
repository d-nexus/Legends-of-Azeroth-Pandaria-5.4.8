# ADR-001 — Selección del core Legends of Azeroth Pandaria 5.4.8

| Campo | Valor |
|---|---|
| Estado | **Aceptada — aplicación en curso** (fork público creado y commit fijado; gobierno de ramas en preparación) |
| Fecha | 2026-12-19 |
| Decisores | Responsable del proyecto (configuración aprobada de Fase 1) |
| Documentos relacionados | [`PROJECT_CONSTITUTION.md`](../PROJECT_CONSTITUTION.md), [`PROJECT_SPEC.md`](../PROJECT_SPEC.md), [`WOW_MOP_548_TECHNICAL_PLAN.md`](../WOW_MOP_548_TECHNICAL_PLAN.md) |

## Contexto

El proyecto necesita un core de World of Warcraft Mists of Pandaria 5.4.8 (build 18414) activo, con scripts, base de datos y comunidad. Se evaluaron tres repositorios:

- `Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8` (candidato principal, rama `master`, commit `dd2b603fc27591e00762fb1fd1229c0776a068f3`).
- `1LineAtaTime/LoA-Pandaria-Playerbots` (fork con módulo Playerbots completo, rama `playerbot`).
- `quietpatcher/Legends-of-Azeroth-Pandaria-5.4.8` (fork de QA, walkers y correcciones, rama `custom`).

Los tres usan GPL-2.0. El core principal tenía CI en verde en Linux x64 y macOS arm64, pero sin compilación Linux ARM64 demostrada. El repositorio autorizado es `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8`, público y con relación de fork.

## Decisión

1. Adoptar `Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8` como core canónico.
2. Fijar el commit inicial `dd2b603fc27591e00762fb1fd1229c0776a068f3` de `master`.
3. Crear un fork público en `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` conservando historial, autoría y GPL-2.0.
4. Mantener `origin` = fork de `d-nexus` y `upstream` = `Legends-of-Azeroth/...`.
5. Tratar `1LineAtaTime` y `quietpatcher` como referencias o donantes de cambios selectivos, no como sustitutos automáticos.
6. Toda incorporación futura de otros forks requiere rama propia, autoría, licencia, justificación, prueba de regresión y aprobación humana.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
|---|---|
| Usar `1LineAtaTime/LoA-Pandaria-Playerbots` como core principal | Mayor divergencia y módulo Playerbots declarado en fase temprana; se prefiere integrarlo selectivamente más adelante |
| Usar `quietpatcher` como core principal | Sin releases y con correcciones de datos de mundo fuera del repositorio; valioso como referencia de QA, no como base inicial |
| Repositorio independiente sin relación de fork | Perdería la relación de origen que GitHub permite conservar; la trazabilidad y sincronización serían más débiles |
| Copiar solo el código sin historial | Rompe la procedencia, la autoría y el cumplimiento de licencia |

## Consecuencias

- Positivas: base activa y conocida, relación de fork visible, historial y licencia preservados, actualizaciones de upstream controlables.
- Negativas: el fork debe mantener sincronización y resolver conflictos; el CI de macOS/x64 no demuestra ARM64 Linux; los bugs del upstream pasan al proyecto y deberán gestionarse con QA.
- Obligaciones: conservar `COPYING.md` y avisos; no reescribir el historial del upstream; documentar cada cambio propio y su procedencia.
- Riesgos relacionados: `R-01`, `R-04`, `R-08`, `R-16`, `R-18`.

## Seguimiento

- Verificado: fork `d-nexus/Legends-of-Azeroth-Pandaria-5.4.8` creado, público, `isFork=true`, padre `Legends-of-Azeroth/Legends-of-Azeroth-Pandaria-5.4.8`; `master` en `dd2b603...`; remotos locales `origin` y `upstream` configurados.
- Verificado: rama remota `develop` con constitución, especificación, flujo y ADR; protecciones activadas en `master` y `develop` (PR obligatoria, sin force-push ni borrado, conversaciones resueltas, `enforce_admins=true`, aprobaciones requeridas = 0 por mantenedor único).
- Pendiente: checks de CI obligatorios en Fase 2, revisión humana explícita de esta entrega y primera compilación ARM64.
