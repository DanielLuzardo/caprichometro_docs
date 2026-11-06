# AGENTS.md — caprichometro_docs

Este repositorio contiene la documentación compartida de Caprichómetro para Android e iOS.

## Documentos de referencia

Consulta los documentos relacionados con la tarea:

- [common.md](agent-guides/common.md): acuerdos e instrucciones compartidas.
- [android.md](agent-guides/android.md): particularidades de Kotlin, Jetpack Compose, Gradle y Android Studio.
- [ios.md](agent-guides/ios.md): particularidades de Swift, SwiftUI y Xcode.
- [Hoja de Ruta Compartida](roadmaps/ROADMAP.md): estado de paridad real entre Android e iOS, fases del proyecto y tareas pendientes de cada plataforma.
- [Contrato de Firebase](architecture/firebase-data-contract.md): colecciones, campos, tipos y diferencias entre clientes.
- [Flujo de Git](development/git-workflow.md): ramas acordadas, commits y actualización del submódulo.


## Mantenimiento de la documentación

- Documenta los acuerdos expresos y el funcionamiento comprobado. Distingue lo implementado de lo pendiente.
- **Actualización obligatoria del Roadmap (`roadmaps/ROADMAP.md`):** Cada vez que se complete una funcionalidad en Android o iOS, o cuando se sincronicen avances entre repositorios, el agente **DEBE** contrastar el código real de ambos repositorios (`Caprichometro-Android` y `caprichometro_ios`) y actualizar `roadmaps/ROADMAP.md` (junto con la guía de la plataforma y los esquemas de `architecture/modules/`) para reflejar exactamente qué está terminado y qué queda pendiente en cada plataforma.
- **Commits estrictamente atómicos (Atomic Commits):** Cada commit debe ser pequeño, indivisible y enfocado en una única tarea o cambio lógico concreto. Queda prohibido agrupar múltiples tareas o funcionalidades independientes en un único commit grande.
- **Explicación y muestra obligatoria del código implementado:** Cada vez que el agente implemente o modifique código, **DEBE mostrar los fragmentos de código clave** que ha creado o modificado en su respuesta al usuario y **explicar por encima cómo funciona** y qué hace cada parte antes de dar por cerrada la tarea.
- No añadas funcionalidades, validaciones, restricciones o tareas que el usuario no haya pedido.
- Mantén las instrucciones compartidas en `common.md` y solo las particularidades en las guías de plataforma.
- Conserva los nueve apartados existentes de las guías `common.md`, `android.md` e `ios.md`.
- Mantén el esquema de datos en el contrato de Firebase y el procedimiento de Git en su documento. Enlaza a ellos para evitar duplicaciones.
- Escribe documentación breve en español y conserva los identificadores del código en inglés.
- Las tareas de este repositorio modifican documentación. Los cambios en las apps o en Firebase deben formar parte de una petición que los autorice.
- **Prefijo de commits obligatorio:** Cualquier commit realizado dentro de este repositorio (`caprichometro_docs`) o que modifique únicamente documentación debe usar el prefijo `docs:` (por ejemplo, `docs: update Android guide and commit rules`), nunca `feat:`, `fix:` ni `refactor:`.

## Comprobación y entrega

Revisa el formato Markdown, las referencias y la coherencia entre los documentos afectados. Para cambios de documentación basta esta revisión; no es necesario ejecutar las apps.

Al terminar, indica los archivos afectados y las comprobaciones realizadas. No afirmes haber compilado o probado código si solo has revisado documentación.
