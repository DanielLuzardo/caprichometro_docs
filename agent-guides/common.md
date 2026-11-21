# common.md — Caprichómetro

Guía compartida para trabajar en las aplicaciones Android e iOS de Caprichómetro. Léela junto con la guía de la plataforma correspondiente. Las instrucciones concretas del usuario determinan el alcance de cada tarea.

## 1. Descripción y objetivo del proyecto

Caprichómetro es una aplicación social en la que una persona publica una pregunta sobre un capricho, una compra o un plan, ofrece dos respuestas y deja que sus amigos voten. El objetivo del producto es que cada votación permanezca abierta durante **cinco minutos**.

El proyecto incluye registro e inicio de sesión, perfiles identificados por un nombre de usuario único, búsqueda de usuarios, solicitudes de amistad, lista de amigos, pantalla de perfil con recuerdos/ajustes y creación de caprichos. Las interfaces son nativas: Kotlin y Jetpack Compose en Android; Swift y SwiftUI en iOS. Firebase Authentication gestiona las cuentas y Cloud Firestore almacena los datos de la aplicación.

La duración de cinco minutos es un requisito del producto. Las fotos reales desde cámara/galería, la cuenta atrás y la votación completa no deben darse por implementadas en ambas plataformas: comprueba el estado del código y diferencia las funciones disponibles de las acordadas para después.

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

El repositorio de documentación tiene esta estructura base:

```text
caprichometro_docs/
├── AGENTS.md
├── README.md
├── agent-guides/
│   ├── common.md
│   ├── android.md
│   └── ios.md
├── product/
├── architecture/
│   ├── firebase-data-contract.md
│   └── decisions/
└── development/
    └── git-workflow.md
```

`agent-guides/` contiene instrucciones de trabajo. Los flujos del producto pertenecen a `product/`; la arquitectura, el contrato de datos y las decisiones técnicas, a `architecture/`; las convenciones de Git y de pruebas, a `development/`. Los documentos detallados de producto y arquitectura se añadirán cuando se preparen: no los cites como archivos existentes antes de comprobarlo.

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

Este apartado conserva el **diseño compartido para Android e iOS**, aunque su implementación esté en fases distintas. Los nombres de componentes Android sirven como referencia del diseño; en iOS se usan los equivalentes de SwiftUI. El diseño final descrito no acredita que todas sus funciones o métricas ya estén conectadas a datos reales; el estado actual se distingue al final del apartado.

- Mantén las pantallas claras y ajusta los cambios visuales al alcance solicitado. Se ha priorizado una interfaz sencilla antes de añadir efectos o elementos decorativos.
- Usa el nombre de usuario como identidad social. Muestra `@usuario` en la interfaz; guarda y busca el nombre normalizado sin `@`.
- **Barra de navegación inferior (Bottom Bar)**: Tras iniciar sesión, la navegación principal cuenta con tres pestañas inferiores sobre fondo oscuro:
  1. **Inicio / Feed** (icono de casa).
  2. **Crear Capricho** (icono de cámara central).
  3. **Perfil** (icono de persona, resaltado en verde lima cuando está activo).
- **Pantalla de Perfil (`Perfil · Recuerdos`) y vinculación de datos**:
  - Conecta directamente con Firestore: resuelve el perfil del usuario (`UserProfile`), sus caprichos publicados (`Caprice`) y sus amigos aceptados (`Friendship`).
  - Cabecera: icono de ajustes (`⚙`) en la esquina superior derecha (oculto al ver el perfil de un amigo, donde se muestra un botón `<` de regreso), avatar circular con iniciales/color pastel y botón `+` para editar, nombre de usuario y bio.
  - Fila de métricas reales: **dudas** (total de caprichos del usuario), **resueltas** (caprichos finalizados) y **hice caso** (% de veces que siguió la decisión de sus amigos).
  - Pestañas con selector e indicador verde lima:
    - **Cuadrícula de recuerdos (`Perfil · Recuerdos`)**: Muestra tarjetas en cuadrícula de 3 columnas de los caprichos reales, su título, opciones, emoji y estado (distintivo verde con tick o rojo con aspa), badge de fotos múltiples (`+2`) y el pie *"Ver mis recuerdos"*. En caso de no tener caprichos, muestra el estado vacío guiando al usuario a publicar desde el icono de cámara.
    - **Pestaña de estadísticas (`Perfil · Estadísticas`)**:
      - Tarjeta con gráfico de dona (`DecisionDonutChart`) con el porcentaje central y el texto *"Hice caso de mis amigos en X de Y dudas"*.
      - Tarjeta *"Mis categorías"* con desglose circular en 4 categorías temáticas basadas en los caprichos del usuario: *Compras* (bolsa rosa `#381A26`), *Planes* (fiesta morado `#241B3B`), *Ropa* (percha mostaza `#302B1B`) y *Otros* (puntos gris `#242426`), junto al enlace *"Ver todas"*.
  - **Navegación bidireccional y cabecera dinámica**: Desde la lista de "Mis amigos", al pulsar sobre un amigo o seleccionar "Ver perfil" en su menú, la app abre la pantalla de perfil (`ProfileScreen`) mostrando los datos, amigos y caprichos de dicho usuario, permitiendo regresar a la lista de amigos con el botón superior izquierdo `<`. En el perfil propio, la pestaña de recuerdos muestra el icono de ajustes (`⚙`), mientras que la pestaña de estadísticas ofrece un botón `<` para regresar a recuerdos y un botón de opciones (`⋮`).
- **Hoja inferior de Ajustes (`Perfil · Ajustes`)**:
  - Al pulsar el icono de engranaje (`⚙`) en el perfil propio, se despliega un `ModalBottomSheet` oscuro con tirador superior y las opciones: **Editar perfil**, **Amigos** (navega a la pantalla "Tu gente"), **Notificaciones**, **Privacidad** (gestión de usuarios bloqueados y eliminación de cuenta), **Idioma** y **Cerrar sesión** (en rojo).
- En la pantalla de amigos ("Tu gente"), respeta el orden acordado: buscador integrado, solicitudes pendientes con contador y lista completa de amigos aceptados. La búsqueda debe seguir siendo accesible al incorporar nuevas secciones.
- Conserva los estados de carga, contenido, lista vacía y error existentes en cada flujo.
- Una pregunta de capricho tiene dos opciones de respuesta. En el formulario, Compra usa «Sí, cómpratelo» / «No, no te lo compres» y Plan usa «Sí, hazlo.» / «No, no lo hagas» como respuestas iniciales. Al cambiar de categoría, solo se sustituyen si ambas respuestas siguen siendo las predeterminadas de la categoría anterior; si se ha personalizado alguna, se conservan las dos. El ejemplo de pregunta para Plan es «Ej. ¿Voy a correr?». Las fotos y el contador se incorporan sin sustituir ese flujo.
- Las solicitudes rechazadas pueden volver a enviarse. Eliminar una amistad aceptada borra su documento y permite solicitarla de nuevo. El formato de estados y la compatibilidad entre plataformas se mantienen en el contrato de Firebase.
- **Bloqueo y desbloqueo de usuarios**: Bloquear elimina la amistad e impide solicitudes en ambos sentidos mientras exista un bloqueo (`userBlocks/{blockerId}/blockedUsers/{blockedUserId}`). El bloqueo se ofrece desde la lista de amigos; el **desbloqueo** se gestiona desde **Perfil > Ajustes (`⚙`) > Privacidad**, donde se listan los perfiles bloqueados por el usuario actual y se permite desbloquearlos eliminando el documento `userBlocks/{blockerId}/blockedUsers/{blockedUserId}` (sin recrear automáticamente la amistad en `friendships`).
- El criterio compartido para solicitudes y amigos es omitir solo la relación con datos mal formados o cuyo perfil asociado falte o esté mal formado, y seguir mostrando las válidas. No inventes perfiles de reemplazo ni borres documentos al cargar listas. Los errores de consulta, red, permisos y cancelación se propagan. Comprueba por separado qué casos están implementados en cada plataforma.
- La pantalla de amigos incluye la acción **Invitar a un amigo**, que abre la hoja nativa para compartir del sistema con un texto de invitación personalizado que contiene el nombre de usuario de la sesión (`@username`) para que la persona invitada pueda buscarla directamente al unirse a la app.

### Estado de implementación comprobado el 3 de noviembre de 2026

- **Android:** ya tiene barra inferior, perfiles propios y de amigos, recuerdos con caprichos consultados en Firestore, estadísticas y categorías, ajustes con desbloqueo e invitaciones para compartir el @username, ciclo completo de notificaciones locales (inicio al publicar y cierre a los 5 minutos con AlarmManager), y selección de fotos desde la galería con Photo Picker, compresión local en memoria a WebP (~40-60 KB), almacenamiento Base64 / Storage (data:image/webp;base64,...), guardado del campo imageUrl en Firestore y renderizado con Coil en ActivePollScreen, ResultScreen y ProfileScreen (sin parpadeos mediante caché y emember).
- **iOS:** ya cuenta con Inicio y Crear, feed de amigos, temporizador activo y ciclo de notificaciones locales (detallado en la actualización inferior). La barra inferior completa de tres pestañas, los perfiles, recuerdos, estadísticas, invitaciones, desbloqueo y la subida de imágenes con PhotosPicker siguen pendientes.
- **Datos reales y elementos de demostración:** Android carga hasta 50 caprichos para el perfil; «dudas» y las categorías cuentan esa lista. «Resueltas» incluye un valor alternativo de demostración y «hice caso» no registra una decisión real del usuario. Los distintivos verde/rojo de los recuerdos se generan a partir de un hash; los porcentajes de resultados siguen siendo 73/27. La bio se edita solo en memoria y el distintivo de fotos múltiples del diseño no acredita una subida de imágenes implementada.
- Los votos persistidos por usuario todavía no están implementados. Conserva el diseño descrito y distingue estos pendientes de lo que ya funciona.

### Actualización iOS: feed, temporizador y notificaciones — 2 de noviembre de 2026

- iOS ya tiene dos pestañas inferiores, **Inicio** y **Crear**, conservando el acceso a amigos y su contador. La pestaña de perfil del diseño compartido sigue pendiente.
- Inicio muestra hasta 20 caprichos recientes de amigos aceptados y no bloqueados, con su `@username`, pregunta y dos opciones. Se consultan al cargar o actualizar la pantalla, con reintento y actualización manual; este feed todavía no tiene escucha en tiempo real.
- La antigüedad se muestra como «Ahora», minutos, horas o días y se recalcula cada minuto sin volver a consultar Firestore.
- Al guardar correctamente se abre `ActivePollView`. Su cuenta atrás usa la fecha de publicación más cinco minutos y muestra «Votación cerrada» con `00:00` al terminar. Es estado calculado de interfaz; todavía no se registran votos ni resultados.
- Las notificaciones locales avisan de la publicación y del cierre en el iPhone del autor. Piden permiso, contemplan la app abierta y quedan a cargo de iOS una vez programadas. Un fallo del aviso no convierte un capricho guardado en un fallo de publicación.
- `SaveCapriceUseCase` devuelve el capricho completo con su ID de Firestore y su `timestamp`. El esquema persistido conserva los seis campos del contrato; la fecha de cierre es calculada.
- Siguen pendientes perfiles, recuerdos, estadísticas, invitaciones para compartir, desbloqueo, fotos reales, votos y resultados, notificaciones remotas a amigos y recuperación automática del capricho activo al reiniciar la app. Los avisos locales de cierre tampoco abren todavía un resultado concreto.

### Actualización iOS: detalle desde el feed — 3 de noviembre de 2026

- Las tarjetas del feed ya se pueden abrir y muestran «Activa» o «Cerrada». El detalle identifica al autor y reutiliza la pregunta, las opciones y la fecha original para mostrar el tiempo restante o «Votación cerrada» con `00:00`. Las opciones siguen siendo informativas; los votos continúan pendientes.

### Actualización iOS: fotos, cámara y feed — 3 de noviembre de 2026

> Estado posterior de fotos: esta nota actualiza las menciones anteriores que las marcaban como pendientes. Los registros anteriores se conservan como historial.

- iOS admite una foto opcional desde cámara o galería, permite cambiarla o quitarla y la muestra en el feed y el poll. La cámara solicita permiso y, si está denegado, ofrece abrir los ajustes del sistema.
- La foto usa el campo opcional `imageUrl` del [contrato compartido](../architecture/firebase-data-contract.md). iOS ya lo guarda y lee; los caprichos sin imagen siguen siendo válidos.
- Las compilaciones y comprobaciones locales están descritas en la [guía iOS](ios.md). La captura física y los recorridos con fotos reales siguen pendientes de comprobación; votos y resultados continúan pendientes de implementación.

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
