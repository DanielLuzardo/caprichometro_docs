# Arquitectura Hexagonal (Ports & Adapters) — Caprichómetro

Este documento describe la estructura en capas adoptada en Caprichómetro para Android e iOS, garantizando que el dominio del negocio permanezca desacoplado de frameworks, interfaces de usuario y SDKs de terceros, junto con una guía rápida de qué hace cada tipo de clase.

---

## 1. Diagrama de Capas y Flujo de una Petición (con función de cada pieza)

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              1. INFRASTRUCTURE LAYER (UI)                              │
│                                                                                        │
│  [ 📱 Screen.kt / View.swift — Dibuja la pantalla y reacciona a cambios de estado ]    │
│         │                                                                 ▲            │
│         │ (1. El usuario pulsa un botón)                                  │ (6. Pinta  │
│         ▼                                                                 │  el nuevo  │
│  [ ⚙️ ViewModel.kt / .swift — Guarda el estado (UiState) y lanza corrutinas ]          │
└─────────┼─────────────────────────────────────────────────────────────────┼────────────┘
          │ (2. Llama al caso de uso)                                       │ (5. Actualiza
          ▼                                                                 │  StateFlow)
┌───────────────────────────────────────────────────────────────────────────┼────────────┐
│                                2. APPLICATION LAYER                       │            │
│                                                                           │            │
│  [ 🧠 UseCase.kt / .swift — Ejecuta 1 sola acción de negocio (ej. Guardar duda) ]      │
└─────────┼─────────────────────────────────────────────────────────────────┼────────────┘
          │ (3. Invoca la interfaz sin saber si detrás hay Firebase o memoria)
          ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                  3. DOMAIN LAYER (Núcleo Puro)                         │
│                                                                                        │
│  [ 🔌 Repository.kt / .swift (Puerto) — Contrato/Interfaz que define qué datos pedir ] │
│  [ 📦 Entidades (Caprice, UserProfile, Friendship) — Modelos de datos inmutables ]     │
│  [ 🛡️ Validadores (CapriceValidators, UsernameRules) — Reglas puras sin Android/iOS ]  │
└─────────▲──────────────────────────────────────────────────────────────────────────────┘
          │ (4. Implementa la interfaz y habla con el mundo exterior)
┌─────────┼──────────────────────────────────────────────────────────────────────────────┐
│                         4. INFRASTRUCTURE LAYER (Datos y Sistema)                      │
│                                                                                        │
│  [ ☁️ Firestore*Repository — Lee y escribe documentos en Firebase Cloud Firestore ]    │
│  [ 🔐 FirebaseAuthRepository — Gestiona login, registro y sesión en Firebase Auth ]    │
│  [ 🔔 PollNotification* / UserNotifications* — Programa alarmas y avisos del móvil ]   │
│  [ 🗜️ ImageCompressor / Base64ImageStorage — Comprime fotos a WebP y pasa a Base64 ]   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. ¿Cómo se conectan todas las clases al arrancar? (Inyección Manual)

Para no depender de librerías pesadas de inyección, ambas plataformas conectan todas las piezas en una única clase fábrica al iniciar la app:

```text
[ 🚀 MainActivity.kt (Android) / CaprichometroApp.swift (iOS) — Punto de entrada de la app ]
       │
       ▼ (Instancia las fábricas de dependencias)
[ 🏭 ViewModelFactory.kt (Android) / AppComposition + CapriceComposition (iOS) ]
       ├── 1. Crea los Adaptadores de Infraestructura (Firestore*, FirebaseAuth*, Base64Image*)
       ├── 2. Inyecta esos adaptadores dentro de cada Caso de Uso (Application Layer)
       └── 3. Entrega los Casos de Uso listos a cada ViewModel (AuthViewModel, CapriceViewModel...)
```

---

## 3. Responsabilidades por Capa (Regla de Dependencia)

| Capa | ¿Qué hace exactamente? | ¿Qué tiene prohibido importar? | Ejemplo real en el proyecto |
| --- | --- | --- | --- |
| **Domain** (`domain/`) | Define **qué** es el negocio: modelos de datos inmutables, reglas de validación y las interfaces (`Repository`) de lo que necesita guardar o leer. | Prohibido importar `android.*`, `androidx.*`, `UIKit`, `SwiftUI` o `com.google.firebase.*`. | `Caprice.kt`, `UserProfile.kt`, `CapriceRepository.kt`, `CapriceValidators.kt` |
| **Application** (`application/`) | Contiene los **Casos de Uso (`UseCase`)**. Cada archivo representa una acción concreta del usuario y coordina uno o varios repositorios del dominio. | Prohibido importar UI (`Compose`/`SwiftUI`) o SDKs de Firebase/Sistema. | `SaveCapriceUseCase.kt`, `GetFriendsCapricesUseCase.kt`, `SendFriendRequestUseCase.kt` |
| **Infrastructure** (`infrastructure/` y `ui/`) | Implementa los detalles técnicos reales: pantallas visuales, `ViewModels`, consultas a Firestore, compresión de imágenes WebP y alarmas del sistema. | Nada (es la capa exterior que conoce los SDKs y frameworks). | `FirestoreCapriceRepository.kt`, `HomeScreen.kt`, `CapriceViewModel.kt`, `PollNotificationScheduler.kt` |

---

## 4. Mapa de Módulos del Proyecto

El código de Caprichómetro se divide en **4 módulos funcionales**, cada uno documentado con su propio esquema de clases:

1. [**Usuarios, Amistades y Perfil (`users-and-profile.md`)**](users-and-profile.md):
   - Login/Registro (`auth`), buscador y solicitudes de amigos (`friends`) y pantalla de perfil, recuerdos, estadísticas y ajustes (`profile`).
2. [**Creación, Fotos WebP y Feed de Caprichos (`caprices.md`)**](caprices.md):
   - Formulario de creación con validadores encadenados, compresión de fotos a WebP/Base64 y feed social de dudas de amigos (`HomeScreen`).
3. [**Temporizador de 5 Minutos y Notificaciones (`notifications.md`)**](notifications.md):
   - Alarma exacta de cierre de encuesta propia, avisos de caprichos de amigos y apertura directa de una duda por su ID al tocar la notificación.
4. [**Contrato de Datos de Firebase (`../firebase-data-contract.md`)**](../firebase-data-contract.md):
   - Estructura exacta de las colecciones `users`, `usernames`, `friendships`, `userBlocks` y `caprices` compartida por Android e iOS.
