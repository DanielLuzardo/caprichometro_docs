# 🗺️ Hoja de Ruta y Guía de Pruebas — Caprichómetro Android

Estado del proyecto, comparativa con iOS, esquema de arquitectura y guía de pruebas tras la actualización del **4 de noviembre de 2026**.

---

## 📊 1. Estado Actual vs iOS

| Funcionalidad | iOS (Daniel) | Android (Adrián) | Estado |
| :--- | :--- | :--- | :---: |
| **Optimización WebP (800 px / 75%)** | ✅ `SDWebImageWebPCoder` | ✅ `ImageCompressor` | Paridad total |
| **Almacenamiento Base64 (0€ / Sin tarjeta)** | ✅ Guardado en `imageUrl` | ✅ `Base64ImageStorageRepository` | Paridad total |
| **Visualización fluida (Anti-parpadeo)** | ✅ `CapriceImageView` estable | ✅ `ImageModelHelper` (`LruCache`) + `remember` | Paridad total |
| **Feed Social de Inicio (`Home`)** | ✅ `CapriceFeedView` | ✅ `HomeScreen` + `GetFriendsCapricesUseCase` | Paridad total |
| **Refresco y Resiliencia en Red** | ⚠️ Consulta estándar | ✅ Forzado `Source.SERVER` + Fallback sin índices compuestos | 🚀 Android más robusto |
| **Recuerdos en Perfil con Fotos** | ⏳ Pendiente en iOS | ✅ Cuadrícula de fotos en `ProfileScreen` | 🚀 Android por delante |
| **Cámara Nativa (Disparo directo)** | ✅ Selector Cámara / Galería | ⚠️ Solo PhotoPicker de galería | 🔴 **ÚNICA PENDIENTE DE PARIDAD** |

---

## ⚡ 2. Esquema de Arquitectura del Feed de Inicio

```text
[ 🏠 HomeScreen.kt — Pantalla de Inicio; recalcula cada 60s "Ahora/Xm/Xh" y "Activa/Cerrada" ]
       │
       ▼ (1. Al abrir Inicio o pulsar el botón de refresco 🔄)
[ ⚙️ CapriceViewModel.kt — Activa isFeedLoading = true (spinner en botón) y gestiona el Job ]
       │
       ▼ (2. Ejecuta la lógica de negocio)
[ 🧠 GetFriendsCapricesUseCase.kt — Descarga las dudas de tus amigos ]
       ├── GetAcceptedFriendsUseCase.kt (obtiene amigos aceptados y sin bloqueo)
       ├── FirestoreCapriceRepository.kt (intenta consulta indexada a servidor; si falta índice,
       │                                  hace fallback a consulta simple y ordena en memoria)
       └── CapriceFeedItem.kt (une cada Caprice con el @username y avatar del amigo)
       │
       ▼ (3. Actualiza CapriceState: isFeedLoading = false, feedItems = lista ordenada)
[ 🃏 CapriceFeedCard (en HomeScreen.kt) — Dibuja @username, tipo, foto WebP y opciones A/B ]
       │
       ▼ (4. Al tocar una tarjeta del feed)
[ ⏱️ ActivePollScreen.kt (con authorUsername) — Detalle: "Duda de @amigo" y cuenta atrás real ]
```

---

## 🧪 3. Checklist de Pruebas y Verificación

### A. Feed de Inicio (`HomeScreen`)
- [x] **Carga real de dudas de amigos desde Firestore:** Verificado en emulador con 14 caprichos de amigos obtenidos y ordenados cronológicamente.
- [x] **Botón de refresco (`🔄`):** Animación de carga con `CircularProgressIndicator` en el botón y barra de progreso superior mientras descarga los datos más frescos del servidor.
- [x] **Resiliencia ante falta de índices:** Funciona automáticamente incluso si Firestore no tiene configurado el índice compuesto de `userId` + `timestamp`.
- [ ] **Comprobar visualmente en tu pantalla:** Ver que las tarjetas de tus amigos se muestran con su inicial en círculo lima, `@username`, etiqueta de categoría (*Compra* / *Plan*), foto (si tiene) y las opciones A y B.
- [ ] **Antigüedad y estado de la duda:**
  - Si la duda tiene menos de 5 minutos: Insignia verde **«Activa»** y tiempo relativo (*"Ahora"*, *"2m"*).
  - Si han pasado más de 5 minutos: Insignia gris **«Cerrada»** y tiempo relativo (*"1h"*, *"2d"*).
- [ ] **Navegación al detalle:** Al tocar la tarjeta de un amigo, se abre la cuenta atrás con el título *"Duda de @amigo"* sin activar notificaciones locales de autor en tu dispositivo.

### B. Fotos y Rendimiento
- [x] **Compresión WebP y Base64:** Las fotos se comprimen en memoria a ~40-60 KB sin necesidad de Firebase Storage de pago (plan Blaze).
- [x] **Eliminación de parpadeo (Anti-flicker):** Con la caché `LruCache` en `ImageModelHelper` y el `remember(imageUrl)`, la imagen se mantiene completamente fija durante el tic-tac de la cuenta atrás.
- [ ] **Interoperabilidad:** Comprobar que una duda con foto publicada desde Android se ve en el iPhone de Daniel, y viceversa.

---

## 🎯 4. Próximos Pasos en el Desarrollo

### Prioridad 1: 📷 Disparo directo con la Cámara Nativa (`TakePicture`)
Actualmente solo se puede elegir de la galería. Para alcanzar **100% de paridad con iOS** en este módulo:
1. Declarar `FileProvider` en `AndroidManifest.xml` con `res/xml/file_paths.xml`.
2. Crear diálogo selector al pulsar *"Añadir foto"* en `CapriceScreen.kt`:
   - *"Hacer foto con la cámara"* (`ActivityResultContracts.TakePicture()`).
   - *"Elegir de la galería"* (`ActivityResultContracts.PickVisualMedia()`).
3. Enrutar el resultado de la cámara por el mismo compresor `ImageCompressor` a WebP.

### Prioridad 2: 🗳️ Módulo de Votaciones en Tiempo Real (Siguiente fase del proyecto)
- Persistencia de votos individuales (`caprices/{id}/votes/{userId}`).
- Cierre definitivo de votaciones y cálculo de resultados en vivo.

---

## 5. Ampliación técnica de paridad con iOS — añadida por Codex para Daniel

**Autoría de esta ampliación:** Codex, a petición de Daniel (iOS), el 4 de noviembre de 2026. Todo el contenido anterior a este separador es una copia íntegra del `ROADMAP.md` original de Android; esta sección se añade debajo y no sustituye sus apartados ni sus verificaciones.

### 5.1 Referencias y alcance de la comparación

- Android consultado: rama `develop`, commit `b4cfb1dfc13e52f180b359c1787a1dc91579c77d`. [Roadmap original en esa revisión](https://github.com/adrianrobaina102/Caprichometro-Android/blob/b4cfb1dfc13e52f180b359c1787a1dc91579c77d/ROADMAP.md).
- Objetivo iOS: commit `8cf06bd0a1845e23e677cc51c81982dcc80e81bd`, `feat: add caprice alerts and open them from notifications`. [Código iOS de referencia](https://github.com/DanielLuzardo/caprichometro_ios/tree/8cf06bd0a1845e23e677cc51c81982dcc80e81bd).
- Se excluyen los cambios locales de iOS posteriores a ese commit. No deben convertirse en tareas de este roadmap.
- La afirmación de «ÚNICA PENDIENTE DE PARIDAD» del bloque original corresponde a su comparación anterior. Esta ampliación incorpora los avisos de amigos, recuperación, historial, navegación por ID y tiempos visibles que ya contiene el commit iOS indicado.
- Son tareas **pendientes para Android**, según la revisión consultada. Los nombres de puertos/casos nuevos que se proponen abajo no acreditan que esas clases Kotlin existan.
- Referencias compartidas: [contrato de Firebase](../architecture/firebase-data-contract.md), [guía iOS](../agent-guides/ios.md), [notificaciones](../architecture/modules/notifications.md) y [flujo Git](../development/git-workflow.md). No introducir colecciones, campos ni validaciones fuera de ese contrato.

### 5.2 Diferencias verificadas y puntos de integración en Android

| Bloque | Android consultado | Objetivo de paridad iOS |
| --- | --- | --- |
| Cámara | `CapriceScreen.kt` solo registra `PickVisualMedia`; el manifest no declara `FileProvider`. | Completar la prioridad 1 original, conservando el mismo flujo WebP/Base64 y la foto anterior si se cancela. |
| Avisos de amigos | Los helpers actuales emiten avisos propios de publicación/cierre. No hay observación de caprichos para avisar al receptor. | Detectar publicaciones nuevas de amigos mientras la app del receptor esté abierta y emitir un aviso local en ese teléfono. |
| Recuperación al volver | No hay checkpoint persistente de avisos por cuenta/amigo. | Consultar solo el último capricho de cada amigo y avisar una vez si aún no estaba notificado, incluso si ya cerró. |
| Pulsación | `MainActivity.onCreate` solo interpreta el destino `result`; `onNewIntent` solo hace `setIntent`. Las pantallas `active/result` pueden usar `latestCaprices.firstOrNull()`. | Conservar una ruta pendiente y cargar el documento exacto del aviso por ID, tanto en arranque en frío como con la Activity existente. |
| Tiempo visible | `HomeScreen.kt` muestra antigüedad y `Activa/Cerrada`; el detalle ya tiene cuenta atrás. | Añadir minutos restantes o tiempo desde cierre en el feed y la fecha/hora original de cierre en el detalle. |

Fuentes Android: [MainActivity.kt](https://github.com/adrianrobaina102/Caprichometro-Android/blob/b4cfb1dfc13e52f180b359c1787a1dc91579c77d/app/src/main/java/com/example/caprichometro/MainActivity.kt), [PollNotificationHelper.kt](https://github.com/adrianrobaina102/Caprichometro-Android/blob/b4cfb1dfc13e52f180b359c1787a1dc91579c77d/app/src/main/java/com/example/caprichometro/infrastructure/notification/PollNotificationHelper.kt), [HomeScreen.kt](https://github.com/adrianrobaina102/Caprichometro-Android/blob/b4cfb1dfc13e52f180b359c1787a1dc91579c77d/app/src/main/java/com/example/caprichometro/infrastructure/ui/HomeScreen.kt).

### 5.3 Puertos, casos de uso y dependencias propuestos

Mantener las tres capas `domain`, `application` e `infrastructure`: los casos de uso dependen de puertos puros; los adaptadores implementan esos puertos. No importar `Context`, `Intent`, `NotificationManager` ni tipos del SDK Firestore en dominio/aplicación.

| Responsabilidad | Puerto o caso propuesto | Adaptación Android |
| --- | --- | --- |
| Eventos de publicaciones | `CapriceObservationRepository.observeNewCaprices(friendId, sinceTimestamp): Flow<List<Caprice>>` y `ObserveFriendCapricesUseCase`. | Adaptador Firestore con `callbackFlow`; emitir las altas válidas y retirar `ListenerRegistration` mediante `awaitClose`. |
| Lectura exacta | `CapriceDetailsRepository.getCaprice(id): Result<Caprice?>` y `GetNotificationCapriceUseCase`. | Lectura `caprices/{id}`; resolver identidad y disponibilidad del autor mediante los casos existentes de amigos/perfiles/bloqueos. |
| Publicación de aviso local | `FriendCapriceNotificationRepository` y `NotifyFriendCapriceUseCase`. | Adaptador de `NotificationManagerCompat` con resultado explícito: publicado, omitido por permiso/configuración o error. |
| Historial | `CapriceNotificationHistoryRepository` con lectura y guardado del último `(timestamp, capriceId)` por cuenta/amigo. | Persistencia local con DataStore o SharedPreferences detrás del puerto. No necesita Firestore. |
| Coordinación de sesión | Un ViewModel/coordinador de avisos con `StateFlow` para estado/error y trabajos cancelables. | Inyectar desde `ViewModelFactory` y conectar al ciclo de vida de la sesión en la raíz de la app, no solo a `HomeScreen`. |

Los casos Kotlin existentes devuelven `Result`; conservar esa convención en las operaciones puntuales. Propagar cancelación y errores reales de red/permisos; no convertirlos en listas vacías. Un error de un amigo no debe cancelar las escuchas de los demás: aislar los trabajos por amigo, por ejemplo mediante `supervisorScope` y manejo local de errores.

Equivalentes iOS para consultar en el commit objetivo:

- `Application/Caprice/ObserveFriendCapricesUseCase.swift`.
- `Application/Notification/NotifyFriendCapriceUseCase.swift`.
- `Application/Caprice/GetNotificationCapriceUseCase.swift`.
- `Infrastructure/Presentation/Notification/FriendCapriceNotificationsViewModel.swift`.
- `Infrastructure/Notification/UserDefaultsCapriceNotificationHistoryRepository.swift`.
- `Infrastructure/Notification/CapriceNotificationRouter.swift`.
- `Infrastructure/Presentation/Notification/NotificationCapriceViewModel.swift`.

### 5.4 Avisos nuevos de amigos con la app abierta

1. Partir del UID autenticado y de los amigos `accepted` y no bloqueados, reutilizando `GetAcceptedFriendsUseCase` y la escucha de amistades existente. No crear una segunda escucha de relaciones por cada pantalla.
2. Al iniciar la observación de cada amigo, guardar un `foregroundStartMillis`. Consulta conceptual:

   ```kotlin
   firestore.collection("caprices")
       .whereEqualTo("userId", friendId)
       .whereGreaterThan("timestamp", foregroundStartMillis)
       .orderBy("timestamp", Query.Direction.DESCENDING)
   ```

3. Procesar solo `DocumentChange.Type.ADDED` con campos válidos y autor coincidente. La primera instantánea también puede contener altas: el filtro temporal evita avisar por todo el historial.
4. Conservar el inicio de quienes siguen siendo amigos al recomponer la lista; detener los eliminados/bloqueados e incorporar los nuevos. El checkpoint persistente evita reavisos tras reiniciar las consultas.
5. En directo, no emitir avisos para caprichos ya vencidos. Volver a comprobar la fecha después de solicitar permiso, porque la autorización puede tardar.
6. Incluir `@username`, pregunta y hora límite en el aviso. Su texto es estático; no pretende ejecutar una cuenta atrás dentro del banner.
7. Vincular la colección al ciclo de vida de la sesión y a la app visible. Una integración con `repeatOnLifecycle(STARTED)` puede mantenerla entre pantallas y durante diálogos, y cancelarla al pasar a segundo plano. Cancelar también al cerrar sesión, cambiar de UID o destruir el coordinador. No mantener un servicio para simular recepción con la app cerrada.
8. No convertir por ello el feed en tiempo real. La carga/refresco del feed y el flujo de avisos son responsabilidades distintas.

Esta paridad no necesita FCM, Cloud Functions, servidor propio ni cambiar a Blaze. Cada cliente abierto detecta los documentos compartidos y crea su aviso local. No se puede presentar este flujo como entrega remota mientras la app está cerrada.

### 5.5 Recuperar solo el último pendiente de cada amigo

1. Al entrar/reanudar, preparar primero la escucha de novedades y después consultar la publicación más reciente de cada amigo. Así se cubren publicaciones que lleguen durante la recuperación y el historial elimina duplicados.
2. La consulta puntual debe filtrar **solo por propietario**, ordenar por fecha y pedir un documento:

   ```kotlin
   firestore.collection("caprices")
       .whereEqualTo("userId", friendId)
       .orderBy("timestamp", Query.Direction.DESCENDING)
       .limit(1)
       .get(Source.SERVER)
       .await()
   ```

   **No aplicar `timestamp > foregroundStartMillis` a esta recuperación:** excluiría precisamente lo publicado mientras la app estaba cerrada.

3. Si un amigo publicó 400 veces, comparar únicamente el último documento con su checkpoint. Si varios amigos publicaron, admitir como máximo un aviso pendiente por amigo, no uno global ni 400 por persona.
4. Recuperar también el último cerrado. En ese caso, mostrar la pregunta y cuándo cerró, sin afirmar que todavía se puede votar. En primera instalación/sin historial, el comportamiento iOS es avisar una vez por el último de cada amigo.
5. Guardar localmente por `recipientUserId + friendId`: `lastNotifiedTimestamp` y `lastNotifiedCapriceId`. Comparar cronológicamente y usar el ID como desempate estable con la misma dirección que la consulta. No retroceder el checkpoint si termina tarde un envío de una publicación anterior.
6. Recordar solo un aviso aceptado por la API de publicación local tras comprobar permiso y configuración. No equivale a que el usuario lo leyera. No avanzar por permisos denegados, cancelación o error. Proteger también entregas simultáneas del mismo `recipientUserId + capriceId`.
7. La implementación actual de `PollNotificationHelper` oculta `SecurityException`: no asumir que retornar de ese helper acredita entrega. El puerto nuevo debe devolver un resultado comprobable y contemplar permiso `POST_NOTIFICATIONS`, notificaciones de la app y canal habilitados.
8. El adaptador actual de lectura Android prueba `Source.SERVER` y después puede usar caché/fallback. Conservar ese comportamiento del feed, pero ofrecer recuperación y lectura por ID autoritativas: si no puede comprobar el servidor, mostrar error/reintento, sin dar por notificado un supuesto último dato obtenido de una caché antigua.

### 5.6 Abrir el capricho exacto al pulsar cualquier aviso

1. Incluir siempre el ID definitivo devuelto por Firestore en publicación propia, cierre propio y avisos de amigos. El aviso de creación actual solo envía la pregunta: ampliar su llamada para recibir el `Caprice` guardado o, como mínimo, su ID y el UID receptor.
2. Aprovechar `EXTRA_CAPRICE_ID` e incorporar el UID receptor al `Intent`. La pregunta es texto de presentación, no una clave para buscar documentos.
3. Identificar notificación y `PendingIntent` por cuenta, capricho y clase de aviso. Los IDs fijos actuales `1001/1002` no bastan para conservar varias referencias independientes. Usar identidad estable, por ejemplo `Intent.data` distinto por ruta, además de `FLAG_IMMUTABLE` y la política de actualización correspondiente: cambiar solo extras no distingue un `PendingIntent`.
4. Centralizar el parseo de la ruta en `onCreate` **y** `onNewIntent`. En caliente, `setIntent(intent)` por sí solo no actualiza el `remember` de Compose: publicar la petición en estado observable consumido por la UI.
5. Conservar la ruta hasta que se resuelva Firebase Auth y esté preparada la navegación. Si contiene otro UID receptor, mostrar un mensaje de cuenta distinta sin consultar datos. No perder el destino al pasar por login.
6. Añadir la lectura directa `caprices/{capriceId}` a través del puerto/caso de uso. No resolver el aviso con `latestCaprices.firstOrNull()`, con la última publicación del perfil, con la primera del feed ni por coincidencia de pregunta.
7. Un capricho propio puede abrirse directamente. Para uno ajeno, comprobar amistad aceptada y ausencia de bloqueo, resolver el perfil y pasar `authorUsername`. No tratar un perfil amigo ausente como capricho propio.
8. Abrir el detalle con foto, pregunta, opciones y `timestamp` originales aunque esté cerrado o fuera de los 20 elementos del feed. Mostrar carga, error y reintento para borrado, datos mal formados, falta de disponibilidad o errores reales de consulta.
9. Cancelar cargas al salir/cambiar de aviso; comprobar versión de petición y UID antes de publicar el resultado. Una respuesta antigua no puede sustituir un detalle más reciente.
10. El `ActivePollScreen` actual programa/emite avisos de cierre al entrar en dudas propias y navega a `result` al vencer. Evitar que abrir una notificación cerrada vuelva a emitirla o active ese ciclo. Separar los efectos del guardado de la representación del detalle; en esta ruta permitir ver el estado cerrado sin reprogramar la votación.
11. Para avisos antiguos sin UID receptor, mantener la comprobación de acceso propio/de amigos. Si un aviso antiguo no contiene ID, informar de que no puede resolverse; no abrir arbitrariamente el último capricho.

### 5.7 Tiempo restante y cierre visible

- Conservar el cierre derivado `expiresAtMillis = caprice.timestamp + 300_000L`. No añadir un campo `closed`, un timestamp de expiración persistido ni nuevos cinco minutos al volver al detalle.
- En las tarjetas de `HomeScreen` conservar antigüedad y añadir `Quedan 3 min` / `Queda 1 min` mientras esté abierto; al terminar, `Cerró ahora` o `Cerró hace 2 min`, y después horas/días.
- El restante en minutos se redondea hacia arriba: `ceil((expiresAtMillis - nowMillis).coerceAtLeast(0L) / 60_000.0).toLong()`. La antigüedad y el estado del feed se recalculan cada 60 segundos, sin nuevas lecturas de Firestore.
- En `ActivePollScreen` mantener el contador por segundo hasta `00:00` y añadir la fecha/hora local de cierre derivada del mismo instante. El contador no reinicia el tiempo al navegar.
- No invalidar la caché de imagen ni volver a decodificar Base64 por cada tick. Conservar `ImageModelHelper` y sus claves estables.
- Las dos opciones siguen siendo informativas en la referencia iOS. Esta tarea no implementa ni acredita votos o resultados reales.

### 5.8 Complemento de la tarea de cámara ya incluida arriba

Completar la prioridad 1 del documento original, sin duplicar WebP, Base64 ni el feed ya existentes:

- Conservar `PickVisualMedia` y ofrecer cámara mediante `TakePicture` con un URI de salida propio de `FileProvider` y permisos temporales apropiados para ese URI.
- Pasar la captura por el mismo `ImageCompressor` y adaptador Base64. Mantener 800 px, calidad 75 %, orientación y proporciones; no introducir un límite fijo de 40–60 KB, pues el tamaño real depende de la imagen.
- Solo sustituir la selección al completar correctamente la captura/preparación. Cancelar, denegar o no disponer de cámara conserva la foto anterior y permite seguir con galería.
- Mostrar progreso/error de preparación y desactivar publicar mientras se procesa. Retirar/cambiar una foto debe invalidar cualquier carga anterior pendiente.

### 5.9 Orden sugerido y criterios de aceptación pendientes

Mantener las ramas acordadas en el [flujo Git](../development/git-workflow.md), sin crear ramas funcionales adicionales. Las tareas de paridad de este anexo pueden incorporarse al bloque de caprichos; la votación real permanece como fase posterior del original.

Orden técnico sugerido: lectura por ID y ruta de notificación → resultado explícito de publicación/historial → recuperación del último pendiente → escucha de amigos → tiempos visibles. La cámara original puede completarse como cambio separado con su mismo flujo de imagen.

**Lista propuesta para la IA de Android. Ninguna casilla siguiente se da por ejecutada en esta tarea documental:**

- [ ] Cuenta receptora abierta: recibe aviso de un amigo aceptado y no bloqueado, también estando en otra pantalla.
- [ ] App en segundo plano/cerrada: no se promete aviso remoto nuevo; al volver se recupera solo el último pendiente de cada amigo.
- [ ] Un amigo publica 400 mientras está fuera: un aviso con su último documento; varios amigos producen como máximo uno pendiente por persona.
- [ ] Recuperación de un capricho cerrado: mensaje con fecha/hora de cierre, sin invitación a una votación aún abierta.
- [ ] Reiniciar la app no repite el último aviso; cambiar de cuenta conserva historiales separados.
- [ ] Permiso/canal denegado o envío fallido no avanza el checkpoint; un fallo de un amigo no detiene los otros.
- [ ] Publicación simultánea a la recuperación y reconexión de la escucha no duplican el aviso.
- [ ] Notificación propia de creación/cierre y de amigo abren el ID correcto con la Activity existente y desde arranque en frío.
- [ ] Un aviso fuera del feed o posterior a otra publicación no abre `latestCaprices.firstOrNull()`.
- [ ] Dos avisos distintos conservan sus destinos; abrir uno no lo vuelve a emitir.
- [ ] Documento borrado, perfil ausente, amistad eliminada, bloqueo o cuenta distinta dan un estado comprensible; red y cancelación se distinguen.
- [ ] Expiración y etiquetas usan el `timestamp` original; ni los ticks del feed ni los del detalle provocan nuevas consultas.
- [ ] Cámara/galería, cancelación, retirada y preparación de fotos funcionan con el mismo formato entre Android e iOS.

**Evidencia iOS disponible:** el commit objetivo compiló con SDK iOS 27.2 para simulador arm64; se realizaron comprobaciones temporales de recuperación/historial y navegación con repositorios ficticios. Los banners, las pulsaciones nativas y los recorridos reales entre cuentas siguen pendientes de verificación en dispositivo. No trasladar sus comprobaciones de lógica como pruebas Android aprobadas.

Referencias oficiales para implementar los puntos Android: [callbackFlow y limpieza con awaitClose](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/callback-flow.html), [corutinas ligadas al ciclo de vida](https://developer.android.com/topic/libraries/architecture/coroutines), [PendingIntent e identidad](https://developer.android.com/reference/android/app/PendingIntent), [navegación desde notificaciones](https://developer.android.com/develop/ui/views/notifications/navigation) y [TakePicture](https://developer.android.com/reference/androidx/activity/result/contract/ActivityResultContracts.TakePicture).
