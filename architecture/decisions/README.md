# Decisiones Técnicas (ADR) — Caprichómetro

Registro inicial de decisiones de arquitectura (**Architecture Decision Records**) adoptadas de forma conjunta entre Android e iOS. Resume **por qué** se eligió cada solución en esta etapa y cuándo conviene revisarla al pasar a producción.

---

## Índice de Decisiones

| ID | Título | Estado | Ámbito |
| --- | --- | --- | --- |
| [**ADR-001**](001-base64-webp-spark-y-cache-ram.md) | Imágenes WebP en Base64 (plan Spark 0 €) y caché RAM acotada a 4 MiB | Vigente (reversible por puerto) | Android e iOS |
| [**ADR-002**](002-celdas-aproximadas-privacidad-y-general.md) | Privacidad de ubicación mediante celdas de `0,05°` (`nearbyCell` / `locationCell`) | Vigente | Android e iOS |
| [**ADR-003**](003-operacion-sin-backend-cache-y-seguridad.md) | Operación sin servidor propio: carga *cache-first*, listener unificado y App Check | Vigente (escalado futuro) | Android e iOS |

---

## Plantilla rápida para nuevas decisiones

```markdown
# ADR-00X: Título breve de la decisión

- **Estado:** Propuesta | Vigente | Sustituida por ADR-00Y
- **Fecha:** AAAA-MM-DD

## Contexto
Qué problema técnico o restricción del proyecto motiva esta decisión.

## Decisión
Qué solución se adopta y qué piezas principales intervienen.

## Alternativas descartadas
Qué opciones se valoraron y por qué no encajan ahora.

## Consecuencias y revisión futura
Ventajas, límites conocidos y cuándo habría que cambiarla.
```
