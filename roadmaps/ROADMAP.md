# 🗺️ Hoja de Ruta — Caprichómetro (Android e iOS)

Estado global del proyecto, sincronización entre plataformas y planificación de próximas tareas tras la entrega del **4 de noviembre de 2026**.

---

## 📊 1. Comparativa de Estado y Paridad

| Funcionalidad | Android (Adrián) | iOS (Daniel) | Estado |
| :--- | :---: | :---: | :---: |
| **Autenticación, Registro y `@username` único** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Gestión de Amistades en Tiempo Real** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Optimización y Compresión WebP (800 px / 75%)** | ✅ `ImageCompressor` | ✅ `SDWebImageWebPCoder` | 🟢 Paridad total |
| **Almacenamiento Base64 a 0€ (Sin tarjeta / Spark)** | ✅ Guardado en `imageUrl` | ✅ Guardado en `imageUrl` | 🟢 Paridad total |
| **Visualización fluida (Anti-parpadeo de imagen)** | ✅ `LruCache` + `remember` | ✅ `CapriceImageView` | 🟢 Paridad total |
| **Feed Social de Inicio (`Home`)** | ✅ 20 dudas recientes | ✅ 20 dudas recientes | 🟢 Paridad total |
| **Cámara Nativa (Disparo directo)** | ⏳ Solo PhotoPicker | ✅ Cámara + Galería | 🟡 Pendiente en Android |
| **Avisos de "Tu amigo @usuario ha creado una duda"** | ⏳ Pendiente | ⚠️ Observador en primer plano | 🟡 Pendiente en Android |
| **Pantalla de Perfil e Historial de Recuerdos** | ✅ Cuadrícula 3 columnas | ⏳ Pendiente | 🟡 Pendiente en iOS |
| **Estadísticas de Decisiones en Canvas** | ✅ Gráficos donut y tipos | ⏳ Pendiente | 🟡 Pendiente en iOS |
| **Pantalla de Veredicto / Resultados (`ResultScreen`)** | ✅ Interactiva | ⏳ Pendiente | 🟡 Pendiente en iOS |
| **Alarma exacta en reposo / App cerrada** | ✅ `AlarmManager` + Receiver | ⚠️ Solo `UserNotifications` | 🟡 Pendiente en iOS |
| **Desbloqueo de Usuarios y Borrado de Cuenta** | ✅ Ajustes > Privacidad | ⏳ Pendiente | 🟡 Pendiente en iOS |
| **Compartir Invitación con Share Sheet** | ✅ Nativo con `@username` | ⏳ Pendiente | 🟡 Pendiente en iOS |
| **Persistencia de Votos en Tiempo Real** | ⏳ Fase 5 | ⏳ Fase 5 | ⚪ Próxima fase conjunta |

---

## 🚀 2. Fases del Proyecto

```text
Fase 1: Autenticación y Cuentas ───────────► [ ✅ COMPLETADA (Android e iOS) ]
Fase 2: Amistades y "Tu gente" ────────────► [ ✅ COMPLETADA (Android e iOS) ]
Fase 3: Caprichos, Feed Social y Fotos ────► [ 🟡 FASE ACTUAL — Paridad al 90% ]
Fase 4: Perfil, Recuerdos y Ajustes ───────► [ 🚀 Android listo / ⏳ Pendiente iOS ]
Fase 5: Votaciones en Tiempo Real ─────────► [ ⏳ Siguiente hito conjunto ]
Fase 6: Notificaciones Push Remotas (FCM) ──► [ ⏳ Futura fase ]
```

---

## 🎯 3. Tareas Pendientes para Paridad Total

### 🤖 Pendientes en Android (Adrián)

1. **📷 Captura con la Cámara Nativa (`TakePicture`):**
   - Configurar `FileProvider` en `AndroidManifest.xml` con `res/xml/file_paths.xml`.
   - Selector dual al pulsar *"Añadir foto"* en `CapriceScreen.kt` (*Hacer foto con la cámara* vs *Elegir de la galería*).
   - Pasar la foto resultante por `ImageCompressor` (WebP 800 px, 75%).
2. **🔔 Aviso de nueva duda de amigos:**
   - Detectar cuando un amigo aceptado publica una duda nueva y emitir un aviso local: *"¡Tu amigo @username tiene una duda!"* para que el usuario pueda entrar a opinar antes de los 5 minutos.
3. **⏱️ Ajuste fino de tiempo restante en Feed:**
   - Añadir en la tarjeta del feed el tiempo restante explícito (*"Quedan 3 min"*, *"Cerró hace 5 min"*).

### 🍎 Pendientes en iOS (Daniel)

1. **👤 Pantalla de Perfil e Historial propio (`ProfileView`):**
   - Cuadrícula de 3 columnas de recuerdos con fotos WebP y apertura de detalle.
   - Vista de perfil de amigos en modo visitante (ocultando opciones privadas).
2. **📊 Pantalla de Estadísticas:**
   - Gráfico donut (*"Hice caso a mis amigos en X de Y dudas"*) y desglose de categorías.
3. **🏁 Pantalla de Veredicto / Resultados (`ResultView`):**
   - Vista que se muestra tras expirar los 5 minutos con los resultados del veredicto.
4. **⚙️ Ajustes completos de Privacidad y Cuenta:**
   - Desbloqueo de usuarios bloqueados en tiempo real.
   - Borrado permanente de cuenta (liberación atómica del username en Firestore y Auth).
5. **🤝 Compartir Invitación nativa:**
   - Hoja del sistema (`ShareLink` / `UIActivityViewController`) para invitar con `@username`.

---

## 🗳️ 4. Siguiente Gran Hito Conjunto: Votaciones en Tiempo Real (Fase 5)

Una vez completadas las tareas de paridad de la Fase 3 y 4, ambas plataformas abordarán la sincronización de votos:
- **Modelo de datos compartido:** Subcolección Firestore `caprices/{capriceId}/votes/{userId}` con la opción elegida (`answer1` / `answer2`).
- **Escucha en tiempo real:** Barras porcentuales que se mueven en directo en la pantalla de votación.
- **Cierre automático y veredicto:** Determinación de la opción ganadora y transición al resultado final.
