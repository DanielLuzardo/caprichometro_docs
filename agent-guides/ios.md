# ios.md — Caprichómetro para iOS

Instrucciones específicas de Swift, SwiftUI y Xcode. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos.

## 1. Descripción y objetivo del proyecto

La aplicación iOS utiliza Swift, SwiftUI, el SDK Firebase para Apple y Google Sign-In. Su entrada es `CaprichometroApp`, con `AppDelegate` adaptado al ciclo de vida SwiftUI.

La base revisada incluye autenticación, usuarios y amistades, creación de caprichos, feed de amigos y cuenta atrás de cinco minutos. `LoggedInView` ofrece las pestañas Inicio, Crear y Perfil. El perfil propio carga el `@username` real, muestra los últimos 50 caprichos en una cuadrícula de recuerdos y abre una hoja de ajustes con Amigos, Notificaciones, Privacidad y Cerrar sesión. Privacidad permite listar y desbloquear usuarios y eliminar la cuenta con confirmación y reautenticación. La lista de amigos y el `@nickname` del feed o del detalle del capricho permiten abrir perfiles en modo visitante, con sus recuerdos y ajustes privados ocultos. `CapriceFeedViewModel` carga el feed y `CreateCapriceViewModel` abre `ActivePollView` tras el guardado y coordina las notificaciones locales. Las solicitudes y los amigos mantienen su escucha durante la sesión y el contador de solicitudes. Ya permite fotos desde cámara o galería y las muestra en el feed y el poll. Avisa de caprichos nuevos de amigos con la app abierta, recupera solo el último no notificado de cada amigo al volver y abre el capricho al pulsar un aviso propio o de un amigo. ActivePollView ya guarda el voto propio y lo recupera al abrir; el detalle muestra recuentos/porcentajes en tiempo real; la pantalla de resultados sigue pendiente. Estadísticas lee votos existentes de dudas cerradas.

## 2. Reglas generales para modificar el código

- Conserva el ciclo de vida SwiftUI y la conexión existente entre `CaprichometroApp` y `AppDelegate`.
- Cuando se implemente una pantalla iOS, utiliza la interfaz Android actual como referencia visual: composición, colores, medidas, tipografía y estados. Limita los cambios a la pantalla solicitada. El parecido visual no autoriza añadir funciones pendientes ni cifras ficticias.
- En tareas de iOS, `android.md` se consulta como referencia y no se modifica. Las actualizaciones propias van en esta guía; los acuerdos compartidos, en `common.md` o en el contrato de Firebase según corresponda.
- Mantén las versiones del proyecto Xcode y `Package.resolved`. Al añadir un producto de un paquete, comprueba que está enlazado al target que lo utiliza; descargar el paquete no añade por sí solo todos sus productos.
- Respeta la firma, el equipo de desarrollo, el deployment target y los ajustes personales de Xcode existentes.
- Al crear archivos Swift, verifica que pertenecen al target de aplicación o de pruebas correspondiente.

## 3. Estructura del proyecto

En el repositorio iOS separado, `Caprichometro.xcodeproj` está en la raíz. La organización actual es:

```text
Caprichometro.xcodeproj
Caprichometro/
├── Domain/
│   ├── Authentication/
│   ├── UserProfile/
│   ├── Friendship/
│   ├── Caprice/
│   └── Notification/
├── Application/
│   ├── Authentication/
│   ├── UserProfile/
│   ├── Friendship/
│   ├── Caprice/
│   └── Notification/
└── Infrastructure/
    ├── App/
    │   ├── Bootstrap/
    │   └── Composition/
    ├── Authentication/
    ├── UserProfile/
    ├── Caprice/
    ├── Notification/
    └── Presentation/
        ├── Authentication/
        ├── Session/
        ├── Friendship/
        ├── Caprice/
        ├── Profile/
        └── Notification/
CaprichometroTests/
```

- `Infrastructure/App/Composition` contiene `AuthComposition`, `UserProfileComposition` y `CapriceComposition`.
- `Application/UserProfile/GetUserProfileUseCase.swift` obtiene el perfil por UID usando el puerto existente. `Infrastructure/Presentation/Profile` contiene `ProfileViewModel`, `ProfileView`, `ProfileMemoryCard`, `ProfileStyle`, `FriendProfileView`, `ProfileSettingsView` y `ProfileSettingsViewModel`; `UserProfileComposition.makeProfileViewModel()` conecta sus dependencias.
- `Application/Friendship/ObserveFriendshipsUseCase.swift` expone la observación de relaciones mediante el puerto `FriendshipRepository`.
- `Infrastructure/App/Bootstrap` contiene `CaprichometroApp` y `AppDelegate`.
- `SearchUserView` y `SearchUserViewModel` están en `Infrastructure/UserProfile`.
- `FirestoreFriendshipRepository` está en `Infrastructure/Presentation/Friendship`.
- `LoadIncomingFriendRequestsUseCase` está en `Domain/Friendship`, aunque corresponde por responsabilidad a `Application`.
- `CaprichometroTests/TestDoubles.swift` contiene los dobles usados por las pruebas.
- `Domain/Caprice` incluye `Caprice`, `CapriceRepository` y `CapriceFeedItem`; `Application/Caprice` contiene los casos de guardado y lectura.
- Las notificaciones propias usan `CapriceNotificationRepository` y `ScheduleCapriceNotificationsUseCase`. Las de amigos añaden los puertos `FriendCapriceNotificationRepository` y `CapriceNotificationHistoryRepository`, y el caso `NotifyFriendCapriceUseCase`. El adaptador nativo es `Infrastructure/Notification/UserNotificationsCapriceRepository.swift`; el historial local usa `UserDefaultsCapriceNotificationHistoryRepository`.
- La detección de publicaciones usa `CapriceObservationRepository`, `ObserveFriendCapricesUseCase` y `FirestoreCapriceObservationRepository`. La lectura por ID usa `CapriceDetailsRepository`, `GetNotificationCapriceUseCase` y `FirestoreCapriceDetailsRepository`.
- `Infrastructure/Presentation/Notification` contiene `FriendCapriceNotificationsViewModel`, `NotificationCapriceViewModel` y `NotificationCapriceView`. `Infrastructure/Notification/CapriceNotificationRouter.swift` conserva la petición de apertura hasta que la sesión esté preparada.
- Las fotos usan `Domain/Caprice/ImageStorageRepository.swift`, `Application/Caprice/UploadCapriceImageUseCase.swift` y el adaptador `Infrastructure/Caprice/Base64ImageStorageRepository.swift`.
- `CapriceImageProcessor` está en `Infrastructure/Caprice`; `CapriceCameraPicker` y `CapriceImageView`, en `Infrastructure/Presentation/Caprice`. El producto SPM `SDWebImageWebPCoder` está enlazado al target de app.

## 4. Convenciones de código

- Usa `UpperCamelCase` para tipos y archivos Swift, y `lowerCamelCase` para propiedades y métodos.
- Prefiere `struct` para modelos de valor, `enum` para estados y errores, y `protocol` para los puertos del dominio. Las declaraciones de requisitos de protocolo no llevan un cuerpo de implementación.
- Actualiza el estado observable de interfaz en `@MainActor` y usa `async/await` para las operaciones asíncronas.
- La base utiliza `@Observable` y estado SwiftUI. Mantén ese patrón en los flujos existentes, sin mezclarlo innecesariamente con `ObservableObject` o Combine.
- Usa `defer` para restablecer propiedades como `isSubmitting` al terminar una operación.
- Respeta las etiquetas Swift actuales, especialmente `username:` y `createdAt:`; corrige el uso de `cretedAt` si aparece en una llamada o declaración.
- Los `switch` sobre enums propios deben ser exhaustivos. Al ampliar un enum de error, revisa su conversión a mensajes.
- Evita `as!` y desempaquetados con `!` en la lectura de datos y la composición de dependencias.

## 5. Interfaz y experiencia de usuario

- En `AuthView`, representa las propiedades actuales de `AuthViewModel`: `isCheckingSession`, `isSubmitting`, `invalidField`, `errorMessage` y `signOutError`.
- Conserva la relación entre `invalidField` y el foco del formulario SwiftUI para señalar el campo que necesita corrección.
- `ContentView` mantiene una instancia de `FriendRequestsViewModel` durante la sesión y la comparte mediante `.environment`. `SearchUserView` y el botón `FriendsToolbarButton` la obtienen con `@Environment`; la pantalla de solicitudes recibe esa misma instancia como parámetro.
- `FriendsToolbarButton`, definido en `LoggedInView.swift`, observa `requests.count` y dibuja el contador rojo sobre el icono. Con cero solicitudes se oculta; el texto de accesibilidad comunica la cantidad. El indicador no abre otra escucha.
- El bloque actual de amistades incluye búsqueda, envío, aceptación/rechazo, reenvío, eliminación, bloqueo, escucha durante la sesión y contador. El usuario lo da por cerrado por ahora; no añadas las mejoras propuestas en el chat sin una nueva petición.
- `LoggedInView` contiene tres pestañas, Inicio, Crear y Perfil, cada una con su `NavigationStack`. Conserva `FriendsToolbarButton` y la instancia compartida del ViewModel de amistades. Mantiene el `ProfileViewModel` de la sesión en `@State`.
- `ProfileView` carga perfil y recuerdos al entrar y permite actualización manual y reintento. Muestra inicial pastel y `@username`; el engranaje abre `ProfileSettingsView`, una hoja oscura con el diseño Android y acceso a Editar perfil, Amigos, Notificaciones, Privacidad y Cerrar sesión. La edición de bio guarda el campo opcional `users/{uid}.bio`; el borrado se ofrece en Privacidad con contraseña o Google. La preview usa repositorios ficticios de usuarios y caprichos.
- `ProfileViewModel` admite `targetUserID` opcional: sin él usa el UID de sesión; con él carga el perfil visitado. `isOwnProfile` controla la presentación. Distingue el UID visitado de la sesión que inició la petición para descartar respuestas después de cambiar de cuenta. Carga el usuario y sus últimos 50 caprichos de forma concurrente mediante `GetUserProfileUseCase` y `GetCapricesUseCase`. Mantiene cargas y errores independientes; comprueba cancelación, versión y UID antes de aceptar respuestas. Un error de recuerdos no oculta el perfil ni borra los recuerdos anteriores; sin sesión limpia ambos.
- `SearchUserView` navega al pulsar la fila del amigo o «Ver perfil» en su menú, con `selectedFriendID` y `navigationDestination(item:)`. El resto de acciones, buscador y solicitudes se conservan.
- `FriendProfileView` posee un ViewModel independiente creado por `UserProfileComposition.makeProfileViewModel(targetUserID:)` y reutiliza la lista de amigos compartida por entorno. Si deja de contener el UID, se retira la ruta; no abre otra escucha. Esta comprobación es del cliente, sin nuevas reglas.
- `FriendProfileView` coordina los tres puntos del visitante y `FriendProfileOptionsView`, una hoja oscura de opciones siguiendo Android `057fad1`. Cierra la hoja antes de presentar la confirmación de eliminar o bloquear. La tarea SwiftUI llama a `removeFriend`/`blockUser` en la instancia compartida de `FriendRequestsViewModel`, con progreso, exclusión de duplicados, error y vuelta atrás solo tras éxito. Esos métodos descartan respuestas canceladas o de otra sesión. El buscador recibe callbacks para limpiar el estado de solicitud o marcar el bloqueo. No crea otras escuchas ni cambios de contrato/reglas.
- En modo visitante `ProfileView` muestra flecha y `@username` superior, oculta engranaje, `+` y hoja de cuenta, y adapta el estado vacío. Sus recuerdos pasan `authorUsername` a `ActivePollView` para mostrar el autor; la navegación conserva la lista de amigos y el perfil propio.
- El perfil sigue la maqueta Android: `ProfileStyle` concentra fondo `#0D0D0D`, lima `#B8E636`, avatar de 104 puntos, márgenes de 18 puntos y paletas. Reproduce el hash UTF-16 de Android para elegir colores estables. La cabecera muestra el username con inicial mayúscula y el `@username` debajo; la bio procede de `UserProfile.bio` y se muestra también al visitar amigos si no está vacía. El engranaje abre ajustes y el `+` abre directamente el editor local de biografía, solo en el perfil propio. La fila de resumen cuenta los últimos 50 caprichos cargados y sus cerrados; «hice caso» se calcula al cargar el perfil y sus recuerdos, sin abrir Estadísticas, y ambos iconos permiten alternar Recuerdos/Estadísticas.
- Recuerdos usa `LazyVGrid` de tres columnas y `ProfileMemoryCard`, con foto opcional o los degradados y emojis de Android, pregunta y opciones sin foto. Los distintivos circulares se sitúan abajo a la izquierda. `CapriceImageView` admite `contentMode: .fill` para recortar miniaturas; el valor predeterminado `.fit` conserva las imágenes de creación, feed y detalle. Se mantiene el contenedor estable y la tarea por fuente.
- `TimelineView` recalcula el estado Activa/Cerrada de las tarjetas cada 60 segundos sin consultar Firestore. Las tarjetas usan `NavigationLink(value:)` y `navigationDestination(for: Caprice.self)` para abrir `ActivePollView` con el capricho exacto y su fecha original. Los distintivos de ganador y la pantalla final siguen pendientes; el detalle ya muestra el recuento en vivo.
- `CapriceFeedView` muestra hasta 20 caprichos de amigos aceptados y no bloqueados, con su autor. Carga con `.task`, ofrece reintento y actualización manual. Las consultas son puntuales; la escucha de amistades no convierte este feed en una escucha de caprichos.
- `CapriceFeedView` separa dos destinos: el botón del `@nickname` abre `FriendProfileView` mediante el UID del autor; el tipo y contenido abren `ActivePollView`. Los botones son hermanos con `.buttonStyle(.plain)`, sin enlaces anidados. `PollRoute` conserva el capricho y `authorUsername`, de modo que un refresco no sustituye el detalle ya abierto.
- El acceso al perfil desde el feed reutiliza los amigos del entorno y retira su ruta si el UID deja de aparecer. El botón de regreso del perfil usa un texto de accesibilidad genérico para volver tanto al feed como a la lista de amigos.
- Dentro de `ActivePollView`, el `@username` del autor es un botón que abre `FriendProfileView` por `caprice.userID`, conservando el detalle y el temporizador al volver. Requiere que el autor siga en los amigos del entorno; retira la ruta si desaparece. El entorno es opcional para que las previews sin sesión no intenten navegar.
- `ContentView` inyecta el `FriendRequestsViewModel` de la sesión también en `NotificationCapriceView`. Así el nickname del capricho abierto desde un aviso utiliza la misma lista y no crea otra escucha.
- El tiempo publicado y el estado de cada tarjeta usan `TimelineView` cada 60 segundos. La antigüedad se expresa como «Ahora», minutos, horas y días; la votación, como «Quedan 3 min», «Queda 1 min», «Cerró ahora» o «Cerró hace 2 min». El estado usa `expirationTimestamp` y la antigüedad, `timestamp`, sin consultar otra vez Firestore.
- `CreateCapriceView` navega con `navigationDestination(item:)` cuando `createdCaprice` recibe el capricho guardado. `ActivePollView` muestra pregunta, opciones y cuenta atrás actualizada cada segundo desde `timestamp + 300_000`. Al llegar a cero muestra «Votación cerrada», `00:00` y la fecha/hora de cierre; las opciones guardan votos y muestran sus porcentajes en vivo según rol/voto/cierre; la pantalla de resultados sigue pendiente.
- En «Foto opcional», `CreateCapriceView` ofrece «Hacer foto» y «Elegir de la galería». `PhotosPicker` carga una sola imagen; `CapriceCameraPicker` adapta `UIImagePickerController` a pantalla completa y consulta el permiso mediante `AVCaptureDevice`. `Info.plist` contiene `NSCameraUsageDescription`; un permiso denegado ofrece abrir Ajustes. Cancelar la cámara conserva la foto anterior.
- Ambas fuentes llaman a `prepareImage(using:)`. El ViewModel mantiene datos preparados, progreso y error, y bloquea guardar mientras prepara. Sus versiones y cancelaciones impiden restaurar una foto quitada; una captura tiene un UUID de tarea y se libera al terminar la preparación.
- `CapriceImageView` muestra la foto en la miniatura, el poll y las tarjetas del feed. En el feed va bajo la pregunta, antes de las opciones, dentro del `NavigationLink`. Si `imageURL` está vacío no se añade una sección o vista de foto.
- Conserva el `ZStack` estable de `CapriceImageView` y su `.task(id: source)` con `loadedSource` e imagen en `@State`. Se corrigió un bucle al alternar indicador/foto con `Group`; no vuelvas a asociar la tarea a las ramas cambiantes. Una imagen ilegible muestra un error local sin impedir ver el resto del capricho.
- Los avisos de amigos reutilizan la lista compartida de amigos aceptados y no bloqueados. `LoggedInView` coordina la escucha mediante `.task(id:)`, la cancela en segundo plano o al salir de la sesión y no convierte el feed en una escucha en tiempo real. Los errores ofrecen reintento sin detener las escuchas de los demás amigos.
- Al entrar se consulta en el servidor solo el último capricho de cada amigo (`limit: 1`), aunque ya esté cerrado. El ID y la fecha del último aviso aceptado por iOS se guardan por cuenta/amigo en `UserDefaults`; así no se repiten al reiniciar. Sin historial, avisa una vez por el último de cada amigo. Un permiso denegado o un fallo de entrega no se marca como notificado.
- `AppDelegate.didReceive` recoge la pulsación normal y la pasa a `CapriceNotificationRouter`, compartido desde `CaprichometroApp`. `ContentView` abre `NotificationCapriceView` como hoja cuando la sesión está preparada. Consulta el documento por ID y muestra `ActivePollView`, con carga, error, reintento y cierre para volver a la pantalla anterior.
- Los caprichos propios se muestran como «Tu capricho»; los de amigos resuelven su `@username` y conservan la foto y el plazo original. Un documento borrado, mal formado o que ya no sea accesible tiene un mensaje. Una carga antigua o cancelada no sustituye la de otro aviso ni publica resultados después de cerrar sesión.
- Siguen pendientes distintivos de veredicto en recuerdos, invitaciones para compartir y pantalla de resultados. El flujo de fotos está en [caprichos](../architecture/modules/caprices.md); los avisos y su apertura, en [notificaciones](../architecture/modules/notifications.md). No hay push remotas de amigos con la app cerrada ni restauración automática del capricho activo si se abre la app sin pulsar un aviso.
- Las previews deben recibir ViewModels y repositorios ficticios. Abrir una preview no debe iniciar autenticación ni operaciones contra Firebase real.

- `ProfileSettingsViewModel` mantiene bloqueados, progreso, error y el UID en desbloqueo. Descarta resultados cancelados, de una carga antigua o de otra sesión; solo retira la fila tras confirmar el borrado. Cerrar la hoja cancela sus tareas y limpia su estado. Un desbloqueo confirmado limpia también el estado de bloqueo del resultado de búsqueda correspondiente.
- Amigos reutiliza `SearchUserView` y la instancia compartida de amistades. Cerrar sesión espera a cerrar la hoja y llama al flujo existente de `ContentView`; si falla, conserva su alerta y reinicia la observación. El botón global inferior se ha trasladado a Ajustes. Notificaciones abre `UIApplication.openNotificationSettingsURLString`, sin cambiar la programación de avisos.

- `DeleteAccountUseCase` reautentica por contraseña o Google antes de borrar nada; comprueba que el UID siga siendo el de la sesión entre etapas. Borra caprichos propios con sus votos, bloqueos salientes, amistades, perfil/reservas del username y finalmente Auth. Los puertos `CapriceRepository.deleteCaprices(for:)` y `FriendshipRepository.deleteBlocks(for:)` son dependencias obligatorias; no omitir estas etapas ni ignorar sus errores. `FirebaseAuthRepository.deleteAccount` utiliza `User.delete()`; el observador de sesión existente vuelve al acceso. `requiresRecentLogin` tiene traducción explícita.
- `ProfileSettingsView` añade en Privacidad el botón rojo y la confirmación. Mientras se borra, muestra progreso, bloquea acciones y evita cerrar la hoja por deslizamiento. La contraseña no se persiste ni se registra. El engranaje propio también está disponible si falta el perfil, para poder reintentar una eliminación parcial o borrar una cuenta social sin perfil.
- La limpieza consulta el servidor: caprichos por `userId` en páginas de hasta 450, y votos, bloqueos salientes y amistades en lotes repetidos de hasta 450. No reutiliza la consulta de los 50 recuerdos. Conserva cada capricho hasta confirmar el borrado de sus votos y después elimina ese padre individualmente, sin agrupar documentos con fotos Base64 grandes en un lote. Las reservas se buscan por `uid` y se comprueba su propietario dentro de la transacción que borra el perfil. Auth y Firestore no son atómicos; los errores indican limpieza incompleta o cuenta de Auth todavía activa y permiten reintentar. No borra votos propios en caprichos ajenos ni bloqueos creados por otras cuentas. Consulta el contrato y el roadmap para el alcance y sus limitaciones; no afirmes que elimina todos los datos del usuario. La ampliación compila con SDK 27.2 y supera 76 comprobaciones temporales de lógica con repositorios ficticios; el borrado real y los permisos de Firebase quedan pendientes de prueba con una cuenta de prueba.

- `ProfileBiographyEditor` conserva un `draft` separado y espera un guardado asíncrono. `ProfileViewModel.saveBiography` solo permite el UID del perfil propio, evita duplicados, publica tras el éxito y mantiene error/reintento en el editor. Una versión de biografía impide que una lectura anterior sobrescriba el guardado; se descartan cancelación y cambio de cuenta. El modelo visible es la fuente del texto, sin copia local independiente de la bio.
- `UpdateUserBiographyUseCase` utiliza `UserProfileRepository.updateBiography`; el adaptador verifica el UID de Auth y ejecuta `updateData(["bio": biography])`. `UserProfile` mantiene el inicializador anterior con `bio: ""` por defecto. Lecturas por UID y username admiten `bio` ausente o no cadena como vacío; un campo opcional roto no invalida el perfil. No se migra ni rellena texto de ejemplo. Android ya persiste `bio`; consulta el contrato para las diferencias del editor y las comprobaciones pendientes.

- `ProfileStatisticsView` reproduce las tarjetas Android: dona de 92 puntos con trazo de 11 y cuatro categorías en círculos de 54, con colores compartidos. `ProfileView` mantiene el selector en `@State`; la flecha propia vuelve a recuerdos y el menú de estadísticas abre ajustes. El visitante conserva la vuelta a su origen.
- `Domain/UserProfile/ProfileStatistics.swift` define categorías y resumen de decisiones; `Domain/Voting` incorpora `Vote` y un `VoteRepository` con lectura puntual, voto propio, guardado y observación. `GetProfileStatisticsUseCase` consulta concurrentemente votos de dudas cerradas; `Infrastructure/Voting/FirestoreVoteRepository` usa `getDocuments(source: .server)`. La composición se añade a `makeProfileViewModel`; la preview utiliza un repositorio ficticio de votos, sin ejecutarla.
- «Hice caso» conserva el nombre Android pero mide victorias de `answer1` entre dudas cerradas, no acciones del usuario. La tarjeta explica la definición; X de Y y porcentaje utilizan el mismo numerador/denominador. Empates y dudas sin votos no suman victorias; sin dudas cerradas muestra `—`. Las categorías cuentan la lista ya cargada, hasta 50, una sola categoría por capricho, con prioridad Compra > Plan > Ropa > Otros si un tipo ambiguo coincide con más de una.
- `ProfileViewModel.load()` inicia la lectura de votos al terminar de cargar el perfil y sus recuerdos, comprobando antes la versión de carga, la sesión y el propietario. Así la cabecera muestra «Hice caso» sin abrir Estadísticas. Funciona también en visitantes. El resultado y la consulta en marcha se reutilizan para los mismos ID cerrados; un reloj por minuto en Estadísticas cambia la clave de carga solo al cerrar otra duda. El reintento explícito tiene una tarea separada para no forzar lecturas después por un token de reintento antiguo. Hay progreso, conservación de datos válidos tras un error, reintento y descarte por versión, cancelación, UID y propietario. Estadísticas no añade escrituras ni listeners; `ActivePollView` ya permite guardar el voto mediante el flujo descrito a continuación. «Ver todas» conserva su función de texto visual de Android, sin destino nuevo.

- `ActivePollView` mantiene el formulario actual y cambia las opciones a botones. `ActivePollViewModel` carga el voto propio al entrar, marca la opción confirmada y desactiva ambas tras votar o al cerrar. Progreso, error/reintento, exclusión de duplicados y descarte de respuestas canceladas/de otra cuenta. La amistad compartida desactiva el voto si el autor ya no está en amigos.
- `CapriceComposition.makeActivePollViewModel` conecta `CastVoteUseCase` y el repositorio. Las previews existentes inyectan uno ficticio; no ejecutar autenticación ni escrituras reales en Canvas. Los archivos nuevos entran en el target por las carpetas sincronizadas de Xcode.
- `FirestoreVoteRepository.castVote` devuelve el voto confirmado: una transacción lee el capricho del servidor y el voto previo; si ya existe, conserva y devuelve su opción. Antes de crear uno valida autor, plazo, amistad aceptada y ausencia de bloqueos en ambos sentidos; comprueba sesión y hora antes de escribir. Usa la ruta/campos Android del contrato. Android `057fad1` escribe con `set`; no atribuirle la misma protección transaccional. No se cambian reglas ni se afirma una garantía frente a otros clientes.
- `VoteRepository.observeVotes` y `ObserveVotesUseCase` añaden el flujo de votos del capricho. `FirestoreVoteRepository` utiliza `query.snapshots(includeMetadataChanges: true)` y solo publica snapshots confirmados por servidor, sin escrituras pendientes. Reutiliza el decodificador puntual; una caché vacía no prueba ausencia de votos.
- `ActivePollViewModel.observeVotes` mantiene una tarea cancelable por observación, espera la anterior antes de reemplazarla y descarta eventos de otra versión/sesión. La tarea SwiftUI depende del UID, acceso por amistad/autor, segundo plano y reintento; no se usa `onDisappear`. Salir o pasar a segundo plano cancela el listener; volver inicia uno. Errores conservan los datos previos con reintento. Perder acceso/sesión limpia los recuentos. La escucha puede restaurar el voto propio desde otro dispositivo y no deja que una lectura anterior lo borre.
- `VoteSummary` calcula cantidades por opción, total y porcentajes sin persistir campos nuevos. `PollOptionCard` reproduce barra de fondo, círculo A/B/check y colores Android (#D4FF00, #1A1A1D, #2C2C30). Porcentajes para autor, votantes y caprichos cerrados; ocultos para un amigo sin voto mientras siga abierto. Contador total visible antes de votar como Android. Contorno con `strokeBorder` y 2 puntos laterales en la fila para evitar recortes del `Form`. Etiquetas enteras truncadas; barras con proporción decimal. Inicialmente muestra carga y solo presenta cero tras recibir una lista vacía confirmada.
- La escucha y las barras están implementadas; pantalla de resultados y distintivos de recuerdos siguen pendientes. El ocultamiento previo al voto es de UI, sin nuevas reglas de servidor.

## 6. Validación, pruebas y ejecución

La base iOS revisada contiene estas validaciones:

- `UsernameRules.normalize` elimina espacios exteriores, retira un `@` inicial y convierte a minúsculas.
- `UsernameRules.isValid` admite de 3 a 20 caracteres: letras ASCII minúsculas, números y `_`.
- `AuthViewModel` comprueba el formato del correo y exige al menos seis caracteres de contraseña durante el registro.
- `CreateCapriceViewModel` exige una pregunta de al menos seis caracteres tras recortar espacios exteriores, dos respuestas no vacías y una sesión activa. Impide respuestas iguales ignorando mayúsculas y espacios exteriores; muestra el aviso y desactiva el guardado. También evita guardar mientras hay una operación de guardado en curso.

Las pruebas de comportamiento actuales utilizan principalmente XCTest: `UsernameRulesTests`, `RegisterUserUseCaseTests`, `AuthUseCasesTests`, `AuthViewModelTests`, `SaveCapriceUseCaseTests`, `LoadIncomingFriendRequestsUseCaseTests`, `FirestoreFriendshipDecodingTests`, `FriendshipActionsTests` y `BlockUserTests`. También hay un archivo inicial con Swift Testing. Conserva las suites existentes y evita migrarlas como parte de un cambio no relacionado.

Última ejecución de tests verificada, el 30 de octubre de 2026: **56 pruebas superadas y 0 fallos** en el simulador iPhone 17 con iOS 27.2. Este resultado es anterior a la incorporación de la escucha en tiempo real y del contador. Los tests de estos cambios están pendientes. Los dobles de repositorio y los constructores de ViewModels de las pruebas todavía deben adaptarse a `observeFriendships` y `observeUseCase`.

Comprobación manual del 31 de octubre de 2026: se recompiló y ejecutó la app en un iPhone con iOS 27.2 y se confirmó que el icono mostraba una solicitud pendiente. Esta comprobación no verifica todos los flujos entre Android e iOS.

Comprobaciones del 2 de noviembre de 2026: el usuario confirmó la apertura de la pantalla activa tras publicar y su cuenta atrás. La app compiló con Xcode para iOS Simulator arm64 usando el SDK 27.2, sin firma de código ni arranque de simulador. La recepción de avisos en primer plano, segundo plano y con la app cerrada sigue pendiente de comprobación en dispositivo.

`SaveCapriceUseCaseTests` se adaptó al retorno de un `Caprice`, comparando su `.id`; los repositorios ficticios de caprichos incluyen la lectura `getCaprices`. No se han vuelto a ejecutar las suites ni añadido pruebas del feed, las nuevas validaciones, el temporizador o las notificaciones. El resultado de 56 pruebas citado arriba es histórico.

El 3 de noviembre de 2026 se compiló la navegación desde el feed para iOS Simulator arm64 con el SDK 27.2. Se añadió una preview con datos ficticios de un capricho cerrado de un amigo. La apertura de tarjetas activas y cerradas y el regreso al feed siguen pendientes de comprobación manual; no se han ejecutado pruebas nuevas.

Comprobaciones posteriores del 3 de noviembre: compilaron las fotos, la cámara y las fotos en el feed con el mismo SDK y arquitectura. Fuera del repo se verificaron Base64 con un WebP Android y guardado con/sin imagen mediante un repositorio en memoria. Una reproducción temporal del bucle de carga pasó de cientos de reinicios a dos cargas y dos imágenes mostradas. Otra comprobación con una imagen ficticia validó orientación vertical (533 × 800), callbacks de captura/cancelación y la descripción de permiso en el bundle. Estas comprobaciones no escribieron en Firebase ni añadieron suites al repo.

Siguen pendientes la captura física y los permisos reales en iPhone, la publicación y lectura de fotos reales entre plataformas y la comprobación manual del feed con/sin foto y navegación al poll. Las suites históricas no se han vuelto a ejecutar por estos cambios.

El 4 de noviembre de 2026 compilaron los avisos de amigos, la recuperación del último pendiente y la navegación desde notificaciones para iOS Simulator arm64 con SDK 27.2. Se realizaron comprobaciones temporales por etapas: 13 para recuperación e historial (incluidas 400 publicaciones reducidas a una por amigo y lectura de preferencias desde otro proceso), y 14 para rutas, carga por ID, cuenta, autor, documentos cerrados/borrados, acceso, reintento y cancelación. Usaron repositorios ficticios, sin Firebase real ni nuevas suites en el repo. El README iOS registra también las 10 comprobaciones de la etapa inicial de escucha.

La consulta real entre cuentas, el banner nativo, la pulsación y el arranque desde una notificación con la app cerrada siguen pendientes de comprobación en dispositivo. Conservar una petición antes de preparar la sesión se verificó en lógica; no acredita una pulsación real. No se han vuelto a ejecutar las suites XCTest históricas.

Para compilar y ejecutar pruebas, localiza el proyecto y sus esquemas actuales. En Xcode, usa **Product > Build** (`⌘B`) y **Product > Test** (`⌘U`) con el target y destino adecuados. Si utilizas `xcodebuild`, descubre antes el esquema y un destino disponible; no presupongas un UUID de simulador ni el nombre de un dispositivo concreto.

Un fallo al arrancar el simulador o un problema de codesigning puede impedir la ejecución aunque la lógica compile. Identifica el destino y el error de Xcode antes de modificar el código de la aplicación.

El 7 de noviembre de 2026 compiló el perfil propio básico para iOS Simulator arm64 con SDK 27.2, sin firma ni arranque de simulador. Nueve comprobaciones temporales fuera del repo, con repositorio ficticio, verificaron UID y datos, UID vacío sin consulta, perfil ausente, error de consulta, reintento, ausencia de sesión, cancelación, respuestas fuera de orden y cambio de cuenta. No se accedió a Firebase real ni se añadieron o ejecutaron suites XCTest. La pestaña, la hoja de cuenta y el refresco visual siguen pendientes de comprobación manual.

El 7 de noviembre de 2026 compiló la cuadrícula de recuerdos para iOS Simulator arm64 con SDK 27.2. Diecinueve comprobaciones temporales con repositorios ficticios incluyeron las nueve del perfil inicial y diez sobre recuerdos: UID/límite 50, conservación de datos y foto, lista vacía, errores independientes, reintento, conservación tras un refresco fallido, carga concurrente, cancelación, respuestas antiguas y cambio/cierre de sesión. No se accedió a Firebase real ni se añadieron o ejecutaron suites XCTest. La presentación de la cuadrícula con fotos, la navegación y el refresco visual siguen pendientes de comprobación manual en la app.

El 7 de noviembre de 2026 compiló el ajuste visual del perfil para iOS Simulator arm64 con SDK 27.2. Se contrastaron colores, medidas y composición con ProfileScreen.kt de Android 2cf1948. La revisión visual en dispositivo queda a cargo del usuario; no se completó la preview del Canvas. Este ajuste solo modifica vistas y estilos locales de perfil; conserva la carga y la navegación existentes.

El 7 de noviembre de 2026 compiló el modo visitante para iOS Simulator arm64 con SDK 27.2, sin arrancar simulador ni Canvas. Veintiséis comprobaciones temporales con repositorios ficticios incluyeron las diecinueve del perfil/recuerdos y siete del visitante: UID consultado/límite, modo propio explícito, destino vacío, ausencia de sesión, respuesta de una sesión anterior, cancelación e independencia del perfil propio. No se accedió a Firebase real ni se añadieron o ejecutaron suites XCTest. Siguen pendientes en iPhone la apertura desde fila/menú, la ocultación de ajustes, la ida/vuelta por recuerdos y la retirada del perfil al desaparecer la amistad.

El 7 de noviembre de 2026 compiló el acceso al perfil desde el nickname del feed para iOS Simulator arm64 con SDK 27.2. Nickname y contenido son botones hermanos, con rutas independientes; no hay un botón de perfil dentro de un enlace que abra el capricho. No se abrieron previews ni se accedió a Firebase real; no se añadieron pruebas nuevas. Queda comprobar en iPhone que el nickname abre el perfil, el resto de la publicación abre el capricho y ambos regresan al feed.

El 7 de noviembre de 2026 compiló el acceso al perfil desde el nickname dentro de ActivePollView para iOS Simulator arm64 con SDK 27.2. El botón usa caprice.userID, requiere que el autor siga en la lista compartida de amigos y reutiliza FriendProfileView. ContentView inyecta esa misma instancia de amistades en la hoja de notificaciones; no crea otra escucha. No se abrieron previews, no se accedió a Firebase real ni se añadieron pruebas nuevas. La ida/vuelta capricho–perfil y la apertura desde notificaciones quedan pendientes de comprobación manual en iPhone.

El 7 de noviembre de 2026 compiló la hoja de ajustes y el desbloqueo para iOS Simulator arm64 con SDK 27.2, sin arrancar simulador ni Canvas. Treinta y una comprobaciones temporales con repositorios ficticios verificaron lectura por UID, orden, perfiles ausentes/mal formados, propagación de errores, desbloqueo dirigido, conservación del bloqueo inverso, ausencia de escrituras de amistad, reintento, cancelación, respuestas antiguas y cambio de cuenta. No se accedió a Firebase real ni se ejecutaron suites XCTest. Quedan pendientes en iPhone el diseño, la navegación desde Amigos, el enlace a ajustes de notificaciones, el cierre de sesión y el desbloqueo entre cuentas reales.

El 7 de noviembre de 2026 compiló la eliminación de cuenta con SDK 27.2 para iOS Simulator arm64, sin simulador ni Canvas. Sesenta comprobaciones temporales incluyeron las 31 anteriores de ajustes/desbloqueo y 29 de borrado: identidad antes de limpiar, orden y UID, errores por etapa, Google cancelado, reintento tras borrado parcial, progreso, duplicados y cambio de sesión. No hubo Firebase real, cuentas borradas ni ejecución de suites XCTest. Pendientes en iPhone la confirmación, reautenticación con ambos proveedores y el borrado real con una cuenta de prueba.

El 7 de noviembre de 2026 compiló la edición local de biografía con SDK 27.2 para iOS Simulator arm64, sin simulador ni Canvas. Se revisaron los dos accesos, el borrador separado y la protección del perfil propio; no se añadieron ni ejecutaron pruebas por este cambio de presentación. Diálogo, teclado y Guardar/Cancelar pendientes de comprobación manual en iPhone.

El 7 de noviembre de 2026 compiló la persistencia de bio con SDK 27.2 para iOS Simulator arm64. Veintisiete comprobaciones temporales con repositorios ficticios cubrieron modelos antiguos, validación y escritura, conservación de metadatos, nueva lectura/visitante, fallos y reintento, duplicados, cambio de sesión, cancelación y lecturas antiguas frente a un guardado. No se ejecutaron suites XCTest, Canvas o simulador ni se escribió en Firebase real. Guardado y recuperación reales tras reabrir, y lectura desde otra cuenta, pendientes de prueba manual en iPhone.

El 7 de noviembre de 2026 compiló Estadísticas con SDK 27.2 para iOS Simulator arm64, sin abrir simulador o Canvas. Treinta y dos comprobaciones temporales con repositorios ficticios cubrieron categorías, cierre exacto, activas excluidas, mayorías/empates/sin votos, errores, caché/reintento, perfil visitante, cambios de cuenta, cancelación y respuestas antiguas. No se ejecutaron suites XCTest ni se consultó Firebase real. La presentación y la lectura real de votos Android desde iPhone siguen pendientes de comprobación manual.

El 8 de noviembre de 2026 compiló el menú de perfiles de amigos con SDK 27.2 para iOS Simulator arm64, sin simulador ni Canvas. Cuarenta y una comprobaciones temporales con repositorios ficticios verificaron las acciones compartidas, UID, errores/reintento, progreso, duplicados, cancelación y cambios de sesión. No hubo acceso a Firebase ni ejecución de suites XCTest. Queda la comprobación manual en iPhone de la hoja, confirmaciones, navegación desde cada acceso y operaciones reales.

El 8 de noviembre de 2026 compiló la carga automática de «Hice caso» con SDK 27.2 y superó 42 comprobaciones temporales con repositorios ficticios: carga al entrar, votos/no votos, dudas cerradas/activas, caché, consultas en marcha, refresco/reintento, errores, visitante, sesión y cancelación. No se ejecutaron suites XCTest ni se abrió simulador/Canvas o Firebase real. Pendiente la revisión de la cabecera y las lecturas reales en iPhone. El porcentaje puede ser distinto de cero si ya hay votos en Firebase; sin dudas cerradas conserva `—`.

El 8 de noviembre de 2026 compiló el guardado de votos con SDK 27.2, sin abrir simulador/Canvas. Cuarenta comprobaciones temporales con repositorios ficticios cubren el caso de uso y ViewModel; se mantienen 42 de regresión de Estadísticas con el puerto ampliado. No se ejecutaron suites XCTest ni se accedió a Firebase real. La transacción, permisos, concurrencia y el recorrido iOS/Android se comprobarán con cuentas de prueba en iPhone.

El 8 de noviembre de 2026 compiló la escucha en vivo con SDK 27.2 para iOS Simulator arm64, sin simulador/Canvas. Treinta y nueve comprobaciones temporales con flujos ficticios verificaron cálculo, visibilidad, eventos sucesivos, voto remoto, reintento, cancelación, listener único, segundo plano, sesión y respuestas concurrentes; se mantienen las 40 de guardado y 42 de Estadísticas. No se ejecutaron suites XCTest ni se accedió a Firebase. Snapshots reales, permisos, animaciones y recorrido entre iOS/Android pendientes de comprobación en iPhone.

## 7. Seguridad y tratamiento de datos

- `AppDelegate` ejecuta `FirebaseApp.configure()` y `CaprichometroApp` lo conecta mediante `@UIApplicationDelegateAdaptor`. Conserva una única inicialización.
- `CapriceRepository.save` devuelve el ID; `SaveCapriceUseCase.execute` devuelve el `Caprice` completo con ese ID y el mismo `timestamp` generado antes de guardar. `Caprice` es `Identifiable` y `Hashable` para la navegación; `expirationTimestamp` es calculado y no se persiste. El esquema está en el [contrato](../architecture/firebase-data-contract.md).
- `GetCapricesUseCase` delega en la consulta por propietario. `GetFriendsCapricesUseCase` obtiene amigos mediante el cargador existente, reúne sus caprichos, ordena por fecha y aplica el límite global. `CapriceFeedViewModel` comprueba cancelación, versión de carga y UID antes de publicar resultados; los errores reales ofrecen reintento.
- `CapriceComposition` crea los repositorios y casos de uso de lectura, guardado, imágenes y notificaciones. `CreateCapriceViewModel` publica `createdCaprice` tras guardar y trata por separado los errores de notificaciones, registrados con `[CapriceNotifications]`, sin anunciar que el guardado falló.
- `Caprice.imageURL` es un `String` con valor por defecto vacío. El guardado y retorno de `SaveCapriceUseCase` conservan ese valor; `FirestoreCapriceRepository` escribe `imageUrl` solo si no está vacío y, al leer, usa una cadena vacía si falta.
- `CapriceImageProcessor` reduce a un máximo de 800 px, conserva proporciones/orientación y codifica WebP al 75 % fuera del hilo principal. La captura pasa primero por `cameraImageData(from:)`. `Base64ImageStorageRepository` devuelve un data URI; el campo no debe interpretarse siempre como una URL HTTP. `CapriceImageView` admite Base64 y HTTPS.
- `ScheduleCapriceNotificationsUseCase` pide autorización; si se deniega termina normalmente. Con permiso registra primero el cierre y después el aviso inicial si el capricho sigue activo. `UserNotificationsCapriceRepository` utiliza `UserNotifications`, identificadores por capricho y la fecha de cierre original, sin añadir cinco minutos nuevos al solicitar permiso.
- `AppDelegate` registra `UNUserNotificationCenter.current().delegate = self` al arrancar. `willPresent` y `didReceive` son asíncronos y `nonisolated`: el primero permite `.banner`, `.list` y `.sound`; el segundo conserva la ruta en el actor principal. Las solicitudes propias ya programadas quedan a cargo de iOS aunque la app no esté ejecutándose.
- La escucha de amigos filtra por `userId` y `timestamp > inicio`, con orden descendente. Se prepara antes de consultar el último documento para cubrir publicaciones durante esa consulta. La recuperación usa `FirestoreCapriceRepository(readSource: .server)` con límite 1; las lecturas normales del feed conservan su fuente por defecto.
- `NotifyFriendCapriceUseCase` evita duplicados pendientes o ya registrados. En directo comprueba el vencimiento antes y después del permiso; la recuperación permite el último capricho cerrado. El historial solo avanza después de que iOS acepte el aviso y nunca vuelve a una publicación anterior. No equivale a confirmar que el usuario lo haya leído.
- `capriceID` y `recipientUserID` son metadatos locales de las notificaciones, no campos nuevos de Firestore. El segundo permite detectar una cuenta distinta; los avisos antiguos sin él siguen comprobando el acceso propio/de amigos. El lector por ID valida los datos y `GetNotificationCapriceUseCase` reutiliza el cargador de amigos aceptados y no bloqueados para resolver al autor. Son comprobaciones de cliente, sin cambios en las reglas.
- Mantén `GoogleService-Info.plist` asociado al target de app y el tratamiento de `.onOpenURL` mediante `GIDSignIn.sharedInstance.handle(url)`.
- En `AuthViewModel`, limpia `password` al completar la autenticación y al cerrar sesión. Maneja `AuthenticationError.cancelled` sin mostrarlo como un fallo de acceso.
- La reserva del username se implementa en `FirestoreUserProfileRepository.save` mediante una transacción. El acceso social actual no completa automáticamente el perfil Firestore.
- `FirestoreFriendshipRepository` omite documentos mal formados al leer solicitudes y amigos aceptados. `LoadIncomingFriendRequestsUseCase` omite las relaciones cuyo perfil falte o lance `invalidUserProfileData`; conserva el orden de las solicitudes y de los amigos. Los demás errores se propagan al ViewModel y cargar una lista no modifica Firestore.
- `observeFriendships(for:)` devuelve `AsyncThrowingStream<[Friendship], Error>` y usa `query.snapshots` del SDK instalado. Conserva la actualización más reciente y cancela la tarea del adaptador al terminar el flujo. `ObserveFriendshipsUseCase` comprueba el UID y delega en el puerto.
- El ViewModel prepara ambas listas a partir de cada actualización mediante `incomingRequests(from:for:)` y `friends(from:for:)`. Esos métodos reutilizan las relaciones recibidas y consultan los perfiles y bloqueos necesarios. Los métodos de carga puntual siguen disponibles.
- `ContentView` inicia la observación con `.task(id: isLoggedIn)`. `startObserving` evita duplicarla para el mismo usuario; `stopObserving` cancela la tarea y limpia las listas. Se detiene antes de cerrar sesión y se reinicia si ese cierre falla. El ViewModel usa captura débil y cancela la tarea en `deinit`. La actualización manual llama a `restartObserving`.
- `RemoveFriendUseCase` recibe los UID de los dos participantes. El adaptador de Firestore comprueba la relación y la elimina en una transacción; si ya no existe, la operación se considera completada. `FriendRequestsViewModel` actualiza la lista tras el éxito y conserva al amigo si hay un error.
- `BlockUserUseCase` se compone en `UserProfileComposition`. `FriendRequestsViewModel` coordina el bloqueo y el estado `blockingUserID`; `SearchUserViewModel` desactiva el envío con `isFriendRequestBlocked`. La vista ofrece un menú con eliminar y bloquear. `GetBlockedUsersUseCase` y `UnblockUserUseCase` ya se componen en `makeProfileSettingsViewModel()`: leen los bloqueos salientes, resuelven perfiles y borran únicamente el bloqueo del UID de sesión. No recrean la amistad ni borran el bloqueo inverso; los perfiles ausentes o mal formados se omiten sin eliminar datos, y los errores reales se propagan.
- Para diagnosticar solicitudes, revisa el error registrado por `FriendRequestsViewModel`. Los mensajes informativos de Analytics o StoreKit no identifican por sí solos el fallo de ese flujo.

## 8. Documentación y entrega de cambios

- Mantén el README iOS alineado con el código. La creación actual usa pregunta y dos opciones; no la describas como el formulario anterior de nombre y precio.
- El historial iOS anterior procede de `develop-ios` del monorepo. El proyecto actual está en el repositorio separado; consulta el flujo de Git compartido para su integración.
- Evita incluir `UserInterfaceState.xcuserstate`, `xcuserdata`, cambios de firma personal o resultados de Xcode en entregas funcionales.
- Al explicar la incorporación de un archivo Swift, indica también si requiere pertenencia a un target o conexión desde las clases de composición existentes.

## 9. Verificación de cambios (obligatorio)

Además de las comprobaciones comunes, en iOS debe revisarse:

- La pertenencia de los archivos y productos Swift Package Manager al target correspondiente.
- La actualización del estado observable en `@MainActor` y el tratamiento de las tareas asíncronas iniciadas desde SwiftUI.
- La instancia compartida del ViewModel, la ausencia de escuchas duplicadas al navegar y la cancelación al cerrar sesión. El contador debe reflejar las solicitudes visibles y ocultarse con cero.
- Las firmas Swift, los requisitos de los protocolos y los `switch` afectados por cambios en enums.
- La construcción de los ViewModels usados por las previews con dependencias ficticias.
- La conservación de una única inicialización de Firebase y del callback URL de Google Sign-In.
- El esquema y destino de Xcode utilizados para compilar o ejecutar las suites XCTest afectadas.
- La distinción entre la escucha de amistades y la carga puntual del feed, y entre la antigüedad del post (actualización por minuto) y la cuenta atrás (por segundo).
- La reutilización del mismo `timestamp` para el cierre visual y el aviso, la conservación del guardado si falla una notificación y las dependencias ficticias de la preview de creación.
- Las dos fuentes de foto, cancelación y retirada de selección, descripción de cámara en el bundle, formato persistido `imageUrl` y compatibilidad con documentos sin imagen.
- El contenedor estable del cargador y la visualización de imágenes en tarjetas enlazadas al poll, manteniendo las consultas y los límites actuales del feed.
- La distinción entre feed puntual y escucha de avisos, el último aviso por cuenta/amigo, la recuperación con límite 1 y la cancelación de escuchas en segundo plano.
- La ruta conservada hasta preparar la sesión, la lectura del ID concreto, los avisos antiguos, la cuenta receptora y la cancelación al cerrar o cambiar de aviso. Distingue las comprobaciones de lógica de la pulsación real todavía pendiente.
