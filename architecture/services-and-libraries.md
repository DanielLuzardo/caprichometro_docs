# Servicios, Configuración, Librerías y Recursos — Caprichómetro

> Documento base alineado con la sección **«Servicios y recursos»** y los apartados **5 (Gestión y persistencia de datos)** y **6 (Desarrollo e implementación)** de la memoria PAMN.

---

## 1. Servicios externos y configuración reproducible (sin credenciales reales)

Caprichómetro opera sin servidor backend propio sobre servicios *serverless* de **Firebase** y capacidades nativas del dispositivo:

| Servicio / Capacidad | Uso en la app | Configuración requerida (local) |
|---|---|---|
| **Firebase Authentication** | Registro/login Email + Google Sign-In (`Credential Manager` en Android). | `app/google-services.json` (Android) / `GoogleService-Info.plist` (iOS) excluidos de Git; `WEB_CLIENT_ID` opcional en `local.properties`. |
| **Cloud Firestore** | Colecciones `users`, `usernames`, `friendships`, `caprices` (+ subcolecciones `votes` y `media`). | Reglas de seguridad (`firestore.rules`) e índices compuestos: `(userId ASC, timestamp DESC)` y `(nearbyCell ASC, timestamp DESC)` en `caprices`. |
| **Firebase App Check** | Protección de peticiones frente a clientes no autorizados (`Debug` en desarrollo, `Play Integrity` en Release Android; `AppAttest` / `DeviceCheck` en iOS). | Token debug registrado en consola Firebase durante desarrollo. |
| **Ubicación y Geocodificación** | Cálculo de celdas aproximadas de `0,05°` (`ACCESS_COARSE_LOCATION` / `kCLLocationAccuracyKilometer`) y nombre de zona (`Geocoder` / `CLGeocoder`). | Permiso de ubicación aproximada en tiempo de ejecución; nunca se suben coordenadas exactas. |
| **Notificaciones y Cámara** | Avisos locales al vencer los 5 minutos (`AlarmManager` / `UserNotifications`) y captura/selección de foto WebP. | Permisos `CAMERA` y `POST_NOTIFICATIONS` declarados en `AndroidManifest.xml`. |

### 1.1 Ejemplo de configuración local (sin secretos)

**`local.properties` (Android, raíz del proyecto):**
```properties
sdk.dir=/ruta/a/Android/Sdk
WEB_CLIENT_ID=000000000000-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com
```

**`app/google-services.json` (plantilla de estructura usada en CI sin credenciales):**
```json
{
  "project_info": {
    "project_number": "000000000000",
    "project_id": "caprichometro-ci-stub"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "1:000000000000:android:0000000000000000000000",
        "android_client_info": { "package_name": "com.example.caprichometro" }
      },
      "oauth_client": [],
      "api_key": [{ "current_key": "CI-STUB-KEY" }]
    }
  ],
  "configuration_version": "1"
}
```

---

## 2. Librerías, versiones y licencias

### 2.1 Android (`gradle/libs.versions.toml` · AGP `9.4.1` · Kotlin `2.2.10` · SDK `26–37` · Java `11`)

| Librería / Artefacto | Versión | Uso | Licencia |
|---|---|---|---|
| **Jetpack Compose BOM** (`compose-bom`, `material3`, `ui`, `material-icons-core`) | `2026.02.01` | Interfaz declarativa Material 3 e iconos vectoriales | Apache 2.0 |
| **AndroidX Core KTX / Activity Compose / Lifecycle** | `1.19.1` / `1.13.0` / `2.11.0` | Ciclo de vida, permisos y entrada Compose | Apache 2.0 |
| **AndroidX ExifInterface** | `1.3.7` | Corrección de rotación EXIF en fotos | Apache 2.0 |
| **Credentials & GoogleID** (`credentials`, `googleid`) | `1.6.0` / `1.1.1` | Inicio de sesión con Google Sign-In | Apache 2.0 |
| **Firebase Auth / Firestore / App Check** | `22.3.1` / `27.1.0` / `18.0.0` | Autenticación, BD en tiempo real y seguridad | Apache 2.0 |
| **Coil Compose** (`io.coil-kt:coil-compose`) | `2.6.0` | Carga asíncrona y caché de imágenes | Apache 2.0 |
| **Kotlinx Coroutines** (`play-services`, `test`) | `1.7.3` | Concurrencia estructurada y pruebas | Apache 2.0 |
| **Desugar JDK Libs** (`desugar_jdk_libs`) | `2.0.4` | API `java.time` en Android 8+ (API 26+) | GPLv2 w/ Classpath Exception |
| **JUnit 5 / AssertJ / MockK / Compose UI Test** | `5.10.1` / `3.24.2` / `1.13.8` | Suite de pruebas unitarias e instrumentadas | EPL 2.0 / Apache 2.0 |

### 2.2 iOS (`caprichometro_ios`)
- `[COMPLETAR POR EL EQUIPO: añadir versión exacta de Xcode, deployment target de iOS y versiones SPM de Firebase iOS SDK / GoogleSignIn]`.

---

## 3. Recursos gráficos y fuentes consultadas

- **Recursos gráficos:** Iconografía estándar de Material Icons (`material-icons-core`), iconos vectoriales propios dibujados en Compose `Canvas` (`CameraNavIcon`, `GridTabIcon`, `StatsBarTabIcon`, `DecisionDonutChart`) / SF Symbols en iOS y logotipo propio de la aplicación (`ic_caprichometro_logo`).
- **Fuentes y documentación oficial consultada:**
  - Documentación oficial de Android Developers (Jetpack Compose, Semantics/Accessibility, Credential Manager).
  - Documentación oficial de Firebase (Authentication, Cloud Firestore Security Rules & Indexes, App Check).
  - Documentación oficial de Apple Developer (SwiftUI, Swift Concurrency, UserNotifications, CoreLocation).
  - W3C WAI — *WCAG 2.2* y *WCAG2ICT* (criterios de contraste y accesibilidad móvil).
