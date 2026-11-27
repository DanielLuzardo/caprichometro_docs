# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

> **Actualización del 26 de noviembre de 2026 — Paridad de Inicio (cabecera limpia iOS, Pull-to-Refresh, avatar activo y comentarios), paginación por cursor en General y `refreshFinalDecision` en Android (`feature/caprices` y `develop`):**
> - **Paridad de UI en Inicio (`HomeScreen`, `HomeFeedComponents`, `MainActivity`):** cabecera unificada con iOS (`OwnHomeAvatarButton` a la izquierda con anillo de cuenta atrás en lima y pulsación larga a perfil, **`Caprichómetro`** centrado y `HomeFriendsHeaderButton` con badge rojo de solicitudes pendientes a la derecha) más gesto *pull-to-refresh* (`PullToRefreshBox`) en Amigos y General. Añadidos `FeedCommentPreviewButton` en cada tarjeta y `FeedCommentsPreviewSheet` con comentarios de muestra localizados ES/EN y borrador local sin persistencia ni consultas Firestore.
> - **Paginación por cursor bajo demanda en General (`CursorPagedNearbyCapriceRepository`):** `FirestoreNearbyCapriceRepository` solicita primero hasta 50 docs en caché, 5 cercanos y 5 globales iniciales en servidor (`streamFirstDiscoverableCapricePage`) y avanza páginas de 20 por cursor Firestore (`loadNextDiscoverableCapricePage`) únicamente al pedir más, igualando la lectura progresiva de iOS.
> - **Refresco de decisión final y voto pendiente en `ON_RESUME`:** `ActivePollViewModel.refreshFinalDecision()` consulta `CapriceDetailsRepository` al abrir `ResultScreen`; `MainActivity` refresca conectividad en `ON_RESUME` y dispara `retryPendingVoteIfAny()` al volver con red mientras la encuesta sigue abierta.
> - **Capacidades en las que Android está por delante de iOS (pendientes en iOS):** secciones `< 50 km` / `> 50 km` en Amigos, tarjeta VIP y extracción al pegar en Invitaciones, rectificación de voto abierto antes de los 5 minutos (`allowChange`) y selector de idioma en caliente (`ES / EN / Sistema`) con localización completa.

> **Actualización del 25 de noviembre de 2026 — Endurecimiento tras auditoría Red-Team en Android (`feature/caprices` y `develop`):**
> - **Memoria, escala y concurrencia:** `ImageCompressor` usa `decoder.setTargetSize(...)` en Android 9+, `||` en `inSampleSize`, `try/finally` de bitmaps y bucle de calidad para garantizar `< 550 KB` WebP (`< 1 MiB` Firestore); `CapriceViewModel` corrige `controller === friendsController` y añade generación sincronizada en `PagedFeedController`; `GetFriendsCapricesUseCase` pasa `totalLimit` al lote `BatchCapriceRepository` y hace *fail-closed* ante fallo en `isBlocked`; `ObserveFriendCapricesUseCase` aísla errores por listener de amigo; `NotifyFriendCapriceUseCase` y `ActivePollViewModel` limitan concurrencia con `Semaphore`; `FirestoreNearbyCapriceRepository` y `FirestoreVoteRepository` aplican timeouts y límite de `500` votos; `NetworkConnectivityMonitor` verifica `NET_CAPABILITY_VALIDATED` en `onAvailable`; `Geocoder` pre-API 33 usa `withTimeoutOrNull`; `MainActivity` + `PollExpiredReceiver` cancelan notificaciones/alarmas antes de desmontar sesión, limpian `votesJob` al salir y evitan bucles en `/invite`.
> - **Seguridad, i18n, UI y tests:** `ImageModelHelper` y `UpdateProfilePhotoUseCase` restringen URLs externas en Coil; `Caprice.Builder` valida límites (`200`/`60` chars y precio `0..1_000_000`); `CalculateVerdictUseCase` y `ProfileViewModel` deduplican votos por `voterId` (y `ProfileViewModel` acota `capriceImages` a `54` entradas); `AndroidManifest` fija `allowBackup="false"` y mueve `<profileable>` a `src/benchmark/`; `proguard-rules.pro` limpia `Log.v/d/i` en `release`; eliminado `FirebaseAuthManager`; localizado `CapriceLocationPill` (`formatLocalizedDistanceMeters`), `ResultScreen` (`displayedCaprice`), `HomeScreen` (General) y `GeneralAuthorProfileSheet`; `CapriceUiSmokeTest` añade `GrantPermissionRule(ACCESS_COARSE_LOCATION)`.

> **Actualización del 25 de noviembre de 2026 — carga progresiva de General y escucha unificada de notificaciones en iOS (`feature/caprices`):**
> - **General:** la caché local emite hasta 50 publicaciones de las 25 celdas cercanas; la primera respuesta de servidor contiene hasta 5 publicaciones de esas celdas y la primera página global de 5. iOS conserva un cursor Firestore y carga páginas globales de 20 cuando el usuario se acerca a los últimos cinco elementos visibles; no impone radio máximo. Los autores se resuelven solo al revelar sus publicaciones en lotes de cinco. El orden por distancia/fecha/ID es exacto entre los candidatos ya descargados; para conocer el orden del conjunto completo hay que recorrer todas las páginas. Eso reduce lecturas iniciales si el usuario se detiene antes, pero una lectura completa puede acabar consultando toda la colección.
> - **Avisos en vivo:** iOS agrupa alta de capricho y decisión final en un listener por amigo, igual que el flujo descrito para Android. La consulta iOS no lleva `limit(10)` porque debe detectar una decisión final de una publicación antigua; Android conserva ese límite para novedades. El historial y la recuperación al volver siguen separados y evitan duplicados.
> - **Estadísticas:** «Ver todas» abre una hoja con filtros Todas/Compras/Planes/Ropa/Otros y lista los caprichos ya cargados (hasta 50); cada fila abre su votación o veredicto.
> - **Voto sin conexión:** si falla el envío, iOS conserva la opción pendiente, ofrece reintento manual y vuelve a enviarla al recuperar conexión o volver a primer plano, solo mientras la votación siga abierta. La transacción existente mantiene la escritura idempotente; no hay cola persistente ni cambios en Firestore.
> - **Arranque y ubicación:** los avisos de amigos esperan el primer resultado utilizable de Amigos (lote, lista vacía o error). Amigos, General, creación y detalle comparten `CoreLocationLocationRepository`; solicitudes simultáneas reutilizan una tarea y la caché de ubicación de diez minutos.
> - No se modificaron Android, `common.md` ni `android.md`. Pasó el parseo sintáctico de Swift y `git diff --check`; el build no pudo resolver dependencias desde GitHub en este entorno y no se ejecutaron tests.

> **Actualización del 25 de noviembre de 2026 — paridad de caprichos en iOS (`feature/caprices`, commits locales `95595bb`, `b607e02`, `9bf45ca`, `658ff0f`):**
> - **Audiencia Amigos/General:** se añade `Caprice.isVisibleInFriendsFeed(to:)`. Feed de Amigos, notificaciones, acceso desde avisos y recuerdos de perfil visitante respetan `visibleToUserIds` aunque la publicación también tenga `nearbyCell`. General continúa siendo público por `nearbyCell`. No se han cambiado reglas; es un filtro de cliente.
> - **Feed de Amigos:** las consultas se agrupan por hasta 30 UID con `whereField("userId", in:)` y `order(by: "timestamp", descending: true)`, usando el índice `(userId ASC, timestamp DESC)` ya descrito para Android. Se conservan 100 caprichos por autor, 200 totales, caché `.cache`/`.server`, actualizaciones parciales y TTL de 30 s. No se ha medido latencia iOS; la consulta agrupada descarga los documentos de los autores del lote antes de limitar localmente.
> - **General:** consulta primero las 25 celdas de una cuadrícula 5×5 para adelantar hasta 5 documentos cercanos y obtiene una primera página global de 5; carga páginas globales de 20 al avanzar por el feed. No hay radio máximo. Si falla la consulta de celdas, usa la consulta global. La lectura inicial es progresiva, pero recorrer el feed entero puede terminar leyendo toda la colección.
> - **Sin conexión:** `NetworkConnectivityMonitor` con `NWPathMonitor` muestra un aviso global; Crear ofrece reintentar el guardado fallido y los feeds conservan sus reintentos existentes. No se tocó la pantalla de votación.
> - El código queda pendiente de comprobación manual en el iPhone. No se modificaron Android, `common.md` ni `android.md`. Sigue pendiente, y fuera de esta implementación, agrupar Amigos por distancia de 50 km.

> **Actualización del 24 de noviembre de 2026 — último commit iOS `41568f1`, media subcollection, bloqueo bidireccional y validadores anti-spam (`feature/caprices`):**
> - **Fotos en subcolección `caprices/{id}/media/image`:** iOS ahora escribe `hasImage: true` en el documento padre y la imagen en `media/image` mediante `WriteBatch`, con lectura retrocompatible de `imageUrl` legado. `FirestoreCapriceMediaRepository` carga bajo demanda con `NSCache` de 4 MiB; `GetCapriceMediaUseCase` comparte las peticiones concurrentes. `CapriceMediaStore` gestiona el estado observable. La caché se limpia al invalidar la sesión.
> - **Bloqueo bidireccional en General:** `GetNearbyCapricesUseCase` filtra bloqueos salientes antes de hidratar y verifica ambos sentidos por autor; los errores iniciales de ubicación/bloqueos interrumpen la carga y los fallos por autor omiten solo sus tarjetas.
> - **Validadores anti-spam alineados con Android:** `CapriceValidators` limita pregunta ≤ 200, opciones ≤ 60 y precio 0–1 000 000; `UpdateUserBiographyUseCase` limita bio ≤ 160 caracteres. `CreateCapriceView` muestra contadores en vivo.
> - **Decoder centralizado:** `FirestoreCapriceDecoder` unifica la decodificación Firestore→Caprice en todos los repositorios (details, observation, nearby, own observation).
> - **Tests:** `CapriceValidatorsTests`, `CapriceBuilderTests`, `SaveCapriceUseCaseTests` actualizados; nuevo `GetNearbyCapricesUseCaseTests` para bloqueo bidireccional. 105/107 tests pasan (2 fallos preexistentes en `GetFriendsCapricesUseCaseTests`).

> **Actualización del 24 de noviembre de 2026 (noche) — Calidad SonarQube, Cobertura JaCoCo, Macrobenchmark y simplificación de CI en Android (`feature/caprices` y `develop`):**
> - **SonarQube + Seguridad + Lint (`d1fd50a`, `2fb9369`, `9d14ede`):** plugin `org.sonarqube` actualizado a `7.5.0.8588` para AGP `9.4.1`; `android:usesCleartextTraffic="false"` explícito en `main` y `debug` con `network_security_config.xml` en `debug` limitado a `10.0.2.2`/`localhost`/`127.0.0.1`; `ImageCompressor` migrado a `androidx.exifinterface` y `Bitmap.scale`; eliminados 21 strings sin uso, corregidas elipsis y convertidos 8 `PluralsCandidate` a `<plurals>`. Issues abiertos reducidos de `53` a `5` `MINOR` (0 `MAJOR`, Quality Gate **`OK`**).
> - **Cobertura JaCoCo (`901cb39`, `adeb381`):** integrado `createDebugUnitTestCoverageReport` en `:sonar`, configuradas exclusiones de Compose UI/wrappers y añadidos tests unitarios para `FriendshipViewModel`, `AuthViewModel`, `AuthSessionUseCases` y `UploadCapriceImageUseCase` (**`69.2%`** cobertura global / **`77.6%`** cobertura de líneas en lógica y ViewModels).
> - **CI y Macrobenchmark (`11f0780`, `db411ce`, `950270c`, `d3b9dcb`):** eliminado `android-e2e-nightly.yml`, dejado `android-ci.yml` en disparo manual (`workflow_dispatch`), y añadido módulo `:benchmark` (`benchmark-macro-junit4` `1.4.1`) con `StartupBenchmark` y `FeedFrameTimingBenchmark` verificados en emulador API 37.

> **Actualización del 24 de noviembre de 2026 — interfaz de Amigos en iOS (`feature/friendships`):** `SearchUserView` presenta encabezado, buscador, solicitudes, amigos e invitación en una lista desplazable de tarjetas oscuras. Conserva los ViewModels, búsqueda, solicitudes, navegación a perfiles, eliminar/bloquear e invitación; no cambia Firestore ni la lógica de amistades. **Android pendiente de comparación visual:** revisar `AddFriendScreen` actual y replicar la jerarquía si difiere, conservando operaciones y estados. No se afirma paridad ni cambios Android hasta comprobar su código.

> **Actualización del 24 de noviembre de 2026 — autocompletado de usuarios en iOS (`feature/friendships`):** al escribir al menos tres caracteres, `SearchUserView` solicita hasta diez coincidencias tras 300 ms; seleccionar una reutiliza la búsqueda exacta y el flujo de solicitud existente. `SearchUserViewModel` descarta respuestas canceladas o antiguas y la vista itera usernames por valor para evitar índices obsoletos. La consulta funciona porque la regla general `match /{collection}/{document=**}` autoriza lectura/escritura a cualquier usuario autenticado para casi todas las colecciones; por tanto también autoriza `list` en `usernames`. La regla específica `allow list: if false` no prevalece frente a ese permiso solapado. Esto revela un problema de seguridad global que queda pendiente; no se cambiaron reglas. Android pendiente de comprobar en su repositorio actual.

> **Actualización del 23 de noviembre de 2026 — limpieza de paridad total, sección de bugs Android y corrección de los 5 bugs Muy Críticos:**
> - Se retiran de este documento las filas y bloques históricos que ya alcanzaron **🟢 Paridad total** en ambas plataformas para mantener el roadmap accionable.
> - Se añade la sección **[🐛 Bugs detectados en Android](#-bugs-detectados-en-android-auditoría-23-de-noviembre-de-2026)** para que el agente de iOS pueda contrastar si alguno aplica también en su código.
> - Corregidos en Android (`feature/caprices` y `develop`) los **5 bugs Muy Críticos**: tests UI de `CapriceScreen` tras los valores por defecto de Compra/Plan (`CapriceUiSmokeTest`), apertura de `ResultScreen` al pulsar la notificación de «Votación cerrada» (`recipientUserId` en `ActivePollScreen` + fallback en `MainActivity`), transacción segura de `usernames` en `deleteProfile` + ventana de reautenticación en `FirebaseAuthRepository`, migración de `VotingUseCasesTest` de JUnit 4 a JUnit 5 + UTF-8 para que Gradle lo ejecute, y rollback en `FirebaseAuthRepository.register` + `SignInWithGoogleUseCase` ante fallos parciales.

> **Actualización del 22 de noviembre de 2026 (noche) — paridad Android en Creación (Compra/Plan) y UI de Encuesta Activa / Veredicto (`b56dda9`):**
> - **Respuestas iniciales Compra / Plan (`CapriceScreen` + `CapriceViewModel.selectType`):** Compra arranca con `Sí, cómpratelo` / `No, no te lo compres`; Plan usa `Sí, hazlo.` / `No, no lo hagas` y placeholder `Ej. ¿Voy a correr?` (localizado también en inglés); conserva texto personalizado al cambiar de tipo y reinicia en Compra al publicar.
> - **Encuesta activa y veredicto (`ActivePollScreen` + `ResultScreen`):** mensajes breves sin repetición en encuesta activa; en `ResultScreen`, sin botón fijo inferior, pregunta como título principal, fila de categoría + precio, decisión final superpuesta en la foto (o antes si no hay foto) y tarjetas de opciones en fila del mismo ancho sin badges A/B ni titulares redundantes (`🏆 GANADOR` + porcentaje).

> **Actualización del 22 de noviembre de 2026 — índice compuesto `(userId ASC, timestamp DESC)` en Firestore para Android (`ba9f787`):**
> - `FirestoreCapriceRepository.fetchSortedCaprices(userId, limit)` consulta en servidor con `.orderBy("timestamp", DESCENDING).limit(limit)` usando el índice habilitado (`CICAgOjXh4EK`) y `fetchedLimit` en caché, con fallback automático a ordenación local ante `FAILED_PRECONDITION`.

> **Actualización del 21 de noviembre de 2026 — aligeramiento de build y sincronización de `develop` (`68497a6`) + `android-ci.yml` en `main` (`55efdd8`):**
> - Eliminados `FirebaseStorageImageRepository` y `firebase-storage`; sustituida `material-icons-extended` por `material-icons-core` + `AppIcons.kt`; corregido `@param:StringRes` en `ProfileCategory.kt`.

> **Actualización del 20 de noviembre de 2026 — fotos en `caprices/{id}/media/image`, paginación en Perfil y modo offline (`da22fd8`):**
> - Fotos de capricho movidas a `caprices/{id}/media/image` con `hasImage` en padre y fallback retrocompatible de `imageUrl`; paginación de Recuerdos en Perfil (`18` en `18`); `NetworkConnectivityMonitor` + `OfflineStatusBanner` + reintentos explícitos en votos y creación; endurecimiento de CI.

---

## 📊 1. Diferencias Abiertas y Pendientes entre Plataformas

*(Las funcionalidades ya cerradas con **Paridad total** se omiten de esta tabla para mantener foco en lo pendiente.)*

| Funcionalidad / Módulo | Android (Adrián) | iOS (Daniel) | Estado Real |
| :--- | :---: | :---: | :---: |
| **Almacenamiento de fotos de capricho** | ✅ Nuevas fotos en `caprices/{id}/media/image`, padre con `hasImage`, carga bajo demanda/caché y lectura heredada de `imageUrl` | ✅ Nuevas fotos en `caprices/{id}/media/image` con `hasImage`, `NSCache` 4 MiB, lectura heredada de `imageUrl` | 🟢 **Paridad total** |
| **Abrir autores desconocidos desde General y enviar solicitud** | ✅ `GeneralAuthorProfileSheet` envía solicitud directamente (y enlace a «Tu gente») | ✅ `GeneralAuthorProfileSheet` envía solicitud directamente | 🟢 **Paridad total** |
| **Diseño de la sección Amigos: buscador, solicitudes, amigos e invitación** | ✅ `AddFriendScreen` alineada con tarjetas oscuras, contadores, estados e invitación | ✅ `SearchUserView`, tarjetas, contadores y estados | 🟢 **Paridad total** |
| **Autocompletado por prefijo de `@username` en Amigos** | ✅ Sugerencias tras 300 ms al escribir ≥ 3 letras (`FriendshipViewModel` + `AddFriendScreen`) | ✅ Consulta iOS activa gracias a la regla general para usuarios autenticados | 🟠 **Revisar reglas globales**: el comodín permite leer/escribir casi todas las colecciones y hace ineficaz el deny específico |
| **Opciones durante la votación (sin letras A/B)** | ✅ Respuesta y check propio sin círculo A/B | ✅ Respuesta y check propio; sin círculo A/B | 🟢 **Paridad total** |
| **Resultado cerrado dentro de cada tarjeta del feed** | ✅ `GetFeedPollResultUseCase` + porcentajes, avatares y 🏆 sin A/B | ✅ Porcentajes, avatares y trofeo; sin A/B ni titular «Ganó…/Empate…» | 🟢 **Paridad total** |
| **Foto de la tarjeta del feed: tamaño y precio** | ✅ 250 dp, toque directo sin lupa; precio superpuesto abajo a la derecha | ✅ 250 pt, toque directo sin lupa; precio superpuesto abajo a la derecha | 🟢 **Paridad total** |
| **Foto del veredicto: tamaño visual** | ✅ 320 dp en `ResultScreen` | ✅ 320 pt en el veredicto | 🟢 **Paridad total** |
| **Lista de votantes en votación y resultados** | ✅ `PollVotersSheet` agrupada por texto de respuesta sin badges A/B | ✅ Hoja agrupada por texto de respuesta, sin badges A/B | 🟢 **Paridad total** |
| **Audiencia selectiva en Amigos cuando también se publica en General** | ✅ `Caprice.isVisibleInFriendsTo()` separa la audiencia de Amigos de la publicación pública | ✅ `isVisibleInFriendsFeed(to:)` protege feed, avisos y recuerdos de visitantes; General sigue público | 🟡 **Código iOS listo; falta verificación manual** |
| **Carga del feed de Amigos por lotes de 30 autores** | ✅ `whereIn(userId).orderBy(timestamp DESC)` con índice `(userId, timestamp)` | ✅ `whereField(userId, in:)` + `order(timestamp DESC)`, bloques de 30, límite local 100 por autor / 200 global | 🟡 **Código iOS listo; sin medición en iPhone** |
| **Paginación de General sin radio máximo** | ✅ Caché local hasta 50 en 25 celdas, 5 cercanos + 5 globales iniciales y páginas de 20 por cursor Firestore bajo demanda (`CursorPagedNearbyCapriceRepository`) | ✅ Caché local hasta 50 en 25 celdas, primera página global 5 + hasta 5 cercanos; páginas globales de 20 bajo demanda, hidrata autores de 5 en 5 | 🟢 **Paridad total (ambos paginan por cursor bajo demanda sin radio máximo)** |
| **Aviso sin conexión y reintento de caprichos** | ✅ Monitor, aviso global, reintento al crear/votar (`pendingVoteRetry`) y auto-reintento en reconexión y `ON_RESUME` | ✅ Aviso global; reintentos al crear y en feeds; el voto fallido conserva opción y permite reintento manual/al reconectar mientras siga abierto | 🟢 **Paridad total (build/dispositivo pendiente en iOS)** |
| **Ubicación aproximada en Amigos (`locationCell`) y recálculo sin lecturas** | ✅ `users/{uid}.locationCell` y `caprices.locationCell`, `FriendsLocationPermissionBanner` y recálculo en RAM en `ON_RESUME`/permiso | ✅ `users/{uid}.locationCell` y `caprices.locationCell` con caché local 24h | 🟢 **Paridad total** |
| **Secciones de 50 km en Amigos** | ✅ Secciones `< 50 km` / `> 50 km` («Caprichos más lejanos > 50 km») | ✅ Distancia en Amigos sin agrupación por 50 km | 🔵 **Pendiente en iOS (mejorado en Android): secciones de 50 km en Amigos** |
| **Pase de Círculo Privado (tarjeta VIP) y extracción al pegar** | ✅ Tarjeta VIP en `AddFriendScreen` + `InviteDeepLink` | ⚠️ Hoja nativa sin tarjeta VIP ni extracción al pegar | 🔵 **Pendiente en iOS (mejorado en Android)** |
| **Acción de «Ver todas» en Estadísticas > Categorías** | ✅ `ProfileCategoriesSheet` con filtro y apertura de capricho | ✅ `ProfileCategoryCapricesSheet` filtra los últimos 50 caprichos cargados y abre el poll/resultado | 🟡 **Código iOS listo; build/dispositivo pendiente** |
| **Avatar propio en Inicio con anillo activo y comentarios de muestra** | ✅ Cabecera limpia (`OwnHomeAvatarButton` + `Caprichómetro` + Amigos con badge rojo), `PullToRefreshBox`, comentarios de muestra ES/EN | ✅ Foto en vivo, Caprichómetro centrado, anillo hasta el cierre, botón Amigos con contador y comentarios de muestra | 🟢 **Paridad total** |
| **Arranque frío, caché TTL/Mutex y listener unificado** | ✅ Compuerta de arranque, un listener por amigo (`.limit(10)` en vivo por cuota Spark) y `Mutex` single-flight | ✅ Avisos esperan Amigos y comparten ubicación; `observeFriendUpdates` sin límite para cubrir decisiones antiguas | 🟡 **Paridad funcional (Android acota `.limit(10)` en vivo para proteger cuota Spark)** |
| **Rectificación de voto abierto (antes del cierre)** | ✅ Permite cambiar voto antes de los 5 min (`allowChange`) | ⚠️ Voto único inmutable por transacción (ambas permiten rectificar `finalDecision`) | 🔵 **Pendiente en iOS (mejorado en Android)** |
| **Selector de idioma en caliente y localización ES/EN** | ✅ `AppLocaleManager` + `LanguagePickerSubSheet` (Sistema / Español / English) y strings ES/EN | ✅ `AppLanguage` + `@AppStorage` + locale SwiftUI; selector en Perfil > Ajustes, textos ES/EN de interfaz y errores habituales, avisos locales, formato de precio y permisos | 🟡 **Implementado en iOS; compilación verificada, pendiente comprobación manual** |

---

## 🗺️ 2. Estado de las Fases del Proyecto

```text
[ Fase 1: Autenticación y Cuentas (feature/authentication) ] ────► ✅ Completada en Android e iOS
[ Fase 2: Amistades y Bloqueos (feature/friendships) ] ──────────► ✅ Enlaces por username y solicitud manual
[ Fase 3: Caprichos, Feed, Cámara y Avisos (feature/caprices) ] ─► ✅ Amigos y General en ambos; mejoras de rendimiento y paridad UI en curso
[ Fase 4: Perfil, Recuerdos y Estadísticas (feature/profile) ] ──► ✅ Perfil, bio, estadísticas, paginación y foto de perfil
[ Fase 5: Votaciones en Tiempo Real (feature/voting) ] ──────────► ✅ Guardado, escucha, resultados, recuerdos y rectificación
```

---

## 🐛 Bugs detectados en Android (auditoría 23 de noviembre de 2026)

*(Se documentan también como referencia para que iOS verifique si comparte alguno de estos casos límite en Firestore, Auth o navegación.)*

### 🔴 Muy críticos (corregidos el 23 de noviembre de 2026)
- [x] **Tests UI rotos en `CapriceUiSmokeTest`:** tras pre-rellenar `answer1`/`answer2` en Compra/Plan y añadir `create_question_placeholder_plan`, las pruebas de `CapriceScreen` buscaban placeholders inexistentes; actualizadas con `create_question_placeholder_plan` y `performTextReplacement` sobre los valores iniciales.
- [x] **Notificación de «¡Votación cerrada!» no abría `ResultScreen`:** `ActivePollScreen` no pasaba `recipientUserId` (`""`), anulando el fallback `?: currentUserId` en `MainActivity`; corregido pasando `currentUserId` y tratando `isBlank()` como ausente en `MainActivity`.
- [x] **Borrado de cuenta y reserva de `usernames`:** `FirestoreUserProfileRepository.deleteProfile` ahora borra dentro de una transacción comprobando `uid == userId` (sin borrar el `@username` de otro usuario en reintentos), y `FirebaseAuthRepository.ensureRecentLoginForDeletion()` ya no omite el chequeo cuando `lastSignInTimestamp == 0`.
- [x] **`VotingUseCasesTest` ignorado por Gradle:** estaba en JUnit 4 con encoding Windows-1252 mientras el proyecto usa JUnit 5 (`useJUnitPlatform()`); migrado a JUnit 5 + UTF-8 para que los 7 tests se ejecuten en CI.
- [x] **Cuentas Auth huérfanas al fallar registro o Google Sign-In:** `FirebaseAuthRepository.register` revierte (`delete()` / `signOut()`) si falla `updateProfile`, y `SignInWithGoogleUseCase` hace `signOut()` si falla `getUserById` o `saveProfile`.

### 🟠 Críticos (corregidos el 23 de noviembre de 2026)
- [x] **Cargar más recuerdos offline vacía Perfil:** `ProfileViewModel.loadMoreCaprices()` ahora usa `.fold(...)`, conserva los recuerdos ya cargados y muestra `errorMessage` si falla la red.
- [x] **Banner offline / reconexión no refresca General:** `MainActivity.triggerReconnectSync` comprueba `selectedHomeTab == HomeFeedTab.GENERAL || nearbyFeedItems.isNotEmpty()`.
- [x] **`DisposableEffect` con `state` obsoleto en `HomeScreen`:** usa `rememberUpdatedState(state.nearbyNeedsLocationPermission)` para recargar General al volver de Ajustes.
- [x] **Razas y estado compartido en `ActivePollViewModel` / `ResultScreen`:** limpia `requestedVoterIds` al cambiar de capricho, elimina IDs fallidos, añade `hasLoadedVotesForCurrentPoll` para reintentar encuestas expiradas si falló la escucha, valida `caprice.id`/`currentUserId` en `castVote`/`userVoteJob`/`votesJob`, y `ResultScreen` reinicializa con `displayedCaprice` limpiando errores previos de voto.
- [x] **Navegación Atrás en `MainActivity`:** `previousScreenBeforeAddFriend` devuelve `add_friend` a su origen; `selectedFeedItem` se limpia al salir de `friend_poll`; avisos de decisión final de amigos vuelven a `home`; cerrar sesión reinicia rutas locales.
- [x] **Fugas de `callbackFlow` y caché de imágenes sin límite:** `FirestoreVoteRepository.observeVotes` y `FirestoreCapriceObservationRepository.observeFriendUpdates` cierran el flujo al morir el listener; `FirestoreCapriceMediaRepository` usa `LruCache` acotado a `4 MiB` y `clearCache()` en `invalidateSessionCaches()`.
- [x] **Bloqueos entrantes en General y fallos en `CastVoteUseCase` / caché de caprichos:** `GetNearbyCapricesUseCase` filtra bloqueos bidireccionales; `CastVoteUseCase` propaga fallos de `getUserVote` en rectificaciones y envuelve `.first()` en `try/catch`; `FirestoreCapriceRepository` usa `rawDocCount` para no truncar páginas con documentos mal formados. *(iOS: ✅ filtra bloqueos bidireccionales; propaga errores de ubicación/bloqueos iniciales y omite solo autores con error al hidratar.)*

### 🟡 Meh (corregidos el 23 de noviembre de 2026)
- [x] `tempCameraUri` y `selectedImageUri` migrados a `rememberSaveable` (`CapriceScreen`, `ProfileScreen`).
- [x] `ProfileStatsTab` resuelve `capriceImages` al abrir caprichos y `selectedTab` usa `rememberSaveable(targetUserId)` en `ProfileScreen`.
- [x] `AddFriendScreen` / `FriendshipViewModel`: `weight(1f)` + `Ellipsis` en `MIS AMIGOS`, bloqueo `!state.isLoading` en «Añadir» y limpieza de `requestSentSuccess` tras el Toast.
- [x] Textos neutros en perfiles ajenos (`ProfileMemoriesTab`, `ProfileStatsTab`, `ProfileCategoriesSheet`) y `result_decision_your_final` en `ResultScreen` cuando `isAuthor == true`.
- [x] Sin notificación duplicada al abrir capricho propio expirado en `ActivePollScreen`; errores visibles al fallar «Cargar X más» en `CapriceViewModel`; `getUserVote` no inventa opción `1`; `getCached*` validan TTL (`FirestoreFriendshipRepository`, `FirestoreUserProfileRepository`).

### 🟢 Menores pendientes (Chill)
- [x] Literales sin traducir al inglés (`CapriceLocationPill`, `Geocoder` con `Locale.getDefault()`, `AuthScreen` localizado y textos de `CapriceScreen` en `strings.xml`), `AppLocaleManager` en API 26–32 al volver a `SYSTEM`, deep link `/invite` sin username y `clockMillis()` en `AndroidLocationRepository`.
- [ ] **Calidad y rendimiento Android (opcional):** subir cobertura unitaria en `CapriceViewModel` (`70.1%`) / `GetFriendsCapricesUseCase` (`77.3%`), ejecutar `:benchmark:connectedBenchmarkAndroidTest` en **dispositivo físico** para métricas reales sin ruido de emulador (y valorar generar Baseline Profile).

---

## 🐛 Bugs corregidos en Android (2.ª, 3.ª y 4.ª iteración · 23–24 de noviembre de 2026)

Se separan los hallazgos **compartidos (lógica/Firestore/Auth — revisar en iOS)** de los **exclusivos de Android**:

### ⚠️ Revisar también en iOS (lógica compartida, Firestore, seguridad y escala)
- [x] **Audiencia selectiva en Amigos cuando también se publica en General (`nearbyCell != null`):** `Caprice.isVisibleInFriendsTo()` separa Amigos y notificaciones de amistad de la visibilidad pública de `General` para no filtrar caprichos a amigos excluidos en `visibleToUserIds`. *(iOS: ✅ implementado con `isVisibleInFriendsFeed(to:)` en feed, notificaciones, apertura de avisos y perfil visitante; pendiente prueba manual.)*
- [x] **Aceptar/rechazar solicitudes en paralelo:** `FirestoreFriendshipRepository.updateFriendshipStatus` exige `status == "pending"` dentro de la transacción y la UI bloquea ambos botones durante el envío. *(iOS: verificar que la transacción de respuesta exija `pending` y deshabilite botones por fila.)*
- [x] **No cachear veredicto `DECIDED_TIE` / `0` votos ante fallo de red:** `ProfileViewModel` ya no guarda en `verdictCache` ni `voteCountCache` si `getVotes` falla por red, y propaga errores de carga de perfil/caprichos. *(iOS: verificar en Estadísticas/Recuerdos.)*
- [x] **Cambio de cuenta y notificaciones pendientes (`recipientUserId`):** `MainActivity` ignora avisos cuyo `EXTRA_RECIPIENT_USER_ID` no coincide con `currentUserId` y limpia avisos/alarmas al cerrar sesión; los avisos en foreground llaman a `recordNotification(...)` para no duplicarse al reiniciar. *(iOS: verificar limpieza de avisos pendientes al cambiar de cuenta.)*
- [x] **Refresco manual de Amigos sin lista en memoria obsoleta y paginación limpia:** `CapriceViewModel` no reutiliza `sessionFriends` en `isManualRefresh = true` y revierte `visiblePageLimit` si falla la carga de siguiente página.
- [x] **Escala de feeds (`Amigos` y `General`) con miles de usuarios:**
  - `Amigos`: `BatchCapriceRepository.getCapricesForUsers` agrupa amigos en bloques de 30 con `whereIn("userId", chunk).orderBy("timestamp", DESC)` usando el índice `(userId, timestamp)` (bajando carga fría de `12 s` a `1,7 s` con 7 amigos), y el listener de novedades limita a `orderBy("timestamp", DESC).limit(10)`. *(iOS: ✅ feed agrupado por 30 e índice; ✅ un listener en vivo por amigo para nuevos caprichos y decisiones finales; ⚠️ la consulta iOS no limita a 10 documentos, para no perder decisiones en caprichos anteriores.)*
  - `General`: consulta primero la cuadrícula 5×5 (25 celdas cercanas) con `whereIn("nearbyCell", ...).orderBy("timestamp", DESC)` y carga páginas de 20 al avanzar; Android limita caché local a `50` docs y memoriza bloqueos por flujo. *(iOS: ✅ caché local hasta 50 docs en las 25 celdas; ✅ primera página global de 5 más hasta 5 cercanos; ✅ páginas globales de 20 bajo demanda; ✅ perfiles hidratados al revelar en lotes de 5; ⚠️ no establece límite de lecturas si el usuario recorre todo, para incluir todos los kilómetros.)*
- [x] **Límites anti-spam y reglas Firestore (`20k` chars / precio negativo / `WriteBatch`):** Android valida pregunta `<= 200`, opciones `<= 60`, bio `<= 160` y `0 <= price <= 1_000_000`, y las reglas de `media` requieren `getAfter(...)` en `allow create` para `WriteBatch`. *(iOS: ✅ alineado — `CapriceValidators` con mismos límites y `UpdateUserBiographyUseCase` con bio ≤ 160.)*

### 🤖 Exclusivos de Android (no aplican a iOS)
- [x] **Ciclo de vida Compose / Android UI:** bloqueo modal en `deleteAccount` (`isDeletingAccount`), sesión reactiva con `AuthStateListener`, guarda de doble tap síncrona en `CapriceScreen`, cancelación de jobs en `FriendshipViewModel.stopListening()` / `updateSearchQuery`, confirmación al eliminar/bloquear desde `AddFriendScreen`, apertura correcta de `"result"` desde aviso de amigo, y estado `vmState` filtrado por `caprice.id` en `ActivePollScreen`/`ResultScreen`.
- [x] **Sistema Android / Kotlin:** rotación EXIF y `inSampleSize` en `ImageCompressor` para API 26–27, `CancellationException` relanzada en `FirestoreVoteRepository`/`FirestoreCapriceDetailsRepository`/`GetNotificationCapriceUseCase`, parseo seguro de `timestamp` en `observeVotes`, coordinación de permisos `POST_NOTIFICATIONS` + `ACCESS_COARSE_LOCATION`, `setAutoSelectEnabled(false)` en Google Credential Manager, `rememberSaveable` en `AuthScreen`, `rememberImageModel` con `Base64.decode` en `Dispatchers.Default` y `LazyColumn` en `AddFriendScreen`/`ProfileSettingsSheet`.

---

## 🎯 Pendientes Abiertos de Producto, Reglas e Infraestructura

### 🔵 Paridad pendiente en iOS (capacidades donde Android está por delante)
- [ ] **Secciones de `50 km` en Amigos:** agrupar `< 50 km` arriba y `> 50 km` debajo en la pestaña Amigos de iOS (como Android).
- [ ] **Pase VIP y extracción al pegar en Invitaciones:** añadir tarjeta VIP y parser al pegar enlace/texto de invitación.
- [ ] **Rectificación de voto abierto antes de los 5 min (`allowChange`):** permitir cambiar la opción elegida mientras la encuesta siga abierta.
- [x] **Selector de idioma en caliente (`ES / EN / Sistema`):** `AppLanguage` persiste la elección con `@AppStorage`, aplica el locale desde `CaprichometroApp` y `ProfileSettingsView` permite seguir el sistema o elegir Español/English. Añadidos catálogos ES/EN para textos estáticos de interfaz, errores habituales, permisos de cámara/ubicación y avisos locales; los precios usan el locale elegido. Build iOS verificado; falta comprobación manual en dispositivo.

### 🔐 Reglas, producto e infraestructura compartida
- [ ] **Seguridad Firestore y búsqueda de usernames:** revisar el comodín `match /{collection}/{document=**}`, que permite lectura/escritura a usuarios autenticados en casi todas las colecciones y hace que el `allow list: if false` de `usernames` no bloquee la búsqueda. Definir permisos por colección y verificar Android.
- [x] **Reglas de Firebase en Console:** desplegado `match /media/{mediaId}` con comprobación segura de claves (`'nearbyCell' in caprice` / `!('visibleToUserIds' in caprice)`).
- [ ] **Seguridad de `visibleToUserIds`:** actualmente filtra en cliente; endurecer en `firestore.rules` y consultas antes de considerarla audiencia confidencial.
- [ ] **Decisión sobre `birthday` en registro:** decidir entre persistirlo en `users/{uid}` o retirarlo del formulario.
- [ ] **Notificaciones push remotas (FCM):** aparcado hasta contar con emisor en servidor (Cloud Functions en Blaze o backend externo).
- [ ] **Mejoras futuras de arquitectura y toolchain:** introducir DI (Hilt o contenedor inyectable), migrar imágenes a almacenamiento binario si se habilita almacenamiento gratuito/Blaze y planificar subida de Kotlin (`2.2.10` → `2.4+`) y dependencias.
