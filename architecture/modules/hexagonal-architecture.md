# Arquitectura Hexagonal (Ports & Adapters) — Caprichómetro

Este documento describe la estructura en capas adoptada en Caprichómetro para Android e iOS, garantizando que el dominio del negocio permanezca desacoplado de frameworks, interfaces de usuario y SDKs de terceros.

---

## 1. Diagrama de Capas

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

## 2. Responsabilidades por Capa

| Capa | Responsabilidad | Tecnologías permitidas |
| --- | --- | --- |
| **Domain** | Reglas puras del negocio, entidades inmutables y contratos de repositorios (puertos). | Kotlin estándar / Swift estándar (sin imports de Android, UIKit, SwiftUI ni Firebase). |
| **Application** | Casos de uso (`UseCases`) que coordinan acciones unitarias delegando en los puertos. | Kotlin coroutines / Swift async-await. |
| **Infrastructure** | Implementación de repositorios, integración con Firebase (Auth, Firestore), alarmas del sistema y presentación (Jetpack Compose / SwiftUI). | SDK de Firebase, Jetpack Compose, NotificationManager, AlarmManager, UserNotifications. |

---

## 3. Patrones de Diseño Aplicados

1. **Factory (`ViewModelFactory`):** Centraliza la instanciación e inyección de casos de uso y repositorios hacia los ViewModels.
2. **Unidirectional Data Flow (UDF):** Los ViewModels exponen un `StateFlow<UiState>` inmutable que las pantallas observan reactivamente.
3. **Ports & Adapters:** Desacopla la persistencia de datos (Firestore) de las operaciones del dominio mediante interfaces puras.
