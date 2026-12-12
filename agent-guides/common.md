# common.md — Caprichómetro

Guía compartida para trabajar en las aplicaciones Android e iOS de Caprichómetro. Léela junto con la guía de la plataforma correspondiente. Las instrucciones concretas del usuario determinan el alcance de cada tarea.

## 1. Descripción y objetivo del proyecto

Caprichómetro es una aplicación social en la que una persona publica una pregunta sobre un capricho, una compra o un plan, ofrece dos respuestas y deja que sus amigos voten. El objetivo del producto es que cada votación permanezca abierta durante **cinco minutos**.

El proyecto incluye registro e inicio de sesión, perfiles identificados por un nombre de usuario único, búsqueda de usuarios, solicitudes de amistad, lista de amigos, pantalla de perfil con recuerdos/ajustes y creación de caprichos. Las interfaces son nativas: Kotlin y Jetpack Compose en Android; Swift y SwiftUI en iOS. Firebase Authentication gestiona las cuentas y Cloud Firestore almacena los datos de la aplicación.

La duración de cinco minutos es un requisito del producto. Para conocer el comportamiento implementado, consulta las guías de plataforma y los documentos de módulos; no uses notas históricas como estado actual.

Se ha acordado organizar el proyecto en tres repositorios: `Caprichometro-Android`, `Caprichometro-iOS` y `caprichometro_docs`. El repositorio de documentación se utiliza como submódulo Git (`shared-docs/`) de las aplicaciones. Las aplicaciones Android e iOS ya cuentan con repositorios independientes y el submódulo integrado.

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

El repositorio contiene las guías de plataforma, la memoria, los documentos de arquitectura, capturas, fixtures de contrato, reglas de Firebase y convenciones de Git:

```text
caprichometro_docs/
├── AGENTS.md
├── README.md
├── agent-guides/
├── architecture/
│   ├── accessibility-audit-2026-11-29.md
│   ├── decisions/
│   ├── firebase-data-contract.md
│   ├── modules/
│   └── services-and-libraries.md
├── captures/
├── contracts/
├── development/
├── firebase/
│   ├── firestore.indexes.json
│   └── firestore.rules
├── firebase.json
├── enlaces-repositorios.txt
└── memoria-pamn-inicial.md
```

`agent-guides/` contiene instrucciones. Los flujos y decisiones técnicas están documentados en `architecture/`; los datos comunes, en el contrato de Firebase. No des por existentes rutas que no estén en el repositorio.

En las aplicaciones, organiza el código con estas responsabilidades:

- **Domain:** entidades, reglas puras y protocolos de repositorio. No importa SDK de Firebase ni frameworks de interfaz.
- **Application:** casos de uso que coordinan operaciones mediante los protocolos del dominio.
- **Infrastructure:** implementaciones de los puertos, acceso a Firebase e integración con servicios externos. La estructura actual incluye aquí las vistas, los ViewModels, la composición de dependencias y el arranque de la app.

Mantén los módulos de compilación actuales. Esta organización no exige crear un módulo Gradle o un paquete Swift por cada carpeta.

Cada repo de aplicación utiliza un `AGENTS.md` raíz que indica leer `shared-docs/agent-guides/common.md` y su guía de plataforma. Cada app fija una revisión concreta de documentación. La actualización automática de esa revisión mediante pull requests es una mejora propuesta, todavía no configurada.

## 4. Convenciones de código

- Usa nombres de archivos, clases, propiedades, funciones y pruebas en inglés. Emplea términos coherentes: `Caprice`, `UserProfile`, `Friendship`, `username` y `requestedBy`.
- Muestra los textos de interfaz en español y explica los cambios al usuario en español, salvo que pida otro idioma.
- Prefiere funciones pequeñas, responsabilidades concretas e inyección de dependencias. Evita introducir patrones que no resuelvan una necesidad del proyecto.
- Los ViewModels llaman a casos de uso; los casos de uso dependen de protocolos. Las implementaciones de Firebase quedan en infraestructura.
- Representa errores esperados de forma explícita y tradúcelos a mensajes comprensibles. Conserva el motivo técnico para el diagnóstico sin mostrar información sensible.
- No cambies nombres persistidos para hacerlos coincidir con las convenciones locales del lenguaje. Por ejemplo, la propiedad Swift `userID` se guarda actualmente como `userId`.

Los campos, tipos, consultas y diferencias entre clientes se describen en el [contrato de datos de Firebase](../architecture/firebase-data-contract.md). Consúltalo cuando una tarea afecte al formato compartido de datos.

## 5. Interfaz y experiencia de usuario

Este apartado resume los acuerdos visuales compartidos. Las particularidades actuales de cada plataforma están en sus guías y en los documentos de [caprichos y feeds](../architecture/modules/caprices.md), [usuarios y perfil](../architecture/modules/users-and-profile.md), [votaciones](../architecture/modules/voting.md) y [notificaciones](../architecture/modules/notifications.md).

- Mantén una interfaz sencilla, con fondos oscuros y el verde lima como acento, respetando los controles nativos de cada plataforma.
- La navegación principal contiene Inicio, Crear y Perfil; consulta las guías Android/iOS antes de cambiar su comportamiento.
- El nombre social se muestra como `@username`; la normalización y los campos persistidos se rigen por el contrato de Firebase.
- Un capricho ofrece dos opciones, una audiencia y una votación de cinco minutos. No dupliques aquí los detalles de pantallas ni la implementación de cada cliente.
- Distingue la experiencia compartida de lo que está realmente implementado. Comprueba el código y la documentación de plataforma antes de describir una función como disponible.

## 6. Validación, pruebas y ejecución

- Las validaciones trabajadas son el formato y disponibilidad del username, el formato del correo y la longitud mínima de la contraseña de registro. Los detalles de la implementación iOS están en su guía.
- Mantén la normalización del username al registrar y buscar y la reserva del nombre único ya implementada.
- En los caprichos se han trabajado una pregunta de al menos seis caracteres tras recortar espacios exteriores y dos respuestas no vacías y diferentes, ignorando mayúsculas y espacios exteriores al compararlas.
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
- Las cinco ramas funcionales, la integración de cambios, los nombres de commit y la actualización del submódulo se describen en el [flujo de trabajo con Git](../development/git-workflow.md).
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
