# Análisis de Producto, Requisitos y UX — Caprichómetro

> Documento base alineado con los apartados **1 (Introducción y objetivos)**, **2 (Análisis de requisitos)**, **3 (Diseño de la interfaz y experiencia de usuario)** y **10 (Conclusiones y trabajo futuro)** de la memoria PAMN.

---

## 1. Introducción, objetivos y alcance

- **Propósito:** Ayudar a tomar decisiones cotidianas de compra o planes en **5 minutos** consultando a tu círculo cercano de amigos o, de forma opcional, a usuarios cercanos en el feed público **General**.
- **Público objetivo:** Jóvenes y adultos que comparten dudas rápidas sobre compras, ropa, ocio o planes antes de decidir.
- **Alcance entregado:** Aplicaciones nativas independientes para **Android** (Kotlin + Jetpack Compose) e **iOS** (Swift + SwiftUI) sincronizadas mediante el mismo contrato de **Firebase Authentication** y **Cloud Firestore**, con soporte completo ES/EN, modo offline *cache-first*, avisos locales y accesibilidad verificada.

---

## 2. Actores y requisitos verificables

### 2.1 Actores
- **Usuario no autenticado:** Puede registrarse (correo/contraseña o Google Sign-In) o iniciar sesión.
- **Autor del capricho:** Crea dudas de 5 minutos, define audiencia (`visibleToUserIds` y opcionalmente `General`), observa votos y confirma/rectifica su decisión final tras el cierre.
- **Votante (amigo o comunidad):** Vota en encuestas activas dentro de la ventana de 5 minutos y puede rectificar su voto mientras siga abierta.

### 2.2 Requisitos funcionales (`RF`)

| ID | Requisito | Criterio de verificación |
|---|---|---|
| `RF-01` | Registro e inicio de sesión con email/contraseña y Google Sign-In, con reserva única de `@username` (`3–20` chars `[a-z0-9_]`) y fecha de nacimiento (`>= 13` años). | Alta atómica en `users/{uid}` + `usernames/{username}` sin colisiones ni cuentas huérfanas si falla el perfil. |
| `RF-02` | Gestión de amistades y bloqueos bidireccionales: búsqueda por `@username` con autocompletado (`>= 3` chars), envío/aceptación/rechazo de solicitudes, eliminación y bloqueo. | Transacciones que exigen estado `pending`; usuarios bloqueados ocultos en búsqueda, feeds y notificaciones. |
| `RF-03` | Invitaciones mediante enlace web HTTPS (`https://adrianrobaina102.github.io/Caprichometro-Android/invite/?u=...`) y esquema `caprichometro://invite/{username}`. | Pegar el enlace en el buscador o abrirlo navega al flujo de solicitud sin crear amistad automática. |
| `RF-04` | Creación de caprichos (`Compra` / `Plan`) con pregunta (`<= 200`), dos opciones distintas (`<= 60`), precio opcional (`>= 0`), foto opcional WebP/Base64 y audiencia selectiva. | Cadena de validadores (`Chain of Responsibility`); foto comprimida bajo límite (`<= 550 KB` en Android); escritura atómica con `WriteBatch`. |
| `RF-05` | Feed **Amigos** (`< 50 km` / `> 50 km`) y feed público optativo **General** ordenado por cercanía mediante celdas de `0,05°` (`nearbyCell` / `locationCell`). | Carga *cache-first* acotada (lotes de `30` autores en Amigos, cuadrícula `5×5` en General) sin exponer coordenadas GPS exactas en Firestore. |
| `RF-06` | Votación en tiempo real de `5 minutos` (`PollTiming`), porcentaje en vivo, rectificación de voto abierto y cálculo automático de veredicto (`StandardVerdictStrategy`). | Transacción idempotente por `voterId`; rechazo y aviso si la encuesta cierra durante el envío o rectificación. |
| `RF-07` | Confirmación y rectificación de la decisión final del autor (`finalDecision`) una vez cerrada la votación, y vista de votantes. | Actualización persistida en Firestore y propagación a recuerdos y avisos locales de amigos. |
| `RF-08` | Perfil propio y de amigos con cuadrícula de recuerdos, estadísticas («Hice caso» y categorías), edición de foto/biografía (`<= 160`), cambio de idioma ES/EN/Sistema y borrado de cuenta en cascada. | Recuerdos paginados, cálculo consistente de estadísticas sin cachear empates falsos offline y reautenticación reciente antes de borrar cuenta. |
| `RF-09` | Temporizador y notificaciones locales al vencer los 5 minutos y ante novedades de amigos (nuevos caprichos y decisiones finales). | Un listener en vivo acotado (`.limit(10)`) por amigo y recuperación al volver a la app con deep-link por `capriceId`. |

### 2.3 Requisitos no funcionales (`RNF`)

| ID | Requisito | Criterio de verificación |
|---|---|---|
| `RNF-01` | **Arquitectura limpia:** Separación estricta `domain` ← `application` ← `infrastructure`. | Verificado automáticamente con `HexagonalBoundariesTest` (Android) y `HexagonalBoundariesTests` (iOS). |
| `RNF-02` | **Asincronía sin bloqueo de UI:** Operaciones de red, compresión WebP y geocodificación fuera del hilo principal. | `Coroutines`/`StateFlow` (`Dispatchers.Default`/`IO`) en Android; `async/await` en iOS. |
| `RNF-03` | **Operación sin conexión y cuota Spark:** Estrategia *cache-first*, imágenes acotadas a `4 MiB` en RAM y lecturas limitadas. | `OfflineStatusBanner` informativo y conservación de datos en caché al perder conectividad. |
| `RNF-04` | **Seguridad y privacidad:** Firebase App Check, reglas de propiedad en Firestore y ubicación por celdas aproximadas (~`5 km`). | App Check activo en Debug/Release; sin almacenamiento de latitud/longitud exactas en documentos públicos. |
| `RNF-05` | **Accesibilidad y localización:** Soporte TalkBack/VoiceOver, áreas táctiles `>= 48 dp`, contraste WCAG AA (`>= 4,5:1` texto / `>= 3,0:1` UI) e internacionalización ES/EN. | Verificado con `WcagContrastVerificationTest`, aserciones `Semantics` y [`accessibility-audit-2026-11-29.md`](../architecture/accessibility-audit-2026-11-29.md). |

---

## 3. Diseño de interfaz, navegación y evolución

### 3.1 Mapa de navegación principal
```text
AuthScreen (Login / Registro / Google Sign-In)
   │
   ▼ [Sesión autenticada]
CapriceApp (Barra inferior: Inicio | Crear | Perfil)
   ├── Inicio (HomeScreen: Amigos / General)
   │      ├── ► ActivePollScreen (si abierta) ──► ResultScreen (al cerrar)
   │      ├── ► ProfileScreen (perfil de amigo) / GeneralAuthorProfileSheet (no amigo)
   │      └── ► AddFriendScreen (+ InviteFriendBottomSheet)
   ├── Crear (CapriceScreen) ──► ActivePollScreen ──► ResultScreen
   └── Perfil (ProfileScreen: Recuerdos / Estadísticas)
          ├── ► ProfileCategoriesSheet
          └── ► ProfileSettingsSheet (Ajustes / Privacidad y Bloqueos / Idioma)
```

### 3.2 Cambios relevantes respecto al diseño inicial
- **Audiencia y privacidad:** Se incorporó selector explícito de amigos (`visibleToUserIds`) separado del feed público **General**, y ficha restringida (`GeneralAuthorProfileSheet`) para autores desconocidos en General.
- **Invitaciones VIP:** Se añadió tarjeta visual de invitación con enlace HTTPS/deep-link y extracción automática desde el buscador.
- **Accesibilidad sin alterar la estética:** Ampliación de áreas táctiles a `48 dp` mediante contenedores/padding mínimo, roles `Tab`/`RadioButton`/`Switch`/`Checkbox`, `liveRegion`, `heading()`, *scrim* oscuro en tarjetas sin foto y controles `+`/`−`/`Restablecer` en el visor de imagen.
- **Prototipos y capturas reales:** `[COMPLETAR POR EL EQUIPO: insertar aquí enlaces a capturas finales de Android e iOS y bocetos/prototipos iniciales de Figma o papel antes de exportar a PDF]`.

---

## 4. Conclusiones, limitaciones actuales y trabajo futuro (Apartado 10)

### 4.1 Funcionalidades entregadas
- Flujo completo multiusuario funcional de principio a fin en Android e iOS sobre Firebase compartido (Auth, Amistades, Creación WebP, Feeds Amigos/General, Votación en vivo 5 min, Veredicto/Decisión final, Perfil/Estadísticas, Avisos locales y ES/EN).

### 4.2 Limitaciones conocidas (diferenciadas de lo entregado)
- **Comentarios en Home:** El modal de comentarios (`HomeFeedCommentsPreview`) es una vista previa visual local; no persiste comentarios en Firestore.
- **Ventana de listener en vivo (plan Spark):** Los listeners en tiempo real por amigo están limitados a los 10 caprichos más recientes para contener costes de lecturas; decisiones sobre encuestas más antiguas se actualizan al abrir o recargar perfil.
- **Firebase Storage de pago:** Las imágenes nuevas se almacenan comprimidas en WebP dentro de la subcolección `media` (`Base64`) por restricciones del plan Spark gratuito.

### 4.3 Mejoras futuras
- Persistencia real de comentarios e hilos de discusión por capricho.
- Notificaciones *push* remotas mediante Firebase Cloud Functions (plan Blaze) y migración del adaptador `ImageStorageRepository` a Cloud Storage/CDN sin tocar dominio ni casos de uso.
- Pruebas en dispositivo físico para `:benchmark` (Baseline Profile) y recorrido completo manual con TalkBack/VoiceOver.
