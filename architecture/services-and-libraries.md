# Servicios y librerías — Caprichómetro

Resumen de servicios externos y dependencias directas de las dos apps. Las versiones se consultan en los archivos de dependencias del proyecto; las dependencias transitivas no se duplican aquí.

## Servicios usados

| Servicio | Uso |
|---|---|
| **Firebase Authentication** | Registro e inicio de sesión con correo y Google. Android usa Credential Manager; iOS, Google Sign-In. |
| **Cloud Firestore** | Perfiles, amistades, caprichos, votos, comentarios, fotos y denuncias. El esquema común está en [`firebase-data-contract.md`](firebase-data-contract.md). |
| **Firebase App Check** | Se probó y se desactivó durante el desarrollo. Los clientes conservan el proveedor Debug durante desarrollo y Play Integrity en Android / App Attest o Device Check en iOS para distribución. |
| **Ubicación del dispositivo** | Calcula celdas aproximadas de `0,05°` y nombres de zona. Se solicita permiso de ubicación aproximada; no se guardan coordenadas GPS exactas. |
| **Capacidades del dispositivo** | Cámara y galería para elegir fotos; notificaciones locales para avisos de cierre de votación. No hay servidor backend propio. |

Los archivos de Firebase `app/google-services.json` y `GoogleService-Info.plist` son configuración local y no se incluyen en Git. En Android, `WEB_CLIENT_ID` puede configurarse en `local.properties` para Google Sign-In. No se deben copiar credenciales reales a la documentación.

## Dependencias principales

### Android

Versiones de referencia: AGP `9.4.1`, Kotlin `2.2.10`, SDK mínimo `26`.

| Librería / Artefacto | Versión | Uso | Licencia |
|---|---|---|---|
| **Jetpack Compose BOM** (`compose-bom`, `material3`, `ui`, `material-icons-core`) | `2026.02.01` | Interfaz declarativa Material 3 e iconos vectoriales | Apache 2.0 |
| **AndroidX Core KTX / Activity Compose / Lifecycle** | `1.19.1` / `1.13.0` / `2.11.0` | Ciclo de vida, permisos y entrada Compose | Apache 2.0 |
| **AndroidX ExifInterface** | `1.3.7` | Corrección de rotación EXIF en fotos | Apache 2.0 |
| **Credentials & GoogleID** (`credentials`, `googleid`) | `1.6.0` / `1.1.1` | Inicio de sesión con Google Sign-In | Apache 2.0 |
| **Firebase Auth / Firestore / App Check** | `22.3.1` / `27.1.0` / `18.0.0` | Autenticación, BD en tiempo real y seguridad | Apache 2.0 |
| **Coil Compose** (`io.coil-kt:coil-compose`) | `2.6.0` | Carga asíncrona y caché de imágenes | Apache 2.0 |
| **Kotlinx Coroutines** (`play-services`, `test`) | `1.7.3` | Concurrencia estructurada y pruebas | Apache 2.0 |
| **AndroidX WorkManager** (`work-runtime-ktx`) | `2.10.0` | Trabajo diferido en segundo plano | Apache 2.0 |
| **Desugar JDK Libs** (`desugar_jdk_libs`) | `2.0.4` | API `java.time` en Android 8+ (API 26+) | GPLv2 w/ Classpath Exception |
| **JUnit 5 / AssertJ / MockK / Compose UI Test** | `5.10.1` / `3.24.2` / `1.13.8` | Suite de pruebas unitarias e instrumentadas | EPL 2.0 / Apache 2.0 |

La fuente de versiones es `Caprichometro-Android/gradle/libs.versions.toml` y la configuración del módulo `app`.

### iOS

| Dependencia | Versión fijada | Uso | Licencia |
|---|---:|---|---|
| Firebase Apple SDK | `13.1.1` | Authentication, Firestore y App Check | Apache 2.0 |
| Google Sign-In iOS SDK | `10.1.0` | Inicio con Google | Apache 2.0 |

Las versiones fijadas están en `Caprichometro.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`. SwiftUI, Swift Concurrency, Core Location y UserNotifications forman parte de las plataformas de Apple; no son paquetes externos del proyecto.

## Recursos

La interfaz usa Material Icons y dibujos propios en Android, SF Symbols en iOS y el logotipo de Caprichómetro. Las licencias y versiones deben actualizarse desde los archivos de dependencias de cada app, que son la fuente de verdad.
