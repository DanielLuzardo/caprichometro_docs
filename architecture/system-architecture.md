# Arquitectura del Sistema e Implementaciones — Caprichómetro

Este documento resume la arquitectura global, los patrones de diseño y los flujos funcionales implementados en **Caprichómetro** (Android e iOS) con sus respectivos esquemas y diagramas visuales.

---

## 1. Visión Global: Arquitectura Hexagonal (Ports & Adapters)

El código sigue estrictamente la separación de responsabilidades para aislar la lógica del dominio de cualquier SDK (Firebase, Android UI, etc.):

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        INFRASTRUCTURE LAYER                            │
│  ┌───────────────────────┐  ┌─────────────────┐  ┌──────────────────┐  │
│  │ Jetpack Compose / UI  │  │  Firebase Auth  │  │ Cloud Firestore  │  │
│  │ (Screens, ViewModels) │  │  (Credentials)  │  │   (Data Stores)  │  │
│  └───────────┬───────────┘  └────────┬────────┘  └────────┬─────────┘  │
│              │                       │                    │            │
│              ▼                       ▼                    ▼            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    APPLICATION LAYER                             │  │
│  │   Casos de uso coordinadores con responsabilidad única           │  │
│  │   (RegisterUseCase, SaveCapriceUseCase, SendFriendRequest...)    │  │
│  └───────────────────────────────────┬──────────────────────────────┘  │
│                                      │                                 │
│                                      ▼                                 │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                       DOMAIN LAYER                               │  │
│  │   - Modelos puros inmutables (Caprice, UserProfile, Friendship)   │  │
│  │   - Puertos / Interfaces (AuthRepository, CapriceRepository...)   │  │
│  │   - Reglas y Validaciones (UsernameRules, Chain of Resp.)        │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Flujo 1: Gestión de Usuarios, Autenticación y Perfil

### Esquema del Flujo

```text
[ AuthScreen / Google Sign-In ]
       │
       ▼ (Validación email/pass/edad)
[ RegisterUseCase / SignInUseCase ]
       │
       ▼ (db.runTransaction)
[ Reserva atómica: usernames/{username} ──> users/{uid} ]
       │
       ▼ (Login exitoso)
[ MainActivity / CapriceApp ]
       │
       ├──> [ ProfileScreen ] (Carga perfil propio / amigos)
       │         ├── Métricas reales (dudas, resueltas, hice caso %)
       │         ├── Cuadrícula de Recuerdos (Memory grid 3x3)
       │         ├── Pestaña Estadísticas (DecisionDonutChart en Canvas + Categorías)
       │         └── ModalBottomSheet Ajustes (Privacidad, Desbloqueo, Cerrar sesión)
       │
       └──> [ AddFriendScreen (Tu gente) ]
                 ├── Buscador en tiempo real por @username
                 ├── Solicitudes entrantes (ID: minUid_maxUid)
                 ├── Menú amigo (Ver perfil, Eliminar amistad, Bloquear)
                 └── Invitar amigo (Share Sheet con @username)
```

### Reglas clave de Datos:
1. **Reserva de `@username` único:** Antes de escribir en `users/{uid}`, se valida que `usernames/{username}` no exista dentro de una transacción atómica de Firestore.
2. **Amistades:** Se identifican mediante el ID ordenado lexicográficamente (`minUid_maxUid`), evitando duplicidad de relaciones.
3. **Bloqueos bidireccionales:** Bloquear a un usuario crea `userBlocks/{blockerId}/blockedUsers/{blockedUserId}` y borra la amistad. Ambos clientes comprueban el bloqueo en ambos sentidos.

---

## 3. Flujo 2: Creación y Ciclo de Caprichos

### Esquema del Flujo

```text
[ CapriceScreen (Formulario) ]
       │
       ▼ (Chain of Responsibility)
[ Chain: NotBlankValidator ──> MinLengthValidator ──> DifferentOptionsValidator ]
       │
       ▼ (Validación superada)
[ Caprice.Builder ] ──── Construye modelo inmutable validando campos obligatorios
       │
       ▼
[ SaveCapriceUseCase ] ──> [ FirestoreCapriceRepository ]
                                       │
                                       ▼ (db.collection("caprices").add)
                       [ Persistencia en Firestore ]
                       (userId, type, question, answer1, answer2, timestamp)
                                       │
                                       ▼
                       [ Navegación inmediata a ActivePollScreen ]
```

### Patrones de Diseño aplicados:
* **Chain of Responsibility (`Validator<T>`):** Cada validador comprueba una regla (`NotBlankValidator` comprueba presencia $\to$ `MinLengthValidator` longitud mínima de 6 caracteres $\to$ `DifferentOptionsValidator` que ambas respuestas sean distintas) y delega al siguiente eslabón.
* **Builder (`Caprice.Builder`):** Construye la entidad `Caprice` asegurando que todos los invariantes se satisfacen antes de devolver la instancia inmutable.

---

## 4. Flujo 3: Votaciones, Temporizador y Notificaciones Locales

El núcleo del producto es que cada duda permanece abierta durante **exactamente 5 minutos** (`5 * 60 * 1000L = 300.000 ms`).

### Esquema del Flujo

```text
[ ActivePollScreen ] 
       │ (al publicar o abrir la pantalla)
       ▼
[ PollNotificationScheduler ] ──── Programa con AlarmManager a los +5 min
                                              │ (cuando el reloj llega a +5 min)
                                              ▼
                                   [ PollExpiredReceiver ] (BroadcastReceiver)
                                              │
                                              ▼
                                   [ PollNotificationHelper ] (NotificationManager)
                                              │
                                              ▼
                                       📲 Notificación Push
                                    (al tocarla -> ResultScreen)
```

### Ciclo de vida y Funcionamiento:
1. **`PollNotificationScheduler`:**
   * Calcula: $\text{triggerAtMillis} = \text{caprice.timestamp} + 300.000\text{ ms}$.
   * Registra una alarma con `alarmManager.setAndAllowWhileIdle(RTC_WAKEUP, ...)` para que Android despierte al dispositivo incluso en reposo (Doze mode).
2. **`PollExpiredReceiver`:**
   * `BroadcastReceiver` no exportado (`android:exported="false"`), no gasta batería ni memoria mientras la app está cerrada. Se activa en el minuto 5.
3. **`PollNotificationHelper`:**
   * Emite la notificación con canal de alta prioridad (`caprice_poll_channel`), icono de Caprichómetro y texto de la duda.
   * Asigna un `PendingIntent` que abre `MainActivity` navegando directamente a `ResultScreen` ("El veredicto").

---

## 5. Resumen de Patrones de Arquitectura Implementados

| Patrón | Dónde se aplica | Propósito |
| --- | --- | --- |
| **Ports & Adapters (Hexagonal)** | En todo el proyecto | Aísla Firebase y Android de las reglas puras del negocio. |
| **Builder** | `Caprice.Builder` | Creación segura y validada del modelo de duda. |
| **Chain of Responsibility** | `domain/validation/Validator.kt` | Validación modular y desacoplada de formularios. |
| **Factory** | `ViewModelFactory` | Creación e inyección centralizada de dependencias hacia los ViewModels. |
| **Unidirectional Data Flow (UDF)** | `StateFlow<UiState>` en ViewModels | Estado inmutable único, predecible y reactivo en Jetpack Compose. |
| **Observer** | `listenToIncomingRequests` | Actualización reactiva en tiempo real de Firestore. |
| **Alarm / Receiver** | `PollNotificationScheduler` / `PollExpiredReceiver` | Despertar exacto del sistema operativo para notificaciones de fin de tiempo. |
