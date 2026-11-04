# ios.md — Caprichómetro para iOS

Instrucciones específicas de Swift, SwiftUI y Xcode. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos.

## 1. Descripción y objetivo del proyecto

La aplicación iOS utiliza Swift, SwiftUI, el SDK Firebase para Apple y Google Sign-In. Su entrada es `CaprichometroApp`, con `AppDelegate` adaptado al ciclo de vida SwiftUI.

La base revisada incluye autenticación, usuarios y amistades, creación de caprichos, feed de amigos y cuenta atrás de cinco minutos. `LoggedInView` ofrece las pestañas Inicio y Crear. `CapriceFeedViewModel` carga el feed y `CreateCapriceViewModel` abre `ActivePollView` tras el guardado y coordina las notificaciones locales. Las solicitudes y los amigos mantienen su escucha durante la sesión y el contador de solicitudes. Ya permite fotos desde cámara o galería y las muestra en el feed y el poll. Avisa de caprichos nuevos de amigos con la app abierta, recupera solo el último no notificado de cada amigo al volver y abre el capricho al pulsar un aviso propio o de un amigo. Los votos reales y los resultados siguen pendientes.

## 2. Reglas generales para modificar el código

- Conserva el ciclo de vida SwiftUI y la conexión existente entre `CaprichometroApp` y `AppDelegate`.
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
        └── Notification/
CaprichometroTests/
```

- `Infrastructure/App/Composition` contiene `AuthComposition`, `UserProfileComposition` y `CapriceComposition`.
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
- `LoggedInView` contiene dos pestañas, Inicio y Crear, cada una con su `NavigationStack`. Conserva `FriendsToolbarButton` y la instancia compartida del ViewModel de amistades.
- `CapriceFeedView` muestra hasta 20 caprichos de amigos aceptados y no bloqueados, con su autor. Carga con `.task`, ofrece reintento y actualización manual. Las consultas son puntuales; la escucha de amistades no convierte este feed en una escucha de caprichos.
- Cada tarjeta de `CapriceFeedView` es un `NavigationLink` que abre `ActivePollView` con el capricho y `authorUsername`. El detalle muestra el `@username`; el parámetro opcional conserva el título «Tu capricho» y el mensaje propio del flujo de creación cuando no se pasa un autor.
- El tiempo publicado y el estado de cada tarjeta usan `TimelineView` cada 60 segundos. La antigüedad se expresa como «Ahora», minutos, horas y días; la votación, como «Quedan 3 min», «Queda 1 min», «Cerró ahora» o «Cerró hace 2 min». El estado usa `expirationTimestamp` y la antigüedad, `timestamp`, sin consultar otra vez Firestore.
- `CreateCapriceView` navega con `navigationDestination(item:)` cuando `createdCaprice` recibe el capricho guardado. `ActivePollView` muestra pregunta, opciones y cuenta atrás actualizada cada segundo desde `timestamp + 300_000`. Al llegar a cero muestra «Votación cerrada», `00:00` y la fecha/hora de cierre; las opciones todavía son texto, sin votos ni porcentajes.
- En «Foto opcional», `CreateCapriceView` ofrece «Hacer foto» y «Elegir de la galería». `PhotosPicker` carga una sola imagen; `CapriceCameraPicker` adapta `UIImagePickerController` a pantalla completa y consulta el permiso mediante `AVCaptureDevice`. `Info.plist` contiene `NSCameraUsageDescription`; un permiso denegado ofrece abrir Ajustes. Cancelar la cámara conserva la foto anterior.
- Ambas fuentes llaman a `prepareImage(using:)`. El ViewModel mantiene datos preparados, progreso y error, y bloquea guardar mientras prepara. Sus versiones y cancelaciones impiden restaurar una foto quitada; una captura tiene un UUID de tarea y se libera al terminar la preparación.
- `CapriceImageView` muestra la foto en la miniatura, el poll y las tarjetas del feed. En el feed va bajo la pregunta, antes de las opciones, dentro del `NavigationLink`. Si `imageURL` está vacío no se añade una sección o vista de foto.
- Conserva el `ZStack` estable de `CapriceImageView` y su `.task(id: source)` con `loadedSource` e imagen en `@State`. Se corrigió un bucle al alternar indicador/foto con `Group`; no vuelvas a asociar la tarea a las ramas cambiantes. Una imagen ilegible muestra un error local sin impedir ver el resto del capricho.
- Los avisos de amigos reutilizan la lista compartida de amigos aceptados y no bloqueados. `LoggedInView` coordina la escucha mediante `.task(id:)`, la cancela en segundo plano o al salir de la sesión y no convierte el feed en una escucha en tiempo real. Los errores ofrecen reintento sin detener las escuchas de los demás amigos.
- Al entrar se consulta en el servidor solo el último capricho de cada amigo (`limit: 1`), aunque ya esté cerrado. El ID y la fecha del último aviso aceptado por iOS se guardan por cuenta/amigo en `UserDefaults`; así no se repiten al reiniciar. Sin historial, avisa una vez por el último de cada amigo. Un permiso denegado o un fallo de entrega no se marca como notificado.
- `AppDelegate.didReceive` recoge la pulsación normal y la pasa a `CapriceNotificationRouter`, compartido desde `CaprichometroApp`. `ContentView` abre `NotificationCapriceView` como hoja cuando la sesión está preparada. Consulta el documento por ID y muestra `ActivePollView`, con carga, error, reintento y cierre para volver a la pantalla anterior.
- Los caprichos propios se muestran como «Tu capricho»; los de amigos resuelven su `@username` y conservan la foto y el plazo original. Un documento borrado, mal formado o que ya no sea accesible tiene un mensaje. Una carga antigua o cancelada no sustituye la de otro aviso ni publica resultados después de cerrar sesión.
- Siguen pendientes perfiles y recuerdos, estadísticas, invitaciones para compartir, desbloqueo, votos y resultados. El flujo de fotos está en [caprichos](../architecture/modules/caprices.md); los avisos y su apertura, en [notificaciones](../architecture/modules/notifications.md). No hay push remotas de amigos con la app cerrada ni restauración automática del capricho activo si se abre la app sin pulsar un aviso.
- Las previews deben recibir ViewModels y repositorios ficticios. Abrir una preview no debe iniciar autenticación ni operaciones contra Firebase real.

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
- `BlockUserUseCase` se compone en `UserProfileComposition`. `FriendRequestsViewModel` coordina el bloqueo y el estado `blockingUserID`; `SearchUserViewModel` desactiva el envío con `isFriendRequestBlocked`. La vista ofrece un menú con eliminar y bloquear. Cuando se implemente el desbloqueo desde perfiles, deberá eliminar únicamente el documento creado por quien desbloquea. Ese caso de uso todavía no existe en iOS.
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
