# Caprichómetro — documentación

Este es el repositorio de documentación compartida de Caprichómetro. Las aplicaciones Android e iOS se nutren de sus guías, el contrato de Firebase, las reglas, los fixtures y las decisiones técnicas. Ambas incorporan este repositorio como submódulo en `shared-docs/`.

## Autoría y reparto del trabajo

**Grupo de prácticas 14 · PAMN**

Cada uno desarrolló una aplicación completa. **Daniel Luzardo Martín se encargó de iOS** con Swift y SwiftUI, y **Adrián Robaina Mejías se encargó de Android** con Kotlin y Jetpack Compose. Cada uno implementó en su plataforma todas las pantallas, la lógica de la aplicación, la conexión con Firebase y las pruebas.

Muchas veces decidíamos juntos cómo implementar una funcionalidad. Después, uno de los dos la desarrollaba primero en su plataforma y el otro tomaba esa versión como referencia para reproducir su diseño y comportamiento con la mayor fidelidad posible. Según la funcionalidad, unas veces empezábamos por iOS y otras por Android.

Estas son las áreas en las que más se centró cada uno.

| Daniel Luzardo Martín · iOS | Adrián Robaina Mejías · Android |
|---|---|
| Registro, inicio de sesión y gestión de sesiones. | Creación y publicación de caprichos y selección de audiencia. |
| Búsqueda de usuarios, solicitudes de amistad y bloqueos. | Votaciones, rectificación del voto, veredictos y decisión final del autor. |
| Diseño de la interfaz y experiencia de usuario. | Perfil, recuerdos y estadísticas. |
| Comentarios y notificaciones de actividad. | Compresión de imágenes en WebP y gestión de la caché. |
| Navegación y ajustes en ambas apps para que las pantallas se vieran y funcionaran de forma parecida. | Optimización del arranque, las consultas a Firestore y la carga progresiva de publicaciones. |

**Trabajo compartido**

Juntos definimos la arquitectura hexagonal y el modelo de datos de Firebase. Acordamos cómo guardar y leer la información para que, por ejemplo, un capricho publicado desde Android se pudiera ver, comentar y votar desde iOS, y viceversa.

También revisamos la accesibilidad de ambas aplicaciones, preparamos pruebas automatizadas y mediciones de rendimiento, configuramos la integración continua y redactamos la documentación. Durante el desarrollo comparamos las dos versiones para detectar diferencias y corregirlas en cada plataforma.

## Repositorios de las aplicaciones

- **Android:** [Caprichometro-Android](https://github.com/adrianrobaina102/Caprichometro-Android).
- **iOS:** [caprichometro_ios](https://github.com/DanielLuzardo/caprichometro_ios).

Los dos proyectos consultan `shared-docs/` como referencia común para mantener los mismos acuerdos de datos y comportamiento. Al implementar o cambiar una funcionalidad, esta documentación se actualiza para que ambos equipos trabajen con el mismo contexto.

## Documentos disponibles

| Documento | Contenido |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Entrada para la IA y reglas para mantener esta documentación. |
| [Guía común](agent-guides/common.md) | Acuerdos compartidos de producto, arquitectura y desarrollo. |
| [Guía Android](agent-guides/android.md) | Particularidades de Kotlin, Jetpack Compose, Gradle, App Check y pruebas en Android. |
| [Guía iOS](agent-guides/ios.md) | Particularidades de SwiftUI, composición y pruebas de iOS. |
| [Servicios, Librerías y Licencias](architecture/services-and-libraries.md) | Configuración Firebase sin credenciales, dependencias con versiones/licencias y fuentes. |
| [Auditoría de accesibilidad y usabilidad](architecture/accessibility-audit-2026-11-29.md) | Revisión estática Android (WCAG2ICT, TalkBack, objetivos táctiles, contraste) y remediación aplicada. |
| [Contrato de Firebase](architecture/firebase-data-contract.md) | Colecciones, campos, estados de amistad, ubicación aproximada (`nearbyCell` / `locationCell`) y bloqueos. |
| [Reglas de Firestore](firebase/firestore.rules) | Reglas versionadas de Firestore, con permisos y validación de comentarios. |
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
agent-guides/             Instrucciones comunes y de cada plataforma.
architecture/             Contrato de datos compartido, servicios/librerías, ADRs y detalle por módulo.
captures/                 Capturas de pantalla de la aplicación.
contracts/                Fixtures JSON canónicos compartidos para validar el esquema Firestore.
development/              Convenciones de Git y actualización del submódulo.
firebase/                 Reglas e índices de Firestore.
```

El flujo de Git permite integrar una rama funcional en `develop` directamente cuando trabaja una sola persona. Las pull requests son opcionales, salvo que las reglas del repositorio las exijan.
