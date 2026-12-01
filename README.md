# Caprichómetro — documentación

Guías y contrato de datos compartidos de Caprichómetro para Android e iOS. Las aplicaciones incorporan este repositorio como submódulo en `shared-docs/`.

## Documentos disponibles

| Documento | Contenido |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Entrada para la IA y reglas para mantener esta documentación. |
| [Guía común](agent-guides/common.md) | Acuerdos compartidos de producto, arquitectura y desarrollo. |
| [Guía Android](agent-guides/android.md) | Particularidades de Kotlin, Jetpack Compose, Gradle, App Check y pruebas en Android. |
| [Guía iOS](agent-guides/ios.md) | Particularidades de SwiftUI, composición y pruebas de iOS. |
| [Roadmap Android y ampliación iOS](roadmaps/ROADMAP.md) | Hoja de ruta compartida, estado real por plataforma, auditoría técnica y tareas pendientes. |
| [Producto, Requisitos y UX](product/requirements.md) | Objetivos, alcance, actores, requisitos verificables (`RF`/`RNF`), navegación y trabajo futuro. |
| [Plan de Pruebas y Demo](testing/test-plan.md) | Estrategia QA, casos de prueba funcionales y de error, dispositivos y guion de demostración. |
| [Servicios, Librerías y Licencias](architecture/services-and-libraries.md) | Configuración Firebase sin credenciales, dependencias con versiones/licencias y fuentes. |
| [Auditoría de accesibilidad y usabilidad](architecture/accessibility-audit-2026-11-29.md) | Revisión estática Android (WCAG2ICT, TalkBack, objetivos táctiles, contraste) y remediación aplicada. |
| [Contrato de Firebase](architecture/firebase-data-contract.md) | Colecciones, campos, estados de amistad, ubicación aproximada (`nearbyCell` / `locationCell`) y bloqueos. |
| [Reglas de Firestore](firebase/firestore.rules) | Copia versionada de las reglas desplegadas, con permisos y validación de comentarios. |
| [Fixtures JSON de Contrato](contracts/README.md) | JSON canónicos compartidos entre Android e iOS para pruebas unitarias de mapeo e invariantes Firestore. |
| [Decisiones Técnicas (ADRs)](architecture/decisions/README.md) | Registro inicial de decisiones de diseño (*Base64/Spark*, *privacidad por celdas 0,05°*, *cache-first sin backend*). |
| [Módulos de Arquitectura](architecture/README.md) | Índice de arquitectura: Hexagonal, Usuarios/Perfil, Caprichos, Votaciones (`voting.md`) y Notificaciones. |
| [Arquitectura Hexagonal](architecture/modules/hexagonal-architecture.md) | Capas, diagrama de dependencias, patrones de diseño, fábrica manual y QA/CI. |
| [Usuarios, Amigos y Perfil](architecture/modules/users-and-profile.md) | Auth/Google Sign-In, amistades/bloqueos/invitaciones VIP, recuerdos y estadísticas. |
| [Caprichos y Feeds](architecture/modules/caprices.md) | Validación, WebP/Base64, audiencia selectiva, feeds *Amigos* / *General* cache-first y distancias. |
| [Votaciones y Veredicto](architecture/modules/voting.md) | Voto transaccional, `PollState`, `StandardVerdictStrategy`, ubicación y decisión final. |
| [Temporizador y Notificaciones](architecture/modules/notifications.md) | Ventana de 5 minutos (`PollTiming`), alarmas locales, escucha unificada y deep-link por ID. |
| [Flujo de Git](development/git-workflow.md) | Ramas funcionales, commits atómicos (`docs:`) y actualización de `shared-docs`. |
| [Equipo, Proceso y Entrega](development/team-and-process.md) | Reparto de tareas, hitos/PRs y checklist de entrega PAMN. |
| [Registro de IA Generativa](development/ai-usage-log.md) | Declaración de uso de IA, reglas de control y ejemplos revisados. |

## Estructura

```text
agent-guides/             Instrucciones comunes y de cada plataforma.
product/                  Requisitos funcionales/no funcionales, navegación y alcance.
architecture/             Contrato de datos compartido, servicios/librerías y arquitecturas modulares.
architecture/decisions/   Registro inicial de decisiones técnicas (ADR-001..003).
contracts/                Fixtures JSON canónicos compartidos para validar el esquema Firestore.
development/              Convenciones de Git, equipo, proceso y registro de IA.
roadmaps/                 Hoja de ruta y paridad por plataforma.
testing/                  Plan de pruebas, casos verificables y guía de demostración.
```

El estado actual detallado por plataforma figura en la [hoja de ruta](roadmaps/ROADMAP.md), distinguiendo lo implementado de las diferencias abiertas. Ambas apps cubren autenticación (email y Google), amistades/bloqueos/invitaciones por @username, creación con fotos WebP y audiencia selectiva, perfil con recuerdos/estadísticas/foto/bio, votaciones en tiempo real con decisión final y avisos locales, además del feed público optativo **General**. iOS carga General progresivamente desde la caché local, luego una primera página de 5 y páginas posteriores de 20; agrupa las publicaciones a más de 50 km bajo «Caprichos lejos de ti». Android añade revelado de 5 en 5, paginación manual en memoria, distancia y secciones también en Amigos, rectificación de decisión final, R8 en release, Firebase App Check y CI con 213 tests JUnit 5. Las diferencias abiertas se enumeran al final del roadmap. El contrato compartido está en [firebase-data-contract.md](architecture/firebase-data-contract.md).

El flujo de Git permite integrar una rama funcional en `develop` directamente cuando trabaja una sola persona. Las pull requests son opcionales, salvo que las reglas del repositorio las exijan.
