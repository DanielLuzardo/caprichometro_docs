# Caprichómetro — documentación

Este es el repositorio de documentación compartida de Caprichómetro. Las aplicaciones Android e iOS se nutren de sus guías, el contrato de Firebase, las reglas, los fixtures y las decisiones técnicas. Ambas incorporan este repositorio como submódulo en `shared-docs/`.

## Repositorios de las aplicaciones

- **Android:** [Caprichometro-Android](https://github.com/adrianrobaina102/Caprichometro-Android).
- **iOS:** [caprichometro_ios](https://github.com/DanielLuzardo/caprichometro_ios).

Los dos proyectos consultan `shared-docs/` como referencia común para mantener los mismos acuerdos de datos y comportamiento. Al implementar o cambiar una funcionalidad, esta documentación se actualiza para que ambos equipos trabajen con el mismo contexto.

## Documentos disponibles

| Documento | Contenido |
| --- | --- |
| [Memoria PAMN](memoria-pamn-inicial.md) | Memoria principal del proyecto (requisitos, UX, arquitectura, datos, pruebas, proceso, IA y trabajo futuro). |
| [Enlaces a repositorios](enlaces-repositorios.txt) | URLs de los repositorios del proyecto. |
| [AGENTS.md](AGENTS.md) | Entrada para la IA y reglas para mantener esta documentación. |
| [Guía común](agent-guides/common.md) | Acuerdos compartidos de producto, arquitectura y desarrollo. |
| [Guía Android](agent-guides/android.md) | Particularidades de Kotlin, Jetpack Compose, Gradle, App Check y pruebas en Android. |
| [Guía iOS](agent-guides/ios.md) | Particularidades de SwiftUI, composición y pruebas de iOS. |
| [Servicios, Librerías y Licencias](architecture/services-and-libraries.md) | Configuración Firebase sin credenciales, dependencias con versiones/licencias y fuentes. |
| [Auditoría de accesibilidad y usabilidad](architecture/accessibility-audit-2026-11-29.md) | Revisión estática Android (WCAG2ICT, TalkBack, objetivos táctiles, contraste) y remediación aplicada. |
| [Contrato de Firebase](architecture/firebase-data-contract.md) | Colecciones, campos, estados de amistad, ubicación aproximada (`nearbyCell` / `locationCell`) y bloqueos. |
| [Reglas de Firestore](firebase/firestore.rules) | Copia versionada de las reglas desplegadas, con permisos y validación de comentarios. |
| [Fixtures JSON de Contrato](contracts/README.md) | JSON canónicos compartidos entre Android e iOS para pruebas unitarias de mapeo e invariantes Firestore. |
| [Decisiones Técnicas (ADRs)](architecture/decisions/README.md) | Registro inicial de decisiones de diseño (*Base64/Spark*, *privacidad por celdas 0,05°*, *cache-first sin backend*). |
| [Arquitectura Hexagonal](architecture/modules/hexagonal-architecture.md) | Capas, diagrama de dependencias, patrones de diseño, fábrica manual y QA/CI. |
| [Usuarios, Amigos y Perfil](architecture/modules/users-and-profile.md) | Auth/Google Sign-In, amistades/bloqueos/invitaciones VIP, recuerdos y estadísticas. |
| [Caprichos y Feeds](architecture/modules/caprices.md) | Validación, WebP/Base64, audiencia selectiva, feeds *Amigos* / *General* cache-first y distancias. |
| [Votaciones y Veredicto](architecture/modules/voting.md) | Voto transaccional, `PollState`, `StandardVerdictStrategy`, ubicación y decisión final. |
| [Temporizador y Notificaciones](architecture/modules/notifications.md) | Ventana de 5 minutos (`PollTiming`), alarmas locales, escucha unificada y deep-link por ID. |
| [Flujo de Git](development/git-workflow.md) | Ramas funcionales, commits atómicos (`docs:`) y actualización de `shared-docs`. |

## Estructura

```text
memoria-pamn-inicial.md   Memoria final del proyecto (visión global, casos de uso y diagramas).
enlaces-repositorios.txt  Listado de repositorios del proyecto.
agent-guides/             Instrucciones comunes y de cada plataforma.
architecture/             Contrato de datos compartido, servicios/librerías, ADRs y detalle por módulo.
captures/                 Capturas de pantalla de la aplicación.
contracts/                Fixtures JSON canónicos compartidos para validar el esquema Firestore.
development/              Convenciones de Git y actualización del submódulo.
firebase/                 Reglas e índices de Firestore.
```

El flujo de Git permite integrar una rama funcional en `develop` directamente cuando trabaja una sola persona. Las pull requests son opcionales, salvo que las reglas del repositorio las exijan.
