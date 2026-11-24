# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

> **Actualización del 24 de noviembre de 2026 — interfaz de Amigos en iOS (`feature/friendships`):** `SearchUserView` presenta encabezado, buscador, solicitudes, amigos e invitación en una lista desplazable de tarjetas oscuras. Conserva los ViewModels, búsqueda, solicitudes, navegación a perfiles, eliminar/bloquear e invitación; no cambia Firestore ni la lógica de amistades. **Android pendiente de comparación visual:** revisar `AddFriendScreen` actual y replicar la jerarquía si difiere, conservando operaciones y estados. No se afirma paridad ni cambios Android hasta comprobar su código.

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
| **Almacenamiento de fotos de capricho** | ✅ Nuevas fotos en `caprices/{id}/media/image`, padre con `hasImage`, carga bajo demanda/caché y lectura heredada de `imageUrl` | ✅ Base64 WebP en `caprices/{id}.imageUrl` | 🟠 **Pendiente en iOS: alinear lectura/escritura con la subcolección y sus reglas** |
| **Abrir autores desconocidos desde General y enviar solicitud** | 📋 Revisar `GeneralAuthorProfileSheet` vs navegación a «Tu gente» | ✅ `GeneralAuthorProfileSheet` envía solicitud directamente | 🟡 Revisar interacción Android y acordar paridad |
| **Diseño de la sección Amigos: buscador, solicitudes, amigos e invitación** | 📋 Revisar la interfaz actual de `AddFriendScreen` | ✅ `SearchUserView`, tarjetas, contadores y estados | 🟠 **Pendiente comparar y alinear Android visualmente** |
| **Opciones durante la votación (sin letras A/B)** | ⚠️ Las tarjetas muestran marcadores A/B, progreso y opción seleccionada | ✅ Respuesta y check propio; sin círculo A/B | 🟠 **Pendiente en Android: retirar las letras A/B** |
| **Resultado cerrado dentro de cada tarjeta del feed** | ✅ `GetFeedPollResultUseCase` + porcentajes, ganadora y avatares | ✅ Porcentajes, avatares y trofeo; sin A/B ni titular «Ganó…/Empate…» | 🟠 **Pendiente en Android: alinear etiquetas y presentación** |
| **Foto de la tarjeta del feed: tamaño y precio** | ✅ 230 dp, recorte y lupa; precio fuera de la foto | ✅ 250 pt, toque directo sin lupa; precio superpuesto abajo a la derecha | 🟠 **Pendiente en Android: igualar tamaño y posición del precio** |
| **Foto del veredicto: tamaño visual** | ✅ 260 dp en `ResultScreen` | ✅ 320 pt en el veredicto | 🟠 **Pendiente en Android: foto del veredicto de 320 dp** |
| **Lista de votantes en votación y resultados** | ✅ `PollVotersButton` + `PollVotersSheet` agrupada por A/B | ✅ Hoja agrupada por texto de respuesta, sin badges A/B | 🟠 **Pendiente en Android: agrupar por respuesta y quitar badges** |
| **Secciones de 50 km en Amigos** | ✅ Secciones `< 50 km` / `> 50 km` («Caprichos más lejanos > 50 km») | ✅ Distancia en Amigos sin agrupación por 50 km | 🔵 **Pendiente en iOS: secciones de 50 km en Amigos** |
| **Pase de Círculo Privado (tarjeta VIP) y extracción al pegar** | ✅ Tarjeta VIP en `AddFriendScreen` + `InviteDeepLink` | ⚠️ Hoja nativa sin tarjeta VIP ni extracción al pegar | 🔵 **Falta en iOS** |
| **Acción de «Ver todas» en Estadísticas > Categorías** | ✅ `ProfileCategoriesSheet` con filtro y apertura de capricho | ⚠️ Texto visual sin hoja interactiva | 🔵 **Falta en iOS** |
| **Avatar propio en Inicio con anillo activo y comentarios de muestra** | Conserva cabecera Inicio + actualizar/amigos | ✅ Foto en vivo, Caprichómetro centrado, anillo hasta el cierre y comentarios de muestra | 🟠 Diferencia visual iOS |
| **Optimización de arranque frío, caché TTL/Mutex y listener unificado** | ✅ Compuerta de arranque, listener único por amigo, `Mutex` single-flight | ⚠️ Valorar adoptar partes aplicables en iOS | 🔵 Opcional en iOS |

### Paridad visual de Amigos para Android (`feature/friendships`, solo UI)

iOS ya presenta esta pantalla en `SearchUserView`. Antes de marcar paridad, revisar el código Android actual de `AddFriendScreen`; no asumir que la versión descrita en este documento sigue siendo la última.

1. Ordenar el contenido vertical como **encabezado**, **buscador**, **solicitudes pendientes**, **amigos** e **invitación**.
2. Dar al buscador una entrada visual prominente. Mantener resultados, errores y estados de envío existentes.
3. Añadir contador junto a **Solicitudes** y **Amigos**. Usar tarjetas para solicitudes con acciones aceptar/rechazar y para amigos con acceso al perfil y menú de eliminar/bloquear.
4. Conservar estados de carga, vacío y error; mantener la lista completa de amistades y el refresco actual.
5. Presentar la invitación en una tarjeta al final y seguir usando el flujo de compartir ya implementado.
6. Reutilizar `FriendshipViewModel`, estado, listeners y operaciones existentes. Este ajuste no añade colecciones, consultas, datos, permisos ni lógica de amistad.

No se modificó Android y esta tarea no afirma que su interfaz actual sea distinta; la comparación visual de su rama vigente sigue pendiente.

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
- [x] **Bloqueos entrantes en General y fallos en `CastVoteUseCase` / caché de caprichos:** `GetNearbyCapricesUseCase` filtra bloqueos bidireccionales; `CastVoteUseCase` propaga fallos de `getUserVote` en rectificaciones y envuelve `.first()` en `try/catch`; `FirestoreCapriceRepository` usa `rawDocCount` para no truncar páginas con documentos mal formados.

### 🟡 Meh (corregidos el 23 de noviembre de 2026)
- [x] `tempCameraUri` y `selectedImageUri` migrados a `rememberSaveable` (`CapriceScreen`, `ProfileScreen`).
- [x] `ProfileStatsTab` resuelve `capriceImages` al abrir caprichos y `selectedTab` usa `rememberSaveable(targetUserId)` en `ProfileScreen`.
- [x] `AddFriendScreen` / `FriendshipViewModel`: `weight(1f)` + `Ellipsis` en `MIS AMIGOS`, bloqueo `!state.isLoading` en «Añadir» y limpieza de `requestSentSuccess` tras el Toast.
- [x] Textos neutros en perfiles ajenos (`ProfileMemoriesTab`, `ProfileStatsTab`, `ProfileCategoriesSheet`) y `result_decision_your_final` en `ResultScreen` cuando `isAuthor == true`.
- [x] Sin notificación duplicada al abrir capricho propio expirado en `ActivePollScreen`; errores visibles al fallar «Cargar X más» en `CapriceViewModel`; `getUserVote` no inventa opción `1`; `getCached*` validan TTL (`FirestoreFriendshipRepository`, `FirestoreUserProfileRepository`).

### 🟢 Menores pendientes (Chill)
- [ ] Literales sin traducir al inglés (`CapriceLocationPill`, `Geocoder` fijo en `es-ES`, `EsLocale` en `AuthScreen` y textos sueltos en `CapriceScreen`/`ProfileSettingsSheet`), `AppLocaleManager` en API 26–32 al volver a `SYSTEM`, deep link `/invite` sin username, `System.currentTimeMillis()` en `AndroidLocationRepository:261`, y CI (`assembleRelease` ausente en `android-ci.yml`, `NIGHTLY_END_DATE` fija en `2026-12-20`).

---

## 🎯 Pendientes Abiertos de Producto, Reglas e Infraestructura

- [ ] **Reglas de Firebase en Console:** desplegar `match /media/{mediaId}` con comprobación segura de claves (`'nearbyCell' in caprice` / `!('visibleToUserIds' in caprice)`) y confirmar voto público de no amigos en vivo.
- [ ] **Seguridad de `visibleToUserIds`:** actualmente filtra en cliente; endurecer en `firestore.rules` y consultas antes de considerarla audiencia confidencial.
- [ ] **Decisión sobre `birthday` en registro:** decidir entre persistirlo en `users/{uid}` o retirarlo del formulario.
- [ ] **Notificaciones push remotas (FCM):** aparcado hasta contar con emisor en servidor (Cloud Functions en Blaze o backend externo).
- [ ] **Mejoras futuras de arquitectura y toolchain:** introducir DI (Hilt o contenedor inyectable), migrar imágenes a almacenamiento binario si se habilita almacenamiento gratuito/Blaze y planificar subida de Kotlin (`2.2.10` → `2.4+`) y dependencias.
