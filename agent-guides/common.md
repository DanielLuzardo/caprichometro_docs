# common.md — Caprichómetro

Guía compartida para trabajar en las aplicaciones Android e iOS de Caprichómetro. Léela junto con la guía de la plataforma correspondiente. Las instrucciones concretas del usuario determinan el alcance de cada tarea.

## 1. Descripción y objetivo del proyecto

Caprichómetro es una aplicación social en la que una persona publica una pregunta sobre un capricho, una compra o un plan, ofrece dos respuestas y deja que sus amigos voten. El objetivo del producto es que cada votación permanezca abierta durante **cinco minutos**.

El proyecto incluye registro e inicio de sesión, perfiles identificados por un nombre de usuario único, búsqueda de usuarios, solicitudes de amistad, lista de amigos y creación de caprichos. Las interfaces son nativas: Kotlin y Jetpack Compose en Android; Swift y SwiftUI en iOS. Firebase Authentication gestiona las cuentas y Cloud Firestore almacena los datos de la aplicación.

La duración de cinco minutos es un requisito del producto. Las fotos, la cuenta atrás y la votación completa no deben darse por implementadas en ambas plataformas: comprueba el estado del código y diferencia las funciones disponibles de las acordadas para después.

Se ha acordado organizar el proyecto en tres repositorios: caprichometro_android, caprichometro_iOS y `caprichometro_docs`. El repositorio de documentación se utilizará como submódulo Git de las aplicaciones. La creación de este repositorio no implica que los otros repositorios ya se hayan separado ni que los submódulos estén instalados.

## 2. Reglas generales para modificar el código

- Mantén la arquitectura hexagonal y la separación entre dominio, casos de uso, presentación y adaptadores de Firebase.
- Realiza cambios pequeños relacionados con la petición. Conserva los contratos públicos y evita reorganizaciones, renombrados o cambios de dependencias que no sean necesarios.
- Añade validaciones, restricciones de datos y comportamientos nuevos solo cuando formen parte de lo que pide el usuario. Que una mejora sea posible no la convierte en un requisito del proyecto.
- Respeta la modalidad solicitada: si el usuario pide explicación, diseño visual o código para copiar, entrega eso sin editar la aplicación; si autoriza cambios directos, realiza el trabajo dentro de ese alcance.
- Trabaja en la plataforma autorizada. Se puede consultar la otra aplicación para comprobar compatibilidad; modificarla requiere que forme parte de la petición.
- Antes de cambiar el esquema de Firestore, revisa quién escribe y quién lee los datos en ambas plataformas. La implementación de una app no demuestra por sí sola que el formato sea compatible.
- Comprueba los archivos actuales antes de afirmar qué está implementado. El historial de conversación y los README pueden quedar desactualizados.
- Documenta las incompatibilidades y los asuntos pendientes sin dar por resuelta una decisión que el equipo todavía no ha tomado.

## 3. Estructura del proyecto

El repositorio de documentación tiene esta estructura base:

```text
caprichometro_docs/
├── README.md
├── agent-guides/
│   ├── common.md
│   └── ios.md
├── product/
├── architecture/
│   └── decisions/
└── development/
```

`agent-guides/` contiene instrucciones de trabajo. Los flujos del producto pertenecen a `product/`; la arquitectura, el contrato de datos y las decisiones técnicas, a `architecture/`; las convenciones de Git y de pruebas, a `development/`. La guía Android y los documentos detallados se añadirán cuando se preparen: no los cites como archivos existentes antes de comprobarlo.

En las aplicaciones, organiza el código con estas responsabilidades:

- **Domain:** entidades, reglas puras y protocolos de repositorio. No importa SDK de Firebase ni frameworks de interfaz.
- **Application:** casos de uso que coordinan operaciones mediante los protocolos del dominio.
- **Infrastructure:** implementaciones de los puertos, acceso a Firebase e integración con servicios externos. La estructura actual incluye aquí las vistas, los ViewModels, la composición de dependencias y el arranque de la app.

Mantén los módulos de compilación actuales. Esta organización no exige crear un módulo Gradle o un paquete Swift por cada carpeta.

Cuando se integre el submódulo, cada repo de aplicación tendrá un `AGENTS.md` raíz que indique leer `shared-docs/agent-guides/common.md` y su guía de plataforma. Cada app fijará una revisión concreta de documentación. La actualización automática de esa revisión mediante pull requests es una mejora propuesta, todavía no configurada.

## 4. Convenciones de código

- Usa nombres de archivos, clases, propiedades, funciones y pruebas en inglés. Emplea términos coherentes: `Caprice`, `UserProfile`, `Friendship`, `username` y `requestedBy`.
- Muestra los textos de interfaz en español y explica los cambios al usuario en español, salvo que pida otro idioma.
- Prefiere funciones pequeñas, responsabilidades concretas e inyección de dependencias. Evita introducir patrones que no resuelvan una necesidad del proyecto.
- Los ViewModels llaman a casos de uso; los casos de uso dependen de protocolos. Las implementaciones de Firebase quedan en infraestructura.
- Representa errores esperados de forma explícita y tradúcelos a mensajes comprensibles. Conserva el motivo técnico para el diagnóstico sin mostrar información sensible.
- No cambies nombres persistidos para hacerlos coincidir con las convenciones locales del lenguaje. Por ejemplo, la propiedad Swift `userID` se guarda actualmente como `userId`.

Como referencia inicial, el formato verificado durante este trabajo es:

| Ubicación | Campos y tipos relevantes |
| --- | --- |
| `users/{uid}` | `username`: string; `createdAt`: Timestamp de Firestore. El UID es el ID del documento. |
| `usernames/{username}` | `uid`: string. El ID es el nombre de usuario normalizado. |
| `friendships/{friendshipID}` | `memberIDs`: array de dos UID; `requestedBy`: string; `status`: string; `createdAt` y `updatedAt`: Timestamp de Firestore. |
| `caprices/{documentID}` | `userId`, `type`, `question`, `answer1`, `answer2`: string; `timestamp`: entero de milisegundos desde Unix epoch. |

Los estados de amistad son exactamente `pending`, `accepted` y `declined`. El ID de relación se construye ordenando los dos UID y uniéndolos con `_`. Algunas escrituras Android incluyen un campo adicional `id`; iOS utiliza el ID del documento. No conviertas ese campo adicional en un requisito nuevo sin coordinar ambos lectores.

Los perfiles y las amistades usan Timestamp, mientras que el campo actual `caprices.timestamp` usa milisegundos numéricos. Conserva esa diferencia mientras no se acuerde una migración.

## 5. Interfaz y experiencia de usuario

- Mantén las pantallas claras y ajusta los cambios visuales al alcance solicitado. Se ha priorizado una interfaz sencilla antes de añadir efectos o elementos decorativos.
- Usa el nombre de usuario como identidad social. Muestra `@usuario` en la interfaz; guarda y busca el nombre normalizado sin `@`.
- En la pantalla de amigos, respeta el orden acordado: buscador, solicitudes pendientes y lista completa de amigos aceptados. La búsqueda debe seguir siendo accesible al incorporar nuevas secciones.
- Conserva los estados de carga, contenido, lista vacía y error existentes en cada flujo.
- Una pregunta de capricho tiene dos opciones de respuesta. Las fotos y el contador se incorporarán sin sustituir ese flujo.
- El criterio acordado para mejorar Android es omitir solamente la solicitud cuyo remitente no tenga perfil y seguir mostrando las demás. No inventes un perfil de reemplazo para ese flujo ni ocultes los errores reales de red o permisos. Esta mejora no debe darse por aplicada a iOS sin revisar y modificar su caso de uso en una tarea autorizada.

## 6. Validación, pruebas y ejecución

- Las validaciones trabajadas son el formato y disponibilidad del username, el formato del correo y la longitud mínima de la contraseña de registro. Los detalles de la implementación iOS están en su guía.
- Mantén la normalización del username al registrar y buscar y la reserva del nombre único ya implementada.
- Conserva las pruebas unitarias existentes y los dobles de repositorio que permiten ejecutarlas sin Firebase real.
- Ejecuta las comprobaciones relacionadas con el cambio solicitado usando los comandos y targets del proyecto.
- Para cambios solo de Markdown, revisa estructura, referencias y formato; no es necesario arrancar simuladores.
- Nunca afirmes que una compilación, prueba o comprobación manual ha pasado si no se ha ejecutado.

## 7. Seguridad y tratamiento de datos

- Una cuenta en Firebase Authentication y un perfil en Firestore son registros distintos. Iniciar sesión no garantiza que exista `users/{uid}` ni su índice en `usernames`.
- La reserva del nombre y la escritura de su perfil deben ser coherentes. Evita reutilizar `displayName` como sustituto automático de `username`.
- Utiliza el UID de la sesión autenticada para identificar al propietario o participante. No confíes únicamente en un UID enviado desde un formulario.
- No expongas contraseñas, tokens, claves privadas, cuentas de servicio ni datos personales en logs, documentos o fixtures. Usa datos ficticios en ejemplos.
- No añadas el Admin SDK ni credenciales de administrador a las aplicaciones móviles.
- Firestore, Auth y Storage pueden tener datos inconsistentes. Distingue documento ausente, documento mal formado y operación denegada; no conviertas todos esos casos en una lista vacía.
- Cambiar reglas, índices, datos reales o funciones desplegadas requiere que forme parte del trabajo solicitado. Evita sustituir reglas globales durante un cambio de interfaz o de una sola funcionalidad.

## 8. Documentación y entrega de cambios

- Mantén esta guía para los acuerdos duraderos. Los detalles del producto, los esquemas completos y las decisiones extensas deben vivir en sus documentos específicos cuando se creen.
- Distingue siempre **implementado**, **planificado** y **pendiente de decidir**. Actualiza la documentación con el comportamiento real del código.
- El flujo Git acordado es sencillo: `main` o `master` para versiones estables, `develop` para integración y ramas `feature/...` para funcionalidades. En repos separados no hace falta añadir la plataforma al nombre de `develop`.
- Ejemplos de ramas: `feature/authentication`, `feature/friendships`, `feature/caprices`, `feature/caprice-photos` y `feature/caprice-timer`. Las funcionalidades se integran mediante pull request a `develop`.
- Escribe los títulos y descripciones de commit en inglés. Usa `feat` para funcionalidad, `fix` para correcciones, `test` para pruebas, `docs` para documentación y `chore` para organización o mantenimiento.
- Respeta las ramas y cambios locales existentes. No cambies de rama, crees commits, publiques cambios ni actualices referencias del submódulo por el mero hecho de editar un documento: hazlo cuando forme parte de la tarea autorizada.
- Entrega un resumen de archivos afectados, comportamiento resultante, comprobaciones realizadas y limitaciones pendientes. Cuando el usuario escriba el código, da pasos ordenados y aclara qué se añade y qué se sustituye.

## 9. Verificación de cambios (obligatorio)

Antes de dar por terminada una tarea, el agente debe:

- Comprobar que los cambios cumplen la petición y se limitan al repositorio y a los archivos autorizados.
- Revisar la dirección de dependencias y evitar introducir Firebase o UI en las capas internas.
- Revisar nombres, tipos y lectores de datos compartidos cuando cambie el contrato de Firebase.
- Comprobar que las instrucciones no presentan propuestas o tareas pendientes como funcionalidades terminadas.
- Revisar el diff, los enlaces y la documentación afectados; en documentos Markdown, comprobar los apartados y el formato.
- Indicar los archivos creados o modificados y el resultado de las comprobaciones efectivamente ejecutadas.
- Diferenciar pruebas automáticas, comprobaciones manuales y revisión de código o documentación.
- Señalar los errores, verificaciones no realizadas y bloqueos concretos, sin inventar resultados.
