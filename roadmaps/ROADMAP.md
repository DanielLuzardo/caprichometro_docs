# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

> [!NOTE]
> **Estado actualizado el 15 de noviembre de 2026:** Daniel confirma los flujos iOS implementados (Auth-first, App Check e iOS «Para ti» en `864f6fe`). Android `feature/caprices` añade carga progresiva *cache-first* (**5 primeros ítems instantáneos y revelado/hidratación de 5 en 5 hasta 20 por página**, con perfiles perezosos por página mediante `observeNextPage`), distancia aproximada **tanto en «General» como en «Amigos»** (`locationCell` opcional sin abrir visibilidad pública) y división en dos secciones (**`< 50 km`** sin cabecera ni texto arriba + **`«Caprichos más lejanos > 50 km»`** debajo) en ambos feeds (**126 tests JUnit5 en verde** y verificación en emulador). Los pendientes reales —incluidos estos matices que aún faltan en iOS— permanecen al final.

Actualización progresiva *cache-first* (Opción A: 5 primeros + 5 en 5 hasta 20 por página), distancia en «Amigos» y secciones `< 50 km` / `> 50 km` Android del **15 de noviembre de 2026** (`feature/caprices`):
- **Carga progresiva *cache-first* por páginas de 20 (5 primeros instantáneos + resto de 5 en 5 en `Amigos` y `General`):**
  - `ProgressiveFeedBatch` incorpora `totalAvailableCount`; `GetFriendsCapricesUseCase` y `GetNearbyCapricesUseCase` ordenan primero los candidatos ligeros y únicamente resuelven perfiles de autor (`UserProfileRepository`) hasta el límite visible de la página (`20`), emitiendo desde caché local primero hasta **`5`** elementos y completando el resto de la página de **`5` en `5`** (`5 → 10 → 15 → 20`) sin prehidratar ni asignar `CapriceFeedItem` de páginas futuras.
  - `CapriceViewModel` coordina ambos feeds con `PagedFeedController`: muestra los primeros `5` al instante, escalona los siguientes tramos de `5` cada `60 ms` dentro de la ventana de `20` ítems sin bloquear (`LinearProgressIndicator` sutil mientras sincroniza y pie de paginación oculto hasta terminar el tramo), y delega en `observeNextPage` al pulsar **«Cargar N más»** para hidratar la siguiente página (`5` primeros inmediatos y resto de `5` en `5`) reutilizando en memoria los candidatos ya ordenados. En refresco manual (`includeCache = false`) espera a completar la ronda evitando encogimientos intermedios del feed.
  - `AndroidLocationRepository` incorpora ruta rápida por caché reciente de 10 min, sonda paralela entre proveedores habilitados, coalescencia con `Mutex` y timeout de `2 500 ms`.
- **Distancia en `Amigos` y `General` (`locationCell` privada):** `Caprice.locationCell: String?` y `distanceCell()` (`nearbyCell ?: locationCell`) permiten calcular distancias aproximadas también en `Amigos` cuando existe permiso concedido en el dispositivo, sin solicitar permiso al arrancar `Amigos` ni exponer publicaciones privadas en `General` (`isVisibleTo` ignora `locationCell` y `CapriceScreen` la adjunta en silencio solo si el permiso ya está concedido).
- **Secciones `< 50 km` y `> 50 km` en ambos feeds:** `NearbyCellGrid.LOCAL_RADIUS_METERS` (`50_000.0`), `CapriceFeedSections` y `splitByDistanceRadius` ordenan arriba `< 50 km` (y dudas antiguas sin celda en `Amigos`) **sin cabecera ni texto explicativo**, y debajo `> 50 km` con el divisor **`«Caprichos más lejanos > 50 km»`** tanto en `Amigos` como en `General`.
- **Verificación:** **126 tests JUnit5 en 29 suites (`0` fallos, `0` errores, `0` omitidos)** + `assembleDebug` + emulador Android (`loadFriendsFeed[cache] total=39, hydrated=5, pageCap=5` en `1 561 ms` y `20` ítems en `2 106 ms`; `loadFriendsFeed[complete] total=39, hydrated=20` en `4 099 ms` sin hidratar `21..39` hasta pulsar `«Cargar 19 más»` → `"Mostrando los 39 caprichos disponibles"`; `loadNearbyFeed[cache]` en `154 ms` y `complete` en `414 ms` en `General`; verificación visual de `📍 Aprox. 90 km` y `«Caprichos más lejanos > 50 km»`). Pendiente de replicar en iOS (§ 6).

Actualización de «General», paginación de 20 en 20 y optimización de arranque Android del **15 de noviembre de 2026** (`feature/caprices`):
- **Renombrado de interfaz «Para ti» → «General» (solo Android por ahora):** `HomeScreen` (`Amigos` | `General`), `CapriceScreen` («Mostrar también en General» / «Publicar en General»), `ActivePollScreen` (`GENERAL · ...`), `CapriceViewModel` (`HomeFeedTab.GENERAL`) y mensajes de `ApproximateLocation` usan ya la etiqueta **General**, manteniendo sin cambios el campo `nearbyCell` de Firestore y la rejilla `NearbyCellGrid` para total interoperabilidad con iOS (en iOS sigue llamándose «Para ti»). Además, cada tarjeta de `General` muestra icono de pin + distancia aproximada en una línea dedicada bajo categoría/antigüedad.
- **Paginación incremental de 20 en 20 (solo Android por ahora):** `CapriceViewModel` obtiene hasta `200` ítems en `Amigos` (`perFriendLimit = 100`) y todos los públicos en `General`, mostrando inicialmente los **20 más recientes/cercanos** y renderizando `FeedPaginationFooter` en `HomeScreen` («Mostrando X de Y caprichos» + botón **«Cargar N más»** instantáneo en memoria sin reconsultar Firestore).
- **Optimización de arranque frío y caché en Android:**
  - `CapriceCacheControl` + caché TTL de 30 s con `Mutex` por `userId` en `FirestoreCapriceRepository` (evita relecturas al recuperar avisos de caprichos y decisiones tras el feed), `Mutex` single-flight en `FirestoreUserProfileRepository.getUserById`, consultas paralelas (`async` salida/entrada) + caché TTL de 15 s con `Mutex` para bloqueos en `FirestoreFriendshipRepository`, y pool elevado a `Semaphore(8)` en `GetAcceptedFriendsUseCase`, `GetFriendsCapricesUseCase` y `GetNearbyCapricesUseCase`.
  - Fusión del listener en vivo por amigo mediante `CapriceObservationRepository.observeFriendUpdates` / `ObserveFriendCapricesUseCase.observeAllUpdates` (1 solo `addSnapshotListener` por amigo en lugar de 2 para altas y decisiones finales).
  - Compuerta de arranque escalonada en `MainActivity` + flag síncrono `isFeedLoading = true` en `CapriceViewModel.loadFriendsFeed()` (evita doble cancelación con `HomeScreen`, suprime invalidación de cachés en el arranque inicial salvo refresco manual y difiere `listenToIncomingRequests`, `fetchUserCaprices` y recuperación de avisos hasta completar el primer feed o un tope de 4 s).
  - Ubicación aproximada rápida en `AndroidLocationRepository` (caché reciente de 10 min para celdas de ~5,5 km y timeout de 1 800 ms con sonda única cuando ya existe `lastKnownLocation`, evitando esperas de 5 s × proveedor) y paralelismo con `getBlockedUserIds` en `GetNearbyCapricesUseCase`.
- **Verificación:** **117 tests JUnit5 (`0` fallos, `0` errores, `0` omitidos)** + APK debug + medición en emulador (`3322 ms` en arranque en frío con 39 docs reales y **0 lecturas adicionales** al recuperar avisos posteriores, `723 ms` en refresco manual en caliente, y bajada de `5833 ms` → **`2443 ms`** en `General`, verificando visualmente la barra `"Cargar 19 más"`, expansión a 39, distancia con pin en fila dedicada y toggle `"Mostrar también en General"`). Queda documentada como pendiente iOS § 6 al final.

Actualización de feed público «Para ti» (hoy «General» en Android) del **15 de noviembre de 2026** (`feature/caprices`):
- **Dominio y rejilla interoperable (`0` imports Android/Firebase en los archivos añadidos):** `Caprice.nearbyCell: String?` (y `Builder.setNearbyCell`), `CapriceFeedItem` (`canOpenAuthorProfile`, `approximateDistanceMeters`), `ApproximateLocation`, `DeviceLocationException`, `NearbyCellGrid` (`v1_<latIdx>_<lonIdx>`, paso `0.05°`, lat `[0..3599]`, lon módulo `7200`, distancia Haversine al centro y etiquetas «En tu zona» / «Aprox. X km») y puertos `DeviceLocationRepository`, `ApproximatePlaceNameRepository` y `NearbyCapriceRepository`.
- **Casos de uso y voto público:** `GetNearbyCapricesUseCase` (filtra publicaciones propias, inválidas y bloqueos salientes; orden distancia ascendente → `timestamp` descendente → `id` ascendente; resolución única por UID con `Semaphore(4)` y `canOpenAuthorProfile = false`), `GetApproximatePlaceNameUseCase` y `CastVoteUseCase` (permite votar a no amigos solo cuando `!caprice.nearbyCell.isNullOrBlank()`, manteniendo voto único, veto al autor, 5 minutos y bloqueos bidireccionales).
- **Adaptadores e infraestructura:** `AndroidManifest.xml` declara únicamente `ACCESS_COARSE_LOCATION`; `AndroidLocationRepository` (`LocationManager`, solo permiso aproximado al abrir «Para ti» o activar el toggle), `AndroidApproximatePlaceNameRepository` (`Geocoder` en español con caché por celda), `FirestoreNearbyCapriceRepository` (`whereNotEqualTo("nearbyCell", "")`, `orderBy("nearbyCell")`, `limit(20)` + `startAfter`, `Source.SERVER`, sin corte de radio), `FirestoreCapriceMapper`, `FirestoreCapriceRepository` y transacción atómica en `FirestoreVoteRepository`.
- **Interfaz:** pestañas `Amigos` | `Para ti` en `HomeScreen` con estado/errores/caché de 60 s independientes y apertura de ajustes si se deniega ubicación; toggle optativo «Mostrar también en Para ti» (apagado por defecto) en `CapriceScreen`; insignia `PARA TI` + «Zona aproximada · …» y errores visibles en `ActivePollScreen`/`ResultScreen`.
- **Verificación:** **114 unit tests JUnit5 (`0` fallos, `0` errores, `0` omitidos)** incluyendo 5 nuevas suites de «Para ti» (`NearbyCellGridTest`, `GetNearbyCapricesUseCaseTest`, `GetApproximatePlaceNameUseCaseTest`, `CapriceNearbyTest`, `CapriceViewModelNearbyTest`), más comprobación en emulador Android (diálogo solo aproximado, denegación/ajustes, lectura real en Firestore desde «Para ti» ordenando publicaciones iOS existentes a ~1735 km, resolución de zona «Las Palmas de Gran Canaria» y preparación de celda en `CapriceScreen`). Queda pendiente únicamente validar en vivo entre dos cuentas un voto de no amigo dentro de los 5 minutos y confirmar la regla Firestore de `votes` para ese caso.

Actualización de paridad menor y selector de fecha Android del **15 de noviembre de 2026**:
- **Decisión final rectificable y renotificación:** `UpdateFinalDecisionUseCase` admite cambiar `finalDecision` (`1` ↔ `2`) con no-op si se elige la misma opción; `ResultScreen` incorpora el botón «Rectificar opinión final» (con confirmación/cancelación y `ActivePollViewModel.clearError()`); y `NotifyFriendCapriceUseCase.checkAndNotifyFriendFinalDecisions` compara `decidedAt > lastTs` para renotificar a amigos tras rectificaciones.
- **Sello en empates en Recuerdos (`ProfileViewModel` + `ProfileScreen`):** `verdictCache` guarda `CachedVerdictEntry(finalDecision, verdict)` (invalidándose si cambia la decisión) y separa `CachedVerdict.DECIDED_TIE` en `ProfileState.decidedTieIds`, mostrando el sello verde (`Icons.Filled.Verified` sobre `#9EE03A`) igual que iOS sin alterar `hiceCasoPercent`.
- **Selector de fecha de nacimiento en registro (`AuthScreen`):** corregido el contraste oscuro completo en `BirthdayPickerDialog` (`AuthDarkColorScheme`, `DatePickerDefaults.colors(...)` en diálogo y calendario, `usePlatformDefaultWidth = false`, fechas hasta hoy en `ZoneOffset.UTC`, formato `dd/MM/yyyy`).
- **Pendientes de producto en el roadmap:** registradas como tareas `[ ]` en el bloque final (§ 5) la decisión sobre `birthday`, la acción de «Ver todas» en Estadísticas y futuras notificaciones push remotas (FCM / Cloud Functions).
- Verificación Android tras el último cambio de código: `.\gradlew.bat testDebugUnitTest assembleDebug --no-daemon --console=plain` en verde (**96 tests unitarios, 0 fallos, 0 errores, 0 omitidos**) y APK debug ensamblado (`assembleDebug`); sin comprobación visual en emulador en esta iteración.

Actualización de autenticación y avatares Android del **13 de noviembre de 2026**:
- **`feature/authentication` (`014395b`):** corrige `RegisterUseCase` para autenticar primero en Firebase Auth antes de consultar `usernames/{username}` y añade rollback automático (`deleteAccount()` con respaldo `signOut()`) si el `@username` ya está ocupado o falla `saveProfile`. Nuevos tests en `AuthUseCasesTest` verificando orden de ejecución y rollback.
- **`feature/voting` (`db1d309`):** propaga `photoUrl` y `UserAvatar` (con `remember(photoUrl)` y fallback `onError` a inicial) a todas las pantallas restantes (`ActivePollScreen`, `ResultScreen`, `AddFriendScreen` en solicitudes, amigos y tarjeta VIP, selector modal de audiencia en `CapriceScreen` y lista de bloqueados en `ProfileScreen`), añade `ProfileCacheControl` para invalidar la caché de perfiles de 60 s en refrescos de feed/avisos/Perfil/Amigos, carga temprana de `currentUserProfile` en arranque en frío (`FriendshipViewModel` + `MainActivity`) y `.catch` en los colectores en vivo de caprichos/decisiones de amigos.
- Verificación Android tras el último cambio: `.\gradlew.bat testDebugUnitTest assembleDebug --no-daemon --console=plain` en verde (**93 tests unitarios, 0 fallos, 0 errores, 0 omitidos**) y comprobación en emulador (`ResultScreen` mostrando avatar real y sin crash ante `PERMISSION_DENIED`).

**Validación manual confirmada por Daniel el 8 de noviembre de 2026:** ha probado todos los flujos iOS implementados, incluidos los que este documento dejaba pendientes de revisión en dispositivo o con Firebase. Esas comprobaciones se dan por completadas; las tareas abiertas siguientes corresponden a funciones o cambios de código todavía pendientes. Los registros de compilación y tests automáticos conservan las ejecuciones realmente realizadas por el agente.

La última revisión detallada de Android registrada en este documento corresponde a sus commits y verificaciones fechados más abajo. El checkout Android disponible durante esta actualización es histórico; por eso no se afirma que Para ti falte en Android hasta revisar el repositorio separado y su rama actual. La parte de iOS se contrastó con `feature/caprices` en `864f6fe` y con la confirmación funcional de Daniel.

Actualización de perfiles del **8 de noviembre de 2026**: Android `develop`/`feature/voting` contrastado hasta `057fad1` ya conecta los tres puntos del visitante a una hoja con eliminar/bloquear y confirmaciones. iOS añade ese mismo acceso reutilizando las acciones compartidas. Compilación y 41 comprobaciones locales verificadas. Se conserva el estado de las demás tareas de la revisión anterior.

---

Actualización de votaciones del **8 de noviembre de 2026**: iOS incorpora `ResultView`, `CalculateVerdictUseCase` y `StandardVerdictStrategy` sobre `5af86f8`, contrastados con Android `057fad1`. Abre resultados al vencer y directamente para caprichos cerrados, con ganador/empate/cero votos y acceso al perfil del autor amigo. Compilación y 17 comprobaciones de cálculo más 46 de integración verificadas. En esa etapa, los distintivos de recuerdos seguían pendientes; se añaden en la ampliación siguiente.

Actualización de Recuerdos del **8 de noviembre de 2026**: iOS incorpora los distintivos de ganador sobre `f712ad1`, contrastados con Android `057fad1`. Reutiliza la lectura de Estadísticas y el cálculo del poll; reloj para activos, check verde para primera opción, cruz roja para segunda y sin marca de ganador para empate/cero votos. Compilación y 69 comprobaciones locales verificadas.

Actualización de biografía del **8 de noviembre de 2026**: iOS permite vaciar `bio` al guardar desde el editor, directamente en `develop` por petición del usuario; Android `057fad1` ya lo admite. Compilación con SDK 27.2 y 30 comprobaciones locales de biografía verificadas. Los avances de votaciones continúan en `feature/voting`, todavía sin integrar en ese `develop`.

Actualización de estados del **9 de noviembre de 2026**: iOS incorpora `PollState` en `feature/voting` sobre `cde8ac8`, con las mismas cuatro fases de Android `057fad1` y consumo desde el ViewModel y las vistas. Compilación y 76 comprobaciones locales verificadas, incluida la invalidación de la vista al llegar los votos de un capricho ya cerrado. La matriz mantiene el formato de cuatro columnas: filas completas primero con **Paridad total** y filas parciales o pendientes al final.

Actualización de fotos del **9 de noviembre de 2026**: iOS añade `FullScreenImageViewer` y el adaptador nativo `ZoomableImageView` desde votación y resultados, sobre `574f1ee`, con referencia Android `057fad1`. Incluye pellizco 1…4,5×, paneo y doble toque 2,5×/restablecer. Compilación con SDK 27.2 verificada. El acceso desde el feed sigue separado como pendiente.

Actualización de concurrencia y borrado seguro del **9 de noviembre de 2026**: Android actualiza `DeleteAccountUseCase` con propagación estricta de errores en cada etapa de limpieza, y añade soporte para lotes fraccionados en 450 documentos (`.chunked(450)`) en `FirestoreFriendshipRepository` y `FirestoreCapriceRepository`, blindando la app frente a los límites de transacción de Firestore. Además, se desacoplan todas las operaciones de red de los repositorios hacia `Dispatchers.IO` (`withContext` y `flowOn`), y se implementa `SetOptions.merge()` y parseo defensivo de `bio` en `FirestoreUserProfileRepository`. Todos los tests unitarios verificados en verde.

Actualización del feed del **10 de noviembre de 2026**: iOS conecta las fotos de `CapriceFeedView` al visor existente mediante `PhotoRoute` y un presentador único. Foto, perfil y capricho tienen botones independientes. Contrastado con `HomeScreen` de Android `develop` `2b5dc13`; compilación con SDK 27.2 verificada. El acceso desde el feed queda con **Paridad total**, sin alterar las optimizaciones o el resto de tareas abiertas.

Actualización de tests del **10 de noviembre de 2026**: iOS incorpora 33 tests XCTest permanentes sobre `883a765`, tomando los siete escenarios de `VotingUseCasesTest` de Android `develop` `2b5dc13` y añadiendo estados, errores, sesión, escucha y la regresión de veredictos cerrados. El target iOS compila con `build-for-testing` (SDK 27.2); los mismos fuentes superan **50 XCTest, 0 fallos**, en un runner temporal macOS, incluidos 17 tests anteriores. No se arrancó simulador ni se consultó Firebase. Los tests quedan dentro del proyecto; esta fila pasa a **Paridad total** y las tres tareas todavía incompletas permanecen al final de la matriz.

Actualización de carga del **10 de noviembre de 2026**: iOS `feature/caprices` sobre `275a7fc` incorpora la consulta simple por `userId` con orden/límite local de Android `develop` `2b5dc13`, grupo de hasta cuatro peticiones, caché de perfiles del feed durante 60 segundos y reutilización de Inicio por cuenta/amigos. La recuperación de avisos ya era concurrente. Se mantienen los errores visibles y la cancelación; no se cambian listeners ni datos. Se leen todos los caprichos del propietario antes de recortar, como Android; no es una reducción de lecturas ni un benchmark. Target iOS compilado con SDK 27.2; **69 XCTest superados, 0 fallos**, sobre los mismos fuentes en macOS, incluidos 19 nuevos. La optimización pasa a **Paridad total**; las dos filas incompletas siguen al final.

Actualización de optimización de carga del **12 de noviembre de 2026**: Android implementa las mejoras evaluadas en el estudio de rendimiento (ya retirado tras su aprobación): caché de perfiles con TTL de 60 s en `FirestoreUserProfileRepository`, pool de concurrencia limitado a 4 peticiones (`Semaphore(4)`) en `GetFriendsCapricesUseCase`, `GetAcceptedFriendsUseCase` y `ProfileViewModel`, filtrado en lote de bloqueos propios salientes en `GetAcceptedFriendsUseCase`, carga de Perfil en dos fases (muestra perfil y recuerdos al instante y resuelve veredictos en segundo plano cancelable) y `loadFriendsFeedIfNeeded()` en `CapriceViewModel`. Todos los tests unitarios verificados en verde.

Actualización de audiencia selectiva Android del **12 de noviembre de 2026**: Android incorpora la selección de amigos destinatarios al crear un capricho (`Caprice.visibleToUserIds` + `Caprice.isVisibleTo`). Por defecto todos los amigos aparecen seleccionados en la hoja modal de `CapriceScreen`; el cliente filtra feed, avisos, apertura por `capriceId` y perfil visitante y conserva compatibilidad con documentos sin el campo. Todos los tests unitarios verificados en verde.

Actualización de audiencia selectiva iOS del **12 de noviembre de 2026**: `feature/caprices` añade el selector a `CreateCapriceView` y persiste `visibleToUserIds` mediante `SaveCapriceUseCase` (`df209da`). Mantiene seleccionados todos los amigos por defecto y filtra feed, perfil visitante, detalle, avisos y emisión de votos. Las reglas de Firestore no se modificaron: el filtrado actual es de cliente y la protección frente a lecturas directas queda pendiente.

Actualización de seguridad y App Check del **13 de noviembre de 2026**: Android integra `FirebaseAppCheck` por variante (`DebugAppCheckProviderFactory` en `debug` y `PlayIntegrityAppCheckProviderFactory` en `release`) en `AppCheckInstaller` + `MainActivity` (`43d29e8`), registra la app Android en Firebase Console (Play Integrity, TTL 1 h) con token de debug configurado, y aplica reglas privadas de Firestore directamente en Firebase Console sin exponerlas en GitHub. En iOS, el commit `902a086` enlaza `FirebaseAppCheck` y lo configura antes de `FirebaseApp.configure()`: usa `AppCheckDebugProviderFactory` en `DEBUG` y `CaprichometroAppCheckProviderFactory` con App Attest/DeviceCheck en producción. Daniel confirmó que completó App Attest, la capacidad/entitlement, el token de debug, la verificación del tráfico y **Enforce**; la Tarea 10 queda completada.

Actualización de perfiles y seguridad del **14 de noviembre de 2026**: iOS inicia la foto de perfil en `feature/profile`: cámara/galería, compresión WebP Base64, cambio y eliminación, escritura parcial de `photoUrl` y avatares en Perfil, feed, votación activa, detalle abierto desde aviso, Amigos, solicitudes, opciones de amistad y bloqueados. Las instancias visibles de cada avatar ya se actualizan en vivo con una escucha Firestore compartida por UID, liberada cuando desaparece el último suscriptor. `ResultView` muestra la foto del autor en `feature/voting` y el selector de audiencia ya muestra avatares en `feature/caprices`. Daniel confirma que App Check está terminado; la Tarea 10 queda cerrada por su confirmación.

Actualización de patrones del **10 de noviembre de 2026**: iOS `feature/caprices` sobre `8cade8b` incorpora `Validator`/`BaseValidator`, los eslabones de `CapriceValidators`, `CapriceDraft` y `Caprice.Builder`, contrastados con Android `develop` `2b5dc13`. El formulario y el Builder reutilizan las reglas existentes; el caso de uso valida antes de guardar y conserva foto/fecha al añadir el ID de Firestore. Compilación del target real con SDK 27.2 y **84 XCTest superados, 0 fallos** en macOS sobre los mismos fuentes puros y tests (15 nuevos). Sin interfaz ni Firebase real. Chain + Builder pasan a **Paridad total**; la invitación nativa queda como única fila incompleta.

Actualización de invitaciones del **11 de noviembre de 2026**: iOS adopta el flujo por username de Android `3b9e723`: HTTPS compartible de la misma página GitHub Pages en ambas apps, abrir la app, buscar al usuario, solicitud manual y aceptación. El router retiene el nombre durante el login. Se retiran tokens, uso único y amistad automática; no se crean documentos para compartir. 95 XCTest superados en macOS, target real compilado con SDK 27.2, tres comprobaciones de reglas y validación del HTML/scheme de GitHub Pages. Las diferencias de presentación/extracción al pegar de Android quedan al final.

Actualización de interfaz del **11 de noviembre de 2026**: `CreateCapriceView` adopta el diseño de creación Android `develop` `3b9e723`: oscuro/lima, Compra/Plan, campos con borde, foto con hoja cámara/galería, tarjetas informativas y botón fijo de publicación. Se mantienen las validaciones, fotos y navegación existentes. Compilación con SDK 27.2 verificada; sin ejecución de interfaz ni cambios de Firebase.

Actualización visual del feed del **11 de noviembre de 2026**: iOS `feature/caprices` sobre `37c6c57` adopta las tarjetas de `HomeScreen` de Android `develop` `3b9e723`: oscuro/lima, avatar, cápsula de estado, foto de 200 puntos y opciones A/B, con cabecera de actualización y estados vacío/carga/error. Conserva el acceso iOS a Amigos y su contador, perfiles, visor, poll, refresco, caché y reloj de 60 segundos. Compilación con SDK 27.2 verificada; sin ejecución de interfaz ni cambios de Firebase.

Actualización de barra inferior del **11 de noviembre de 2026**: iOS adapta Inicio/Crear/Perfil a la captura de Daniel con barra negra plana, línea superior, tres iconos sin texto y selección lima. Mantiene el mismo `TabView`, selección, pantallas y estado; la barra nativa se oculta en las tres pestañas. Cambio de presentación, sin modificar Firebase ni funciones de navegación.

Actualización de icono del **11 de noviembre de 2026**: iOS incorpora el logo existente del login como `AppIcon.png` universal, RGB opaco de 1024 × 1024. Se verifican la imagen y el icono incluido por Xcode en el bundle (SDK 27.2). Android `develop` `3b9e723` mantiene el launcher predeterminado según Manifest y `ic_launcher_foreground.xml`; esta diferencia se refleja al final de la matriz.

## 📊 1. Matriz Real de Paridad (Verificada en Código)

| Funcionalidad / Módulo | Android (Adrián) | iOS (Daniel) | Estado Real |
| :--- | :---: | :---: | :---: |
| **Autenticación, Registro y `@username` único** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Amistades en Tiempo Real, Solicitudes y Bloqueos** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Creación de Caprichos (Pregunta + 2 opciones)** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Diseño de creación oscuro/lima y botón fijo** | ✅ `CapriceScreen` | ✅ `CreateCapriceView`, foto y hoja cámara/galería | 🟢 Paridad total |
| **Compresión local WebP (800 px / 75%)** | ✅ `ImageCompressor` | ✅ `CapriceImageProcessor` | 🟢 Paridad total |
| **Almacenamiento Base64 a 0€ (`imageUrl` en Firestore)** | ✅ `Base64ImageStorageRepository` | ✅ `Base64ImageStorageRepository` | 🟢 Paridad total |
| **Renderizado sin parpadeo (Anti-flicker)** | ✅ `ImageModelHelper` (`LruCache`) | ✅ `CapriceImageView` estable | 🟢 Paridad total |
| **Feed Social de Inicio (cache-first, stream progresivo, distancia y `< 50 km` / `> 50 km`)** | ✅ `HomeScreen` (`Amigos`: cache-first + tanda de 5, 20 iniciales con `FeedPaginationFooter`, distancia con `locationCell`, `< 50 km` sin texto / `> 50 km` lejos) | ⚠️ Muestra hasta 20 en bloque, sin paginación ni distancia/secciones | 🔵 **Falta en iOS: paginación, cache-first/5 iniciales, distancia en Amigos y secciones 50 km** |
| **Diseño del feed: tarjetas oscuras, avatar lima, estado, foto y opciones A/B** | ✅ `HomeScreen` | ✅ `CapriceFeedView`, con actualización, Amigos y estados de contenido | 🟢 Paridad total |
| **Avisos locales de duda propia (Inicio + Cierre a 5 min con app cerrada)** | ✅ `AlarmManager` + `BroadcastReceiver` | ✅ `UNTimeIntervalNotificationTrigger` | 🟢 Paridad total |
| **Cámara Nativa (Disparo directo al crear duda)** | ✅ `TakePicture` + `FileProvider` + Galería | ✅ `CapriceCameraPicker` + Galería | 🟢 Paridad total |
| **Aviso cuando un amigo sube un capricho (En vivo con app abierta)** | ✅ `ObserveFriendCapricesUseCase` + `FirestoreCapriceObservationRepository` | ✅ `ObserveFriendCapricesUseCase` | 🟢 Paridad total |
| **Recuperación al abrir la app del último capricho pendiente por amigo + Historial local** | ✅ `NotifyFriendCapriceUseCase` + `SharedPreferences` | ✅ `NotifyFriendCapriceUseCase` + `UserDefaults` | 🟢 Paridad total |
| **Abrir el capricho exacto por `capriceId` al pulsar cualquier notificación** | ✅ `GetNotificationCapriceUseCase` + `FirestoreCapriceDetailsRepository` | ✅ `CapriceNotificationRouter` + `GetNotificationCapriceUseCase` | 🟢 Paridad total |
| **Etiquetas de minutos restantes / hora de cierre en Feed y Detalle** | ✅ `Quedan X min` / `Cerró hace X min` + hora cierre | ✅ `Quedan X min` / `Cerró hace X min` + hora cierre | 🟢 Paridad total |
| **Pestaña y Pantalla de Perfil + Cuadrícula de Recuerdos (3 columnas)** | ✅ `ProfileScreen` + `ProfileViewModel` | ✅ Perfil propio y cuadrícula con reloj/veredicto y apertura de resultados | 🟢 Paridad total |
| **Distintivos de veredicto en Recuerdos** | ✅ Check/cruz por mayoría y reloj activo | ✅ Mismos estados y colores, usando la carga compartida de Estadísticas | 🟢 Paridad total |
| **Pestaña de Estadísticas (dona + 4 categorías)** | ✅ Canvas y votos de dudas cerradas | ✅ `ProfileStatisticsView` + `GetProfileStatisticsUseCase`, con lectura puntual de votos | 🟢 Paridad total |
| **Ver Perfil de un Amigo desde la lista (Modo visitante)** | ✅ `ProfileScreen` | ✅ `FriendProfileView` + `ProfileView` | 🟢 Paridad total |
| **Eliminar o bloquear desde el perfil visitante** | ✅ `ModalBottomSheet` con confirmaciones y aislamiento (`44cf30a` / `1cf4bc1`) | ✅ Tres puntos, hoja, confirmaciones y acciones compartidas | 🟢 Paridad total |
| **Abrir perfil del autor desde feed, detalle y resultados** | ✅ Nickname/avatar en `HomeScreen`, `ActivePollScreen` y `ResultScreen` | ✅ Nickname en feed/detalle y título/avatar en resultados, también desde avisos | 🟢 Paridad total |
| **Pantalla de Veredicto / Resultados (`ResultScreen`)** | ✅ Interactiva y con veredicto real | ✅ `ResultView`, ganador/empate/cero votos, apertura automática y directa si cerrado | 🟢 Paridad total |
| **Biografía persistida y visible al visitar perfiles** | ✅ `UserProfile.bio` + `UpdateBioUseCase`, escritura parcial defensiva y merge | ✅ `users/{uid}.bio`, edición y borrado de la bio propia y lectura de amigos | 🟢 Paridad total |
| **Hoja de Ajustes: Amigos, Notificaciones y Cerrar sesión** | ✅ `ProfileScreen` | ✅ `ProfileSettingsView`, con diseño Android | 🟢 Paridad total |
| **Listar y desbloquear usuarios desde Privacidad** | ✅ `GetBlockedUsersUseCase` + `UnblockUserUseCase` | ✅ Mismos casos de uso y ruta de datos | 🟢 Paridad total |
| **Estados de votación (`State`)** | ✅ `PollState`: Active, Voted, Author y Expired | ✅ `PollState`: active, voted, author y expired | 🟢 Paridad total |
| **Cálculo del veredicto (`Strategy`)** | ✅ `VerdictStrategy` + `StandardVerdictStrategy` | ✅ `VerdictStrategy` + `StandardVerdictStrategy` | 🟢 Paridad total |
| **Votaciones Reales Persistidas en Firestore** | ✅ Completado (`feature/voting`) | ✅ Guardado, voto propio, escucha, recuentos y barras en vivo | 🟢 Paridad total |
| **Visor de fotos en votación y resultados (Zoom + Gestos)** | ✅ `FullScreenImageViewer`: pellizco, paneo y doble toque | ✅ Visor compartido SwiftUI/UIScrollView con los mismos gestos | 🟢 Paridad total |
| **Borrado de cuenta y limpieza asociada** | ✅ Limpieza en cascada (caprichos, votos, bloqueos, amistades, perfil y auth), lotes de 450 y propagación de errores | ✅ Mismo alcance, reautenticación, lotes de 450, errores y reintento | 🟢 Paridad total |
| **Abrir el visor de fotos desde el feed** | ✅ Foto de `HomeScreen` abre el visor | ✅ Foto independiente con `PhotoRoute` abre el mismo visor; perfil y capricho conservan su ruta | 🟢 Paridad total |
| **Tests unitarios de votaciones dentro del repo** | ✅ `VotingUseCasesTest` | ✅ `VotingUseCasesTests` (18) y `ActivePollViewModelTests` (15), dobles y reloj fijo | 🟢 Paridad total |
| **Optimización de consultas Firestore sin bloqueo de índice compuesto** | ✅ Query simple, orden local, consultas concurrentes, caché de perfiles y feed reutilizado | ✅ Mismo enfoque, hasta cuatro peticiones, caché 60 s y reutilización por cuenta/amigos | 🟢 Paridad total |
| **Validación y construcción (`Chain of Responsibility` + `Builder`)** | ✅ `CapriceValidators` + `Caprice.Builder` | ✅ Cadena de dominio compartida por formulario/Builder y guardado mediante Builder | 🟢 Paridad total |
| **Compartir Invitación nativa (`Share Sheet`) con `@username`** | ✅ En `AddFriendScreen` | ✅ Hoja nativa con username real y enlace | 🟢 Paridad total |
| **Enlace HTTPS por username y búsqueda tras login** | ✅ `InviteDeepLink`, GitHub Pages y búsqueda diferida | ✅ Mismo GitHub Pages, scheme, router y búsqueda diferida; solicitud manual | 🟢 Paridad total |
| **Icono de app con el logo de Caprichómetro** | ✅ Adaptive Icon (`ic_launcher_background` `#0D0D0D` + `ic_launcher_foreground` con el logo vectorial) | ✅ `AppIcon` con el logo del login, PNG RGB de 1024 × 1024 | 🟢 Paridad total |
| **Audiencia selectiva (elegir amigos por capricho)** | ✅ `visibleToUserIds` + selector en `CapriceScreen` y filtrado de cliente | ✅ `visibleToUserIds` + selector en `CreateCapriceView` y filtrado de cliente | 🟢 **Paridad total** |
| **Registro seguro bajo `isSignedIn()` (Auth antes de `usernames` + rollback)** | ✅ `RegisterUseCase` (`014395b`) | ✅ `RegisterUserUseCase` autentica primero, comprueba y guarda después; rollback con `deleteAccount()` y respaldo `signOut()` | 🟢 **Paridad total; flujo confirmado por Daniel** |
| **Seguridad: Firebase App Check (cliente)** | ✅ `AppCheckInstaller` (`Debug` + `Play Integrity`) | ✅ `AppCheckDebugProviderFactory` (`DEBUG`) + `AppAttestProvider`/`DeviceCheckProvider` (Release), commit `902a086`; configuración completa confirmada por Daniel | 🟢 **Paridad total** |
| **Decisión final del autor tras el cierre + aviso a amigos** | ✅ Selector en `ResultScreen`, botón de rectificación, sello en empates, badge `Pendiente` y avisos (`finalDecision`) | ✅ Selector en `ResultView` (re-editable), sello en empates, badge de Recuerdos y avisos locales a amigos visibles | 🟢 **Paridad total** |
| **Foto de perfil del usuario (`photoUrl`)** | ✅ `UserAvatar` en todas las pantallas, WebP Base64 e invalidación de caché (`ProfileCacheControl`) | ✅ Cámara/galería, edición y borrado; avatares en Perfil, Feed, poll, Amigos, bloqueados, `ResultView` y selector de audiencia. Listener en vivo por UID mientras el avatar está visible | 🟢 **Paridad total en ramas feature** |
| **Pase de Círculo Privado (tarjeta VIP) y extracción al pegar texto** | ✅ Tarjeta VIP en `AddFriendScreen` y extracción con `InviteDeepLink` | ⚠️ Botón/hoja nativa; sin tarjeta VIP ni extracción al pegar | 🔵 **Falta en iOS** |
| **Feed público opcional («General» en Android / «Para ti» en iOS)** | ✅ Pestaña `General`, carga cache-first + streaming desde 5, pin + distancia, secciones `< 50 km` / `«Caprichos más lejanos > 50 km»`, paginación 20 en 20 | ✅ Pestaña «Para ti», descubrimiento global sin radio máximo y orden por cercanía (sin renombrar, paginar, hacer streaming ni dividir en 50 km) | 🔵 **Falta en iOS: «General», paginación, streaming 5 + resto y secciones `<50/>50 km`** *(+ validar voto vivo no amigo)* |

---

## 🗺️ 2. Estado de las Fases del Proyecto

```text
[ Fase 1: Autenticación y Cuentas (feature/authentication) ] ────► ✅ 100% Completada en Android e iOS
[ Fase 2: Amistades y Bloqueos (feature/friendships) ] ──────────► ✅ Enlaces por username y solicitud manual en ambos
[ Fase 3: Caprichos, Feed, Cámara y Avisos (feature/caprices) ] ─► ✅ Amigos y General / Para ti en Android e iOS (Android suma «General», paginación 20 en 20 y optimización de arranque)
[ Fase 4: Perfil, Recuerdos y Estadísticas (feature/profile) ] ──► Perfil, bio, estadísticas y foto de perfil disponibles en ambas plataformas
[ Fase 5: Votaciones en Tiempo Real (feature/voting) ] ──────────► Guardado, escucha, resultados, recuerdos y PollState en ambos
```

---

## 🤖 3. Estado en Android (Adrián) y tareas de paridad

Android `851d2dc` (y posterior rama `feature/voting`) incluye las funciones descritas a continuación:
- **Fase 1 (`feature/authentication`):** Autenticación con Google y Firebase Auth, validación de `@username` único. Repositorio desacoplado con `Dispatchers.IO`.
- **Fase 2 (`feature/friendships`):** Sistema de amigos en tiempo real, búsqueda, solicitudes y bloqueos. Operaciones en `Dispatchers.IO`, listeners con `flowOn(Dispatchers.IO)` y borrado seguro con lotes `.chunked(450)`.
- **Fase 3 (`feature/caprices`):** Creación con cámara nativa (`FileProvider`), WebP/Base64, avisos locales propios y de amigos con la app abierta, deep-linking por `capriceId` y visor de fotos a pantalla completa en feed, poll y resultados, con zoom, arrastre y doble toque.
- **Fase 4 (`feature/profile`):** Perfil propio/visitante, bio en Firestore con `SetOptions.merge()` y parseo seguro, recuerdos y estadísticas. `DeleteAccountUseCase` propaga de forma estricta los fallos en cascada en cada etapa antes de eliminar Firebase Auth.
- **Fase 5 (`feature/voting`):**
  - Subcolección Firestore `caprices/{capriceId}/votes/{voterId}` con protección contra voto duplicado.
  - Patrón Estado (`PollState`: `Active`, `Voted`, `Author`, `Expired`) en el ciclo de vida del capricho.
  - Patrón Estrategia (`VerdictStrategy` con una `StandardVerdictStrategy` para mayoría, empate y cero votos).
  - Interacción táctil en `ActivePollScreen.kt` con barras animadas de porcentaje en tiempo real y recuento de votos reales.
  - Pantalla de veredicto final `ResultScreen.kt` vinculada al resultado real de la votación con avatar y título clicables hacia el perfil del autor en modo visitante.
  - Opciones del perfil visitante: Android conecta `removeFriend` y `blockUser` desde los tres puntos a una hoja inferior con confirmaciones en `44cf30a` / `1cf4bc1`. Al completar la acción vuelve atrás.
  - Robustez y prevención de crash en perfil: solución a `NullPointerException` en `verdictCache` (`ConcurrentHashMap`) ante recuerdos con 0 votos o empate mediante enum `CachedVerdict`.
  - Decisión final (`finalDecision`): selector en `ResultScreen` (bloqueado si `totalVotes == 0` para no confirmar sobre dudas sin votos), badge `Pendiente` en recuerdos cerrados, inicial correcta del autor en `ResultScreen` y aviso local a amigos visibles cuando se confirma la decisión.
  - Foto de perfil (`photoUrl`): subida desde galería o cámara en `ProfileScreen` comprimida localmente a WebP (`300 px`, `75%`) como data URI Base64 (0 €), opción de eliminarla y componente reutilizable `UserAvatar` en Perfil, Inicio y Añadir amigos.
  - Resultado de pruebas: Suite completa ejecutada en verde (`gradlew testDebugUnitTest`).

---

### Biografía Android: persistencia implementada y tareas de código pendientes

La persistencia se incorporó en `81a4e0a` y se complementó con seguridad defensiva en `feature/voting`. Ambos clientes utilizan el campo opcional `users/{uid}.bio`:

- [x] **Modelo y lectura:** `UserProfile.bio` con valor vacío por defecto y lectura de perfiles sin el campo.
- [x] **Caso de uso y escritura parcial:** `UpdateBioUseCase` y `updateBio` actualizan solo `bio`; el texto se recorta en Android y se actualiza la caché del perfil.
- [x] **Interfaz:** editor iniciado desde el perfil leído y visualización de la bio propia y de amigos. Ambos permiten guardar una cadena vacía para borrar la bio. Android recorta espacios exteriores; iOS conserva el texto introducido. Android muestra texto de presentación si falta bio; iOS oculta esa línea.
- [x] **Lectura defensiva:** comprobación segura ante `bio` no-String con `(userDoc.get("bio") as? String)?.trim().orEmpty()`.
- [x] **Otras escrituras del perfil:** `saveProfile` aplica `SetOptions.merge()`, preservando campos opcionales existentes.
- [x] **Errores y sesión del editor Android:** `ProfileViewModel` y `ProfileScreen` mantienen el diálogo abierto con progreso (`isSavingBio`), conservan el borrador y muestran `bioErrorMessage` si falla, y descartan respuestas tardías si cambia la sesión (`sessionGeneration`).
- [x] **Comprobación entre plataformas:** guardado y reapertura de la bio, refresco y lectura entre iOS y Android confirmados por el usuario.

Referencia: [Contrato de Firebase — Usuarios](../architecture/firebase-data-contract.md#usuarios) y [flujo de biografía iOS](../architecture/modules/users-and-profile.md#110-biografía-persistida-ios--7-de-noviembre-de-2026). Se utiliza la colección `users` existente.

### Tareas Pendientes en Android (Adrián)
- [x] **Icono de la app (`ic_launcher` / `ic_launcher_round`):** sustituido el icono predeterminado por el logotipo de Caprichómetro (`ic_launcher_background.xml` en `#0D0D0D` e `ic_launcher_foreground.xml` centrado), igualando el `AppIcon` añadido en iOS (`36b105a`).
- [x] **Editor de biografía en `ProfileScreen`:** el diálogo permanece abierto con progreso durante el guardado, conserva el borrador si falla y descarta respuestas tardías de otra cuenta mediante `sessionGeneration`.
- [x] **Optimización avanzada de carga y caché (Android):** implementados TTL de 60 s en caché de perfiles, pool de concurrencia de 4 peticiones (`Semaphore(4)`), filtrado en lote de bloqueos salientes, carga de Perfil en dos fases (veredictos en segundo plano) y `loadFriendsFeedIfNeeded()` en `CapriceViewModel`.
- [x] **Audiencia selectiva por capricho (`visibleToUserIds`):** selector modal en `CapriceScreen` con todos los amigos marcados por defecto y filtrado en feed, avisos y perfil visitante, compatible con documentos iOS sin el campo.
- [x] **Seguridad — Firebase App Check (`43d29e8`):** SDK integrado por variante (`debugImplementation` con `DebugAppCheckProviderFactory` y `PlayIntegrityAppCheckProviderFactory` en `release`), inicializado en `MainActivity` mediante `AppCheckInstaller`, app registrada en Firebase Console (TTL 1 h) y token de debug configurado.
- [x] **Decisión final del autor tras el cierre (`finalDecision` / `finalDecisionAt`):** selector A/B en `ResultScreen`, botón de rectificación de opinión final, etiqueta «Pendiente» en Recuerdos cerrados sin confirmar, distintivo ✅/❌ o sello verde en empates (`Icons.Filled.Verified`, alineado con iOS), y notificaciones locales a amigos visibles en vivo y al abrir la app (incluida renotificación al rectificar).
- [x] **Foto de perfil (`photoUrl`) sincronizada y caché invalidada (`9dcab80` + `db1d309`):** compresión WebP Base64 (`300 px`, `75%`), `UserAvatar` con respaldo a inicial ante errores en Perfil, Inicio, Votación activa, Resultados, Amigos (solicitudes, lista, búsqueda y tarjeta VIP), selector de audiencia y bloqueados; invalidación explícita de caché TTL 60 s mediante `ProfileCacheControl` al refrescar feed, abrir perfiles, abrir notificaciones o entrar en Amigos, más `currentUserProfile` en arranque en frío.
- [x] **Registro compatible con `allow read: if isSignedIn()` en `usernames` (`014395b`):** `RegisterUseCase` autentica primero en Firebase Auth antes de consultar `usernames/{username}` y revierte la cuenta (`deleteAccount()` / `signOut()`) si el username está ocupado o falla `saveProfile`.
- [x] **Selector de fecha de nacimiento en registro (`AuthScreen`):** corregido el tema oscuro completo del `DatePickerDialog` y `DatePicker` (incluida la conversión `ZoneOffset.UTC`, restricción de fechas futuras con `SelectableDates`, formato `dd/MM/yyyy` y ajuste de ancho para evitar recortes).
- [x] **Feed público opcional «Para ti» por cercanía (`feature/caprices`):** `NearbyCellGrid` interoperable (`0.05°`), `ACCESS_COARSE_LOCATION` bajo demanda, toggle optativo en `CapriceScreen`, pestañas `Amigos` | `Para ti` en `HomeScreen` con caché de 60 s, `FirestoreNearbyCapriceRepository` paginado de servidor sin corte de radio, zona aproximada por `Geocoder` y transacción de voto público para no amigos.

---

## 🍎 4. Estado de iOS, diferencias abiertas y plan Android para Para ti

Las tareas completadas permanecen marcadas aquí arriba. Las diferencias todavía abiertas se detallan al final; no se vuelven a marcar como pendientes las comprobaciones que Daniel ya confirmó.

### Tarea 0: 🔐 Registro bajo reglas `isSignedIn()` y diagnóstico de App Check (`PERMISSION_DENIED`)

> Las reglas privadas de Firestore exigen `allow read: if isSignedIn();` en `usernames/{username}`. El flujo iOS ya se alineó con Android `014395b`: crea primero la cuenta Auth, consulta y reserva el username después, y revierte la cuenta si Firestore falla.

- [x] **1. Autenticar primero antes de leer `usernames/{username}` en el registro por email/contraseña:**
  - Validar formato del `@username` localmente (`^[a-z0-9_]{3,20}$`).
  - Ejecutar **primero** el alta en Firebase Authentication (`createUser`) para que `request.auth != null` (`isSignedIn() == true`). *(El flujo de Google ya autentica antes de consultar `usernames`).*
  - Ya con sesión iniciada, comprobar `usernames/{username}` y guardar `users/{uid}` + `usernames/{username}` en transacción.
- [x] **2. Rollback obligatorio si el `@username` está ocupado o falla Firestore:**
  - Si `usernames/{username}` ya pertenece a otro usuario o falla la consulta/guardado (incluido `PERMISSION_DENIED`), eliminar inmediatamente la cuenta recién creada en Firebase Auth (`user.delete()`, con respaldo `signOut()`) antes de mostrar el error, evitando cuentas huérfanas sin documento en `users/{uid}`.
- [x] **3. Verificar App Check si `PERMISSION_DENIED` ocurre también con sesión ya iniciada:** Daniel confirma que App Check está configurado y verificado. Si el error reaparece, revisar el UID autenticado, la app Firebase asociada al `GOOGLE_APP_ID` y que el dispositivo de desarrollo use un token debug registrado; no debilitar reglas como primer paso.

### Tarea 1: ⚡ Optimización de consultas Firestore, concurrencia y caché de perfiles
- [x] Android e iOS filtran lecturas puntuales por `userId`, ordenan por fecha en memoria y aplican después el límite. No necesitan índice compuesto para ese camino; descargan todos los caprichos del propietario. Se conservan las consultas de los listeners.
- [x] `GetFriendsCapricesUseCase` iOS usa `withThrowingTaskGroup`, hasta cuatro peticiones, orden/límite global y cancelación. La recuperación de avisos en `FriendCapriceNotificationsViewModel` ya consultaba amigos concurrentemente; no se duplica.
- [x] `CachedUserProfileRepository` conectado en la composición del feed: caché por UID, 60 segundos, aislamiento por cuenta e invalidación/actualización tras escrituras. No cachea ausencias/errores ni sustituye bloqueos/amistades.
- [x] `CapriceFeedViewModel.loadIfNeeded` reutiliza cargas correctas por cuenta/amigos, incluso vacías; `.task(id:)` reacciona a cambios y `load()` conserva refresco manual/reintento. Se mantiene la instancia en `LoggedInView` y el diseño existente.
- [x] 19 tests permanentes de estas mejoras, target iOS compilado con `build-for-testing` (SDK 27.2) y 69 XCTest totales verificados en macOS sobre los mismos fuentes. Sin simulador ni Firebase real; no se atribuyen mediciones de rendimiento ni lecturas reales a estos tests.

### Tarea 2: 👤 Pantalla de Perfil e Historial de Recuerdos (`ProfileView` + `ProfileViewModel`)
- [x] Añadir la tercera pestaña **Perfil** en `LoggedInView` y cargar el `UserProfile` propio por UID mediante `GetUserProfileUseCase`, con avatar de inicial y `@username` (`75d8a0a`).
- [x] Cargar los últimos 50 caprichos propios mediante `GetCapricesUseCase`, con progreso y error independientes del perfil (`7a9d1f4`).
- [x] Implementar la **Cuadrícula de Recuerdos (3 columnas)** con foto opcional recortada o fondo temático, pregunta, estado Activa/Cerrada y apertura del detalle existente. Los distintivos de veredicto ya reutilizan los votos de Estadísticas, sin consultas adicionales por tarjeta.
- [x] Ajustar exclusivamente el perfil iOS al aspecto Android: colores, avatar, márgenes, nombre, selector y degradados de recuerdos. Los distintivos de veredicto de recuerdos ya están incorporados; estadísticas se incorpora en Tarea 3; no se muestran porcentajes ficticios.
- [x] Reutilizar la lista compartida de amigos aceptados/no bloqueados para abrir el modo visitante, sin otra escucha. La ruta se retira si desaparece la amistad.
- [x] Abrir el **Perfil de un amigo** desde su fila, «Ver perfil» en el menú o `@nickname` del feed/detalle (también abierto desde un aviso), con diseño Android, flecha de vuelta y controles privados ocultos. Su ViewModel y sus recuerdos son independientes del perfil propio; los detalles identifican al autor. Guardado en `2839f81`; validado por el usuario.
- [x] Mostrar carga inicial, error diferenciado por perfil ausente, reintento y actualización manual; descartar respuestas canceladas, antiguas o de otra cuenta.
- [x] Añadir el menú de «Eliminar amigo» y «Bloquear usuario» en la cabecera de `FriendProfileView`, con hoja oscura y confirmaciones como Android `057fad1`. Reutiliza el ViewModel compartido y los casos existentes; añade progreso, errores/reintento, control de duplicados/cancelación/sesión y vuelta atrás tras éxito. El buscador actualiza su estado tras cada acción.
- [x] Confirmaciones, cancelaciones, navegación desde Amigos/feed/detalle y operaciones reales comprobadas por el usuario.

### Tarea 3: 📊 Pestaña de Estadísticas (`DecisionDonutChart` y Categorías)
- [x] Selector funcional Recuerdos/Estadísticas, dona de 92 puntos y tarjeta de cuatro categorías con el diseño Android, también en perfiles de amigos.
- [x] Categorías calculadas sobre los caprichos cargados del perfil (hasta 50), sin consultas nuevas para contarlos.
- [x] `GetProfileStatisticsUseCase` lee los votos de dudas cerradas en paralelo a través de `VoteRepository.getVotes` y `FirestoreVoteRepository`, sin escrituras ni listeners. Reutiliza el resultado para los mismos ID y admite refresco/reintento.
- [x] «Hice caso» se define como victorias de answer1 / todas las dudas cerradas, igual que el cálculo Android; no registra si el usuario siguió una decisión. La tarjeta lo explica y muestra X de Y coherente con el porcentaje. Sin dudas cerradas, `—`; errores reales con reintento.
- [x] Caché del resumen, control de sesión/propietario, cancelación y versiones para descartar resultados antiguos.
- [x] Cargar «Hice caso» al entrar al perfil propio o de un amigo, tras leer el perfil y sus recuerdos. Abrir Estadísticas reutiliza la consulta en marcha o su resultado, sin otra lectura por cambiar de pestaña. Con dudas cerradas sin votos da `0 %`; sin dudas cerradas muestra `—`. Los votos Android existentes cuentan y los errores no se convierten en cero. Compilación con SDK 27.2 y 42 comprobaciones locales verificadas el 8 de noviembre de 2026.
- [x] Diseño, navegación y lectura de votos Android en iPhone comprobados por el usuario.

Los distintivos de veredicto en recuerdos, la emisión de votos y la pantalla de resultados están implementados en `feature/voting`, con comprobaciones locales y validación manual confirmada por el usuario. «Ver todas» continúa como texto visual, igual que Android.

### Tarea 4: 🏁 Pantalla de Veredicto / Resultados (`ResultView`)
- [x] `ResultView` con pregunta, foto opcional, barras/cantidades, trofeo al ganador y mensajes propios de empate o ausencia de votos. `CalculateVerdictUseCase`/`StandardVerdictStrategy` reutilizan los votos confirmados del poll; no persisten campos ni abren otro listener.
- [x] Cabecera con inicial del autor y título/avatar clicables hacia `FriendProfileView` si sigue siendo un amigo accesible.
- [x] Abrir resultados unos 1,2 segundos después del cierre, como Android, y directamente si el capricho ya está cerrado. Segundo plano cancela la espera; al volver comprueba el plazo original.
- [x] Flecha y botón de vuelta: desde Crear limpia la ruta y selecciona Inicio; desde feed/recuerdos/avisos vuelve al origen. La cabecera del resultado no se duplica con la barra nativa.
- [x] Diseño de resultados, cierre y reapertura desde cada origen, regreso, foto y perfil comprobados por el usuario.

### Tarea 5: ⚙️ Hoja de Ajustes, Desbloqueo de Usuarios y Borrado de Cuenta
- [x] Hoja inferior oscura con diseño Android: **Amigos** (con contador), **Notificaciones**, **Privacidad** y **Cerrar sesión** en rojo.
- [x] Amigos reutiliza la pantalla y la instancia compartida de amistades; Cerrar sesión conserva el flujo y el manejo de errores existentes.
- [x] Notificaciones abre los ajustes del sistema mediante `UIApplication.openNotificationSettingsURLString`.
- [x] **Privacidad — Usuarios bloqueados:** `GetBlockedUsersUseCase` lista los perfiles bloqueados por la sesión actual y `UnblockUserUseCase` borra únicamente su documento dirigido. Conserva el bloqueo inverso y no recrea la amistad. La lista tiene carga, vacío, error/reintento y progreso de desbloqueo.
- [x] **Editar perfil** (bio en Firestore): diálogo oscuro, borrador, progreso/error y acceso desde ajustes o `+`. `UpdateUserBiographyUseCase` actualiza solo `users/{uid}.bio` del usuario actual. Los perfiles propios y de amigos muestran el campo opcional tras leer/actualizar; Android ya usa el mismo campo, con las diferencias del editor indicadas en el apartado 3.
- [x] **Privacidad — Eliminar cuenta (`DeleteAccountUseCase`):** Confirmación y reautenticación por contraseña/Google antes de limpiar caprichos propios con sus votos, bloqueos salientes, `friendships`, reservas de `usernames`, `users/{uid}` y finalmente Firebase Auth. Indica los fallos parciales y permite reintentar.
- [x] Ampliar el borrado iOS a caprichos propios y todos sus votos y a los bloqueos salientes. Consulta servidor, repite lotes de 450 y propaga los errores antes de Auth. Cada capricho permanece hasta limpiar sus votos y luego se borra individualmente, permitiendo reintentos sin agrupar padres con fotos grandes. No reutiliza el límite de 50 de los recuerdos.
- [x] Limpieza en cascada en Firebase completamente alineada y con paridad total en ambas plataformas tras la actualización de Android `feature/voting`.

La hoja y el desbloqueo están en `b001eec`. La eliminación de cuenta compila con SDK 27.2; 60 comprobaciones temporales cubren ajustes/desbloqueo y borrado sin Firebase real. El usuario confirma la validación manual de la confirmación, reautenticación y borrado completo. El borrado está guardado en `eab0293`; no cambia el esquema compartido ni las reglas. La persistencia de bio compila con SDK 27.2 y supera 27 comprobaciones temporales de lógica con repositorios ficticios, sin Firebase real. Implementado en `a8aace0`. No cambia reglas; el campo opcional se documenta en el contrato.

### Tarea 6: 🤝 Invitaciones por username y solicitud manual
- [x] Hoja nativa con username real y enlace HTTPS, enviado como un único texto para mensajería.
- [x] Reutilizar la página GitHub Pages de Android: abre `caprichometro://invite/{username}`, búsqueda automática en Amigos y retención hasta iniciar sesión. Retirar la página/configuración Hosting del repo iOS.
- [x] Solicitud `pending` enviada manualmente; aceptación/rechazo mediante los casos existentes, como Android `3b9e723`.
- [x] Retirar tokens, uso único, amistad automática y sus dependencias; cerrar la colección anterior sin borrar datos.
- [x] 95 XCTest superados en macOS, target real compilado y comprobaciones de reglas/web.
- La tarjeta VIP y la extracción al pegar texto existen en Android y todavía no en iOS; se reflejan como diferencia de interfaz al final de la matriz.

### Tarea 7: 🏛️ Patrones de Diseño en Dominio (`Chain of Responsibility` + `Builder` + `State` + `Strategy`)
- [x] Cadena `Validator`/`BaseValidator` en `Domain/Validation`: pregunta no vacía → mínimo seis caracteres → opciones no vacías → diferentes. `CapriceDraft` normaliza texto; formulario y Builder reutilizan las reglas sin restricciones nuevas.
- [x] `Caprice.Builder` en la ruta de `SaveCapriceUseCase`, conservando la firma del caso de uso, ID automático de Firestore, foto y timestamp original. Inicializador ordinario disponible para lectores/fixtures.
- [x] 15 tests permanentes nuevos; 84 XCTest totales superados en macOS con los mismos fuentes puros y tests. App/target de tests compilados con `build-for-testing`, SDK 27.2, sin simulador/Canvas ni Firebase real.
- [x] Incorporar `PollState` con activa, votada, autor y cerrada, resuelto en el ViewModel y consumido por el poll/resultados. Mantiene la distinción entre carga y datos confirmados; no añade temporizadores o listeners.
- [x] `VerdictStrategy` con una implementación estándar y `CalculateVerdictUseCase`, siguiendo el código real Android. Los textos del veredicto permanecen en la vista iOS. Véase [votaciones, apartado 7](../architecture/modules/voting.md).

### Tarea 8: 🗳️ Votaciones en Tiempo Real en Firestore (`feature/voting`)
- [x] Ampliar `VoteRepository`/`FirestoreVoteRepository` para emitir y recuperar el voto propio en `caprices/{capriceId}/votes/{voterId}`, conservando `option: 1 | 2`, `voterId` y `timestamp` numérico en ms.
- [x] Conectar A/B en `ActivePollView` con `ActivePollViewModel` y `CastVoteUseCase`. Recupera el voto al reabrir, marca la opción, impide repetidos/autor/expirados y muestra progreso/error/reintento.
- [x] Guardado iOS mediante transacción, conservando un voto previo y comprobando capricho, amistad aceptada y bloqueos antes de crear. Compatible en datos con Android `057fad1`, cuyo adaptador usa `set`; no se cambian reglas.
- [x] Guardado/restauración, permisos, plazo y concurrencia entre cuentas iOS/Android comprobados por el usuario.
- [x] Escuchar votos en tiempo real mediante `ObserveVotesUseCase`/`AsyncThrowingStream` y mostrar recuentos y barras como Android. Porcentajes para autor, votantes y cerrados; total visible antes de votar. Tarjetas con borde interior y margen lateral para evitar recortes del `Form`. La primera lista debe estar confirmada por servidor. Tarea cancelable por sesión/acceso/segundo plano y reintento sin duplicar listeners.
- [x] Actualización en vivo entre iOS/Android, permisos, confirmación de votos y animaciones comprobados por el usuario.
- [x] Integrar resultados con el flujo de votos y el cálculo de veredicto (Tarea 4), esperando el primer snapshot confirmado y conservando datos previos ante errores.
- [x] Integrar los distintivos de veredicto de Recuerdos propios y de amigos. `ProfileDecisionStatistics.verdicts` conserva el resultado por ID; `GetProfileStatisticsUseCase` reutiliza las consultas existentes y `CalculateVerdictUseCase`. Reloj activo, check verde para primera opción, cruz roja para segunda; empate/cero votos sin marca.
- [x] Compartir reloj y tareas de carga/reintento en `ProfileView`, fuera del selector Recuerdos/Estadísticas. Caché por ID cerrados, carga/error/reintento en Recuerdos y sin listeners por tarjeta. Un cambio de pestaña no repite las consultas.
- [x] Indicadores de Recuerdos con/sin foto, cierre, cambio de pestañas y apertura de resultados comprobados por el usuario.

- [x] Incorporar al target `CaprichometroTests` las suites permanentes de voting: 18 tests de casos de uso/cálculo y 15 del ViewModel, con los siete escenarios Android y regresiones de estados/observación/cierre/sesión. Target iOS compilado con `build-for-testing`; 50 XCTest ejecutados con éxito sobre los mismos fuentes en macOS, sin Firebase ni arranque de simulador.

### Tarea 9: 👥 Audiencia selectiva de caprichos
- [x] Selector de amigos aceptados al crear; todos seleccionados por defecto. Las escrituras explícitas incluyen el UID del autor y los UID seleccionados en `visibleToUserIds`.
- [x] Filtrado de cliente en ambas plataformas para feed, avisos, detalle, perfil visitante y votos; los documentos antiguos sin lista conservan el comportamiento anterior.
El selector y el filtrado de `visibleToUserIds` están implementados en ambos clientes. El filtro del cliente no es una frontera de seguridad de Firestore; el endurecimiento de reglas sigue abierto en el apartado final.

### Tarea 10: 🛡️ Seguridad — Firebase App Check en iOS (completada según confirmación de Daniel)

> **Estado confirmado por Daniel el 14 de noviembre de 2026:** configuración de producción, token de depuración, verificación de solicitudes y *Enforce* están completados. No se guardan tokens ni secretos en este repositorio. Si se cambia esta configuración en el futuro, verificar que ambos clientes envían solicitudes válidas antes de modificar *Enforce*.

- [x] **Integración iOS (`902a086`):** `FirebaseAppCheck` está enlazado y se configura antes de `FirebaseApp.configure()`. `DEBUG` usa `AppCheckDebugProviderFactory`; Release usa `CaprichometroAppCheckProviderFactory` con `AppAttestProvider` desde iOS 14 y respaldo `DeviceCheckProvider`.
- [x] **Configuración de producción:** Daniel confirma que completó la capacidad/entitlement App Attest y el registro correcto de la app iOS en Firebase.
- [x] **Token de debug:** Daniel confirma que el token del simulador está registrado en Firebase Console; el secreto no se guarda en Git.
- [x] **Tráfico y enforcement:** Daniel confirma que verificó las solicitudes y completó la configuración de *Enforce*.

### Tarea 11: 🎯 Decisión final del autor tras el cierre (`finalDecision`)
- [x] **Contrato documentado (`firebase-data-contract.md`):** campos opcionales `finalDecision` (`1` o `2`) y `finalDecisionAt` (ms) en `caprices/{documentID}`.
- [x] **Android e iOS:** selector A/B en resultados cuando el capricho haya cerrado y tenga al menos 1 voto; recuerdos cerrados con «Pendiente» o distintivo ✅/❌ según si el autor siguió al ganador; aviso local a amigos visibles en vivo y recuperación del último aviso pendiente por amigo al volver a abrir. iOS usa `ConfirmFinalDecisionUseCase`, escucha cambios `MODIFIED` por UID y guarda el historial local por cuenta. Compilación iOS para destino genérico de dispositivo (SDK 27.2); no se ejecutaron tests.

### Tarea 12: 🖼️ Foto de perfil del usuario (`photoUrl`)
- [x] **Contrato:** campo opcional `photoUrl` en `users/{uid}`; ausencia equivale a `""`.
- [x] **iOS — edición y datos:** selección desde cámara o galería, compresión local a WebP Base64 (300 px, calidad 75), actualización parcial de `users/{uid}.photoUrl` y eliminación guardando `""`.
- [x] **iOS — avatares disponibles:** perfil propio/visitante, feed, votación activa, ResultView (`feature/voting`), detalle abierto desde aviso, Amigos, solicitudes, opciones de amistad, bloqueados y selector de audiencia (`feature/caprices`); usa la inicial como respaldo.
- [x] **iOS — actualización en vivo:** `UserAvatarStore` mantiene una escucha Firestore compartida por UID mientras haya instancias visibles y la libera al desaparecer el último suscriptor; todas esas instancias reaccionan a cambios de `photoUrl`.

### Tarea 13: 📍 Feed público opcional «Para ti» por cercanía — iOS completado
- [x] iOS ofrece Amigos/Para ti en Inicio. Amigos conserva su feed y Para ti carga publicaciones públicas desde cualquier distancia, sin radio máximo.
- [x] Crear tiene una opción explícita «Mostrar también en Para ti». Al activarla solicita ubicación «Al usar la app»; escribe `nearbyCell` aproximada de 0,05° y no guarda las coordenadas del dispositivo.
- [x] iOS consulta desde Firestore todas las publicaciones con `nearbyCell` no vacío en páginas de 20; ordena en memoria por distancia aproximada ascendente, fecha descendente e ID estable. La lista se conserva 60 segundos y se puede actualizar manualmente.
- [x] La tarjeta indica distancia aproximada; el detalle obtiene una ciudad/zona del centro de la celda. Usuarios autenticados no amigos pueden votar en publicaciones públicas mientras estén abiertas, manteniendo las restricciones de autor y bloqueos.
- [x] Daniel confirma que Para ti carga publicaciones. El contrato y la consulta se describen en [Firebase](../architecture/firebase-data-contract.md) y [Caprichos](../architecture/modules/caprices.md).

## 🟡 Pendientes reales — todos al final

### 1. Verificar e implementar Para ti en el repositorio Android

El estado Android se deja **por verificar**, no como ausente: hay que revisar la rama actual del repositorio Android separado antes de duplicar trabajo. Si ya existe la función, comparar contrato, ubicación, orden y votación con este plan y actualizar solo las diferencias.

Mantener el alcance acordado: usar `feature/caprices` dentro de las cinco ramas existentes; Kotlin/Compose, nombres de código en inglés y arquitectura hexagonal; no reorganizar otras capas, modificar iOS, añadir un backend/Cloud Function ni tocar `android.md` desde esta tarea de documentación. Reutilizar la composición y servicios existentes siempre que encajen.

1. [x] **Dominio y contrato:** añadir `nearbyCell: String?` al modelo `Caprice`, ausente/null en documentos antiguos. Mantener el nombre persistido exacto. Añadir puertos de dominio para ubicación aproximada y caprichos descubribles, más `GetNearbyCapricesUseCase`; el dominio no importa Android ni Firebase.
2. [x] **Celda interoperable:** implementar un único `NearbyCellGrid` compatible con iOS: formato `v1_<latitudeIndex>_<longitudeIndex>`, tamaño `0.05°`, índice de latitud `min(3599, floor((latitude + 90) / 0.05))` e índice de longitud `floor((longitude + 180) / 0.05)` normalizado módulo 7200 al rango `0..<7200`. Calcular distancias con el centro de la celda y Haversine; no guardar latitud/longitud exactas.
3. [x] **Permiso y adaptador de ubicación:** implementar el puerto en Infrastructure con el proveedor de ubicación ya utilizado por el proyecto. Declarar y pedir solo `ACCESS_COARSE_LOCATION` al activar la opción de publicación o abrir Para ti; no pedir ubicación al arrancar, no solicitar permiso preciso ni usar seguimiento en segundo plano y tratar denegación/servicios desactivados como estados visibles con reintento.
4. [x] **Publicación optativa:** añadir en `CapriceScreen` una opción apagada por defecto. Activarla solicita ubicación y prepara `nearbyCell`; apagarla guarda el capricho sin ese campo. Explicar en el texto que activar Para ti publica la tarjeta para usuarios autenticados de la app desde cualquier distancia. No cambiar el comportamiento de `visibleToUserIds`: ese campo sigue controlando qué amigos ven la publicación en Amigos, pero no limita Para ti cuando existe `nearbyCell`.
5. [x] **Adaptador Firestore paginado:** añadir `FirestoreNearbyCapriceRepository` sin cambiar el lector del feed de amigos. Consultar `caprices` con `whereNotEqualTo("nearbyCell", "")`, `orderBy("nearbyCell")` y `limit(20)`; continuar con `startAfter(lastDocument)` hasta agotar páginas. Descartar documentos mal formados individualmente y propagar errores reales de permiso/red al ViewModel. No aplicar corte de 10 km ni otro radio máximo.
6. [x] **Caso de uso y orden:** `GetNearbyCapricesUseCase` obtiene la ubicación actual y las publicaciones, excluye las propias, calcula distancia al centro de cada celda y ordena por distancia ascendente; si empatan, `timestamp` descendente y después ID. Resolver cada perfil de autor una sola vez por UID con el cargador/caché existente; no habilitar perfiles de desconocidos desde estas tarjetas.
7. [x] **Inicio y estado de pantalla:** integrar Amigos/General (antes «Para ti») en `HomeScreen`, manteniendo consulta, errores, lista y carga de Amigos separados, paginación inicial de 20 en 20 con barra «Cargar más». Cargar General al seleccionar esa pestaña, reutilizar resultados durante 60 segundos, conservar actualización manual y mostrar carga, vacío, permiso denegado, error/reintento. Las tarjetas muestran icono de pin y distancia aproximada en fila dedicada, nunca coordenadas.
8. [x] **Detalle y voto público:** en `ActivePollScreen` mostrar ciudad/zona aproximada obtenida a partir del centro de `nearbyCell`, sin mostrar coordenadas (`GENERAL · ...`). Permitir voto de usuario autenticado no amigo únicamente cuando el capricho tenga `nearbyCell`; conservar voto único, autor sin voto, límite de cinco minutos y bloqueos en ambos sentidos.
9. [ ] **Reglas de Firebase:** revisar las reglas actuales antes de tocarlas. Para que funcione el feed global deben permitir la consulta de publicaciones optativas y los votos previstos; si hay que cambiarlas, hacerlo de forma acotada sin abrir colecciones o escrituras ajenas. El cliente no protege los datos de una consulta directa. *(Nota Android 15 nov: la lectura paginada de «General» desde Firestore ya funciona en emulador sin `PERMISSION_DENIED`; queda confirmar en Firebase Console que la escritura de votos por no amigos sobre `nearbyCell` esté habilitada sin abrir caprichos privados.)*
10. [ ] **Cerrar y documentar:** código, tests unitarios (**117 JUnit5 en verde** incluyendo paginación, listener único y suites de General), guía Android y comprobación manual en emulador completados (toggle optativo en General, permiso aproximado/denegación, lectura real Firestore, orden por distancia, zona aproximada por `Geocoder`, barra `"Cargar 19 más"` y métricas `FeedPerf`). Pendiente validar en vivo un voto de usuario no amigo sobre una encuesta pública activa (< 5 min) entre dos cuentas y confirmación final cruzada Android/iOS.

**Criterio compartido:** una publicación con `nearbyCell` es una publicación pública voluntaria que puede aparecer a cualquier distancia; `visibleToUserIds` no la hace privada. Las coordenadas exactas nunca se persisten. Esta feature no requiere backend propio, Cloud Functions, notificaciones remotas ni nuevas colecciones. El coste de Para ti aumenta con el total de publicaciones públicas porque hay que recorrer las páginas para ordenar globalmente.

### 2. Seguridad de la audiencia selectiva en Firestore
- [ ] `visibleToUserIds` hoy filtra en cliente; diseñar y comprobar reglas/consultas de Android e iOS antes de describir esa audiencia como confidencial. Mantener la lectura pública explícita para los caprichos con `nearbyCell`. Véase el [contrato de Firebase](../architecture/firebase-data-contract.md#amistades-y-caprichos).

### 3. Diferencia iOS: Pase de Círculo Privado
- [ ] Implementar en iOS la tarjeta VIP y la extracción de username al pegar texto, disponibles en Android. La hoja nativa de compartir y el enlace HTTPS ya funcionan.

### 4. Optimización opcional de carga iOS
- [ ] Valorar el filtrado por lotes de bloqueos propios en iOS. TTL de 60 segundos, concurrencia de cuatro peticiones y reutilización de feed ya están implementados; esta mejora no bloquea la paridad funcional.

### 5. Decisiones pendientes de producto y mejoras futuras (Android e iOS)
- [ ] **Persistencia de fecha de nacimiento (`birthday`) en registro:** actualmente el selector de fecha aparece en el registro de Android e iOS, pero el valor no se persiste en `users/{uid}` ni en `UserProfile`. Decidir si se guarda en Firestore (actualizando el contrato) o se retira del formulario.
- [ ] **Acción de «Ver todas» en Perfil > Estadísticas > Mis categorías:** actualmente es un texto visual estático en Android e iOS; queda pendiente definir e implementar la vista o filtro asociado.
- [ ] **Notificaciones push remotas con la app cerrada (FCM / Cloud Functions):** los avisos entre amigos dependen hoy de listeners con la app abierta y recuperación al volver a abrirla; valorar FCM / Cloud Functions si se quieren alertas push en segundo plano o con la app cerrada.

### 6. Diferencias nuevas introducidas en Android pendientes de replicar en iOS (paridad total)
- [ ] **Renombrar la pestaña y textos «Para ti» → «General» en iOS:** Android ya usa **General** en Inicio, Crear (`Mostrar también en General` / `Publicar en General`), detalle (`GENERAL · ...`) y errores de ubicación manteniendo `nearbyCell` sin cambios; falta aplicar el mismo cambio de nomenclatura en las vistas/ViewModels de iOS (`CapriceFeedView`, `CreateCapriceView`, detalle).
- [ ] **Paginación incremental de 20 en 20 con barra inferior en iOS (`Amigos` y `General`):** Android carga hasta `200` ítems en Amigos y todos los públicos en General, muestra inicialmente los **20 más recientes/cercanos** y añade la barra inferior **«Mostrando X de Y caprichos» + «Cargar N más»** para avanzar de 20 en 20 en memoria; iOS sigue mostrando un máximo fijo de 20 en Amigos y lista plana sin barra de avance en Para ti.
- [ ] **Carga progresiva *cache-first* con 5 primeros ítems instantáneos y revelado/hidratación de 5 en 5 hasta 20 por página en iOS:** Android muestra al instante hasta `5` ítems de la caché local de Firestore (`Source.CACHE`, o `5` en frío), escalona de `5` en `5` los hasta `20` de cada página con `LinearProgressIndicator` no bloqueante y pospone la resolución de perfiles de páginas posteriores a `observeNextPage` al pulsar «Cargar N más»; iOS sigue esperando a completar la carga o paginación antes de renderizar la lista final.
- [ ] **Distancia aproximada en `Amigos` (`locationCell` sin abrir visibilidad pública) en iOS:** Android muestra también `📍 En tu zona` / `📍 Aprox. X km` en el feed de **Amigos** reutilizando `nearbyCell` o adjuntando `locationCell` (`0.05°`) al crear caprichos privados cuando el permiso ya está concedido (sin pedir permiso al arrancar `Amigos` ni hacerlo visible en `General`); iOS solo muestra distancia en «Para ti».
- [ ] **División de `Amigos` y `General` en dos secciones por radio de 50 km en iOS:** Android divide ambos feeds en un primer bloque `< 50 km` (y dudas heredadas sin celda en `Amigos`) arriba **sin cabecera ni texto alguno** y un segundo bloque `> 50 km` debajo bajo la cabecera **«Caprichos más lejanos > 50 km»** cuando existan ítems lejanos.
- [ ] **Optimización de arranque frío, caché y listener unificado equivalente en iOS:** Android ya implementa compuerta escalonada en el arranque priorizando el feed de Inicio, listener único por amigo para altas + decisiones, caché de caprichos/bloqueos con `Mutex` single-flight y sonda paralela + caché de ubicación aproximada de 10 minutos; valorar adoptar las partes aplicables en iOS para igualar la velocidad de apertura.
