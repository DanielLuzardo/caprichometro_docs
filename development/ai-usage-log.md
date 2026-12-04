# Declaración y Registro de Uso de IA Generativa — Caprichómetro

> Documento base alineado con el apartado **9 (Uso de herramientas de IA generativa)** de la memoria PAMN.

---

## 1. Declaración general

Durante el desarrollo del proyecto se utilizaron asistentes de **IA generativa** como herramienta de apoyo al diseño modular, refactorización, generación de pruebas unitarias, análisis de accesibilidad y redacción de documentación técnica. **Todo el código y documentación generados fueron revisados, comprendidos, adaptados y verificados mediante compilación, análisis estático (`lintDebug`), pruebas automatizadas y ejecución real por el equipo.**

- **Herramientas utilizadas:** `[COMPLETAR POR EL EQUIPO: ej. Antigravity (Gemini / Claude), GitHub Copilot / ChatGPT / Xcode coding assistant — especificar exactamente las usadas por ambos integrantes]`.

---

## 2. Reglas de control aplicadas al uso de IA

Para evitar inconsistencias entre plataformas, alucinaciones o degradación arquitectónica, el equipo definió restricciones explícitas en [`AGENTS.md`](../AGENTS.md) y en [`agent-guides/`](../agent-guides/common.md):
- Respetar la **Arquitectura Hexagonal** (prohibido importar Firebase o UI en `domain/` y `application/`).
- No inventar datos ni reportar tests sin observar su salida real.
- Mantener el contrato compartido en [`firebase-data-contract.md`](../architecture/firebase-data-contract.md) y [`test-plan.md`](../testing/test-plan.md) tras cada avance.
- Commits atómicos y separación estricta entre repositorios de código y documentación.

---

## 3. Ejemplos representativos de uso, revisión y validación

| Área / Módulo | Finalidad del apoyo | Ejemplo representativo de instrucción | Cómo se revisó, adaptó y comprobó |
|---|---|---|---|
| **Arquitectura y refactoring (`ui/`, `usecase/`)** | Dividir pantallas y ViewModels monolíticos en componentes y casos de uso de acción única. | *«Extrae los subcomponentes visuales de `HomeFeedComponents` y separa el flujo de feeds en `HomeFeedViewModel` manteniendo la regla de dependencias.»* | Se revisaron manualmente los imports, se ajustaron estados `StateFlow` y se validó automáticamente con `HexagonalBoundariesTest`. |
| **Pruebas unitarias y fixtures (`test/`, `contracts/`)** | Generar baterías de tests para casos límite (concurrencia en votos, bloqueos, traductor de errores). | *«Crea tests unitarios JUnit 5 + MockK para `ActivePollViewModel` verificando doble pulsación concurrente y rechazo por cierre.»* | Se detectó y corrigió un margen temporal demasiado justo (`180 ms` → `900 ms`) y se comprobó la ejecución real (`213/213` en verde). |
| **Accesibilidad y contraste (`ui/`, `strings.xml`)** | Auditar pantallas Compose frente a WCAG2ICT y corregir semántica TalkBack y áreas táctiles. | *«Revisa cada pantalla frente a criterios WCAG y amplía áreas táctiles a 48 dp sin romper la estética ni los Smoke Tests existentes.»* | El equipo revisó los criterios en `accessibility-audit-2026-11-29.md`, se ajustó el tono `#65656E` tras fallar un primer cálculo en `WcagContrastVerificationTest` y se verificó con `lintDebug` (`0` errores). |
| **iOS: tests del feed de Amigos** | Codex ayudó a adaptar XCTest al cambio de consultas individuales a consultas por lotes. | *«Arregla los tests del feed de Amigos para que comprueben la carga por lotes.»* | Se revisaron las aserciones y los dobles de repositorio para verificar bloques de 30 autores y un máximo de ocho peticiones simultáneas (`49b87f9`). |
| **iOS: aviso al editar un capricho** | Codex rastreó de dónde salía la pregunta anterior en el aviso de cierre. | *«Las notificaciones de un capricho editado siguen mostrando el título viejo.»* | Se revisó la integración entre el caso de uso y el adaptador de avisos. Se comprobó la compilación para simulador con la renovación del aviso pendiente y el vencimiento original (`d89513b`). |
| **Ciclo de vida, comentarios y depuración (`data/`, `ui/`)** | Implementar edición/borrado/denuncia de caprichos, comentarios reales y diagnosticar fallos en dispositivo físico. | *«Revisa por qué falla la denuncia con `PERMISSION_DENIED` y por qué crashea el listener de comentarios al arrancar.»* | Se contrastó `FirestoreCapriceReportRepository` con `firestore.rules` (corrigiendo `reporterUserId` y `capriceId`), se capturó `FAILED_PRECONDITION` en `logcat` y se validó en Samsung `SM-A536B`. |
