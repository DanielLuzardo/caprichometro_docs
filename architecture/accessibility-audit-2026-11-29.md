# Informe de Accesibilidad y Usabilidad Técnica — Caprichómetro

> **Estado Android:** 🟢 Remediación verificada con Google Accessibility Test Framework (`7/7` pantallas/modales en Samsung `SM-A536B`, Android 16, el 4 de diciembre de 2026; `WcagContrastVerificationTest` y `lintDebug` con `0` errores).
> **Estado iOS:** 🟢 Auditoría automatizada de ejecución superada (`7/7` escenarios XCTest, `0` fallos) en iPhone 12 físico con iOS 27.2.1 y en simulador iOS 27.2, el 5 de diciembre de 2026. El alcance y los comandos están en [`testing/test-plan.md`](../testing/test-plan.md#8-auditoría-automatizada-de-accesibilidad-ios-5-de-diciembre-de-2026).
> **Plataforma y alcance del análisis detallado de este documento:** revisión estática y remediación de Android en `app/src/main/java/com/example/caprichometro/infrastructure/ui/` (43 ficheros), incluyendo prioridades 1 y 2 y `CaprichometroTheme`, verificadas con `WcagContrastVerificationTest`, compilación de aserciones `Semantics` y `lintDebug` (`0` errores). La suite iOS evalúa controles de siete escenarios en ejecución, pero no es una revisión estática equivalente. Ninguna de las dos auditorías automáticas constituye por sí sola una declaración completa de conformidad WCAG ni sustituye pruebas manuales con TalkBack o VoiceOver.
> **Fecha:** 29 de noviembre de 2026
> **Marco técnico:** guía WCAG2ICT para interpretar criterios WCAG en software nativo; guías Android/Material de objetivos táctiles de `48×48 dp`; Jetpack Compose `Semantics` / TalkBack; cálculo de luminancia relativa sRGB (`4.5:1` texto normal y `3:1` texto grande o información visual no textual cuando el criterio aplica).

## Cómo interpretar los hallazgos

- Este documento es una **auditoría estática preliminar**, no una declaración de conformidad WCAG. Los estados y prioridades son hipótesis de revisión derivadas del código; deben confirmarse con TalkBack, escalado de texto y medición de objetivos táctiles en la app en ejecución.
- **Tamaño táctil:** `48×48 dp` es la recomendación de Android/Material. No equivale a un umbral WCAG AA. WCAG 2.2, criterio 2.5.8 (AA), establece `24×24 CSS px` con excepciones como espaciado; el criterio 2.5.5 (AAA) establece `44×44 CSS px`. No se deben equiparar `dp` y `CSS px` sin medir la interfaz aplicable. En Compose, el tamaño visual de un `Modifier.size()` tampoco demuestra por sí solo el área táctil efectiva: algunos componentes o el sistema pueden ampliar el objetivo. Hay que medirlo y comprobar que no se solapa con controles vecinos.
- **Contraste:** los ratios de la matriz son mediciones de pares de colores. Un ratio bajo solo implica un fallo WCAG cuando el texto, borde o gráfico es información necesaria para reconocer el control, su estado o el contenido. No todo borde necesita `3:1` si el control ya se reconoce por texto, icono o contexto; los controles inactivos están exentos de los requisitos de contraste citados. Por tanto, la matriz es una lista de pares a revisar en contexto, no una lista automática de incumplimientos.
- WCAG se diseñó para contenido web. WCAG2ICT es la guía informativa del W3C para aplicar sus criterios a software no web, incluidas las apps móviles; la evaluación debe combinarla con las recomendaciones de accesibilidad de Android.

Referencias: [WCAG2ICT](https://www.w3.org/WAI/standards-guidelines/wcag/non-web-ict/), [WCAG 2.2, tamaño mínimo AA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum), [tamaño mejorado AAA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced), [contraste no textual](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast), [contraste mínimo](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum), [objetivos táctiles Compose](https://developer.android.com/develop/ui/compose/accessibility/api-defaults).

### Preguntas abiertas para acordar en equipo (Android e iOS)
1. **Alcance inicial de la remediación:** empezar solo con **Prioridad 1** (semántica esencial, objetivos táctiles que no alcancen la recomendación de Android tras medir su área efectiva y contrastes aplicables) o incluir también **Prioridad 2** (`label` persistente en `OutlinedTextField`, `liveRegion`, `heading()` y evitar lecturas duplicadas de avatar).
2. **Estética de bordes e inputs:** decidir qué bordes son necesarios para identificar controles o estados. Ajustar los que sí lo sean; no subir todos los bordes de forma global basándose solo en su ratio.
3. **Etiquetas en formularios (`AuthScreen` y `CapriceScreen`):** usar `label` nativo dentro del `OutlinedTextField` o conservar el título fuera del recuadro vinculándolo por `semantics`/`contentDescription` para no cambiar la estética actual.
---

## 1. Metodología y Estructura Evaluada

Se ha auditado la capa de presentación completa en Android contrastando cada campo y control frente a los 4 principios **POUR**:
- **Perceptible:** alternativas textuales (`contentDescription`, ocultación de emojis/iconos redundantes), contraste cromático (`1.4.3`), contraste no textual de bordes y pistas (`1.4.11`), soporte de escalado tipográfico (`sp`) sin truncamientos (`1.4.4`).
- **Operable:** áreas táctiles contrastadas con la recomendación Android de `48×48 dp` y con WCAG 2.2 según su criterio, unidad y excepciones; teclado (`ImeAction`, `Enter`), gestos alternativos (`2.5.1`), encabezados navegables (`heading()`), tiempo suficiente / lectura sin cierres bruscos (`2.2.1`).
- **Comprensible:** etiquetas persistentes (`label` en `OutlinedTextField`), consistencia visual de iconos (`3.2.4`), identificación clara de errores y sugerencias (`3.3.1`, `3.3.2`).
- **Robusto:** roles semánticos (`Role.Tab`, `Role.RadioButton`, `Role.Button`, `Role.Switch`, `Role.Checkbox`), estados (`selected`, `stateDescription`), regiones vivas (`liveRegion` para errores y cambios dinámicos, `4.1.3`), compatibilidad con tema/accesibilidad del sistema.

---

## 2. Resumen Ejecutivo de Puntos Fuertes vs. Debilidades Globales

### Lo que ya está bien resuelto en toda la app
- **Escalado de texto (`sp`):** el 100 % de los textos y `lineHeight` usan `.sp` (sin `.dp` en tipografía).
- **Contraste principal en modo oscuro:** blanco `#FFFFFF` (`16.67–19.44:1`), lima `#D4FF00` (`14.37–16.75:1`), `#B8E636` (`11.44–13.34:1`), negro sobre lima (`14.41–18.35:1`), texto secundario `#9E9EA4` / `#AAAAAA` (`5.36–8.37:1`) y banners de error con texto `#FF8A8A` / `#FFB4B4` (`7.52–10.0:1`) cumplen holgadamente WCAG AA.
- **Soporte de teclado en `AuthScreen` y `AddFriendScreen`:** `imePadding()`, `windowSoftInputMode="adjustResize"`, `ImeAction.Next/Done/Search` y manejo de `Key.Enter`.
- **Controles clave a tamaño completo:** botones principales CTA (`50–52 dp`), botón Atrás de `ActivePollScreen`/`ResultScreen` (`48 dp`), `OfflineStatusBanner` con texto de alto contraste (`9.33–11.51:1`), orientación libre en `AndroidManifest.xml`.

### Debilidades iniciales detectadas y estado tras la remediación
1. **✅ Corregido — `semantics { heading() }`:** añadidos encabezados semánticos en títulos de pantalla, secciones y hojas modales.
2. **✅ Corregido — Objetivos táctiles `≥ 48×48 dp`:** ampliadas las áreas interactivas con `defaultMinSize(minHeight = 48.dp)` / `IconButton(size(48.dp))` en barra inferior, `HomeScreen`, `CapriceScreen`, `AddFriendScreen`, `ActivePollScreen`, `ResultScreen`, `ProfileScreen` y hojas modales.
3. **✅ Corregido — Inputs y etiquetas:** vinculadas etiquetas y `contentDescription` / `label` persistentes en formularios.
4. **✅ Corregido — Roles y estados (`Role.Tab`, `Role.RadioButton`, `Role.Switch`, `Role.Checkbox`, `selected`):** añadidos en navegación, tabs, categorías, opciones de encuesta, selector de idioma y switches.
5. **✅ Corregido — Contrastes sRGB:** ajustados bordes (`#65656E`), badges (`#C62828`), acciones rojas (`#FF6B6B`), pistas del donut (`#686D5B`), scrims y texto secundario; verificado con `WcagContrastVerificationTest` (**BUILD SUCCESSFUL**).
6. **✅ Corregido — Regiones vivas (`liveRegion`):** añadidas en errores inline, `OfflineStatusBanner`, preparación GPS, rectificación de voto, porcentajes y paginación.
7. **✅ Corregido — Lecturas dobles y sellos:** `UserAvatar(decorative = true)` y descripciones accesibles en sellos de `MemoryCard` y `DecisionDonutChart`.

---

## 3. Auditoría Detallada Pantalla por Pantalla y Campo a Campo

### 3.1. Tema Global y Barra Inferior (`theme/` y `app/`)

| Elemento / Campo | Ubicación | Estado | Hallazgo técnico y criterio WCAG / POUR |
|---|---|---|---|
| **Tema y Tipografía (`CaprichometroTheme`, `Typography`)** | ``Theme.kt`` (`ui/theme/Theme.kt#L37-L57`), ``CapriceApp.kt`` (`ui/app/CapriceApp.kt#L302-L305`) | ⚠️ Mejorable | **Robusto / Perceptible (1.4.3, 1.4.4):** `CapriceApp` envuelve en `MaterialTheme()` genérico ignorando `CaprichometroTheme` y `Typography` (`Type.kt`). Todos los colores van hardcodeados en oscuro sin tema adaptativo ni alto contraste del sistema. |
| **Botones barra inferior (Inicio, Cámara, Perfil)** | ``CapriceApp.kt`` (`ui/app/CapriceApp.kt#L692-L735`) | 🔴 Fallo | **Operable (tamaño del objetivo) / Robusto (4.1.2, 1.3.1):** Los 3 `Box` usan `.size(44.dp)` (**< 48 dp**) y `.clickable` en lugar de `Role.Tab` + `selected` + `selectableGroup()`. TalkBack no anuncia cuál está seleccionado. |
| **Icono central `CameraNavIcon` (`Canvas`)** | ``CapriceApp.kt`` (`ui/app/CapriceApp.kt#L715-L765`) | 🔴 Fallo | **Perceptible (1.1.1):** `Canvas(size(25.dp))` pulsable **sin `contentDescription`**. TalkBack lo anuncia como botón sin etiqueta. |

---

### 3.2. Autenticación (`auth/AuthScreen.kt`)

| Elemento / Campo | Ubicación | Estado | Hallazgo técnico y criterio WCAG / POUR |
|---|---|---|---|
| **Título `"Caprichómetro"`** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L148-L153`) | ⚠️ Mejorable | **Perceptible / Operable (1.3.1, 2.4.6):** Falta `semantics { heading() }`. |
| **Pestañas Iniciar sesión / Registrarse (`AuthTab`)** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L162-L184`), `L428-L456` (`ui/auth/AuthScreen.kt#L428-L456`) | 🔴 Fallo | **Robusto (4.1.2, 1.3.1):** `Column.clickable` sin `role = Role.Tab`, sin `selected = isSelected`, y `Row` sin `selectableGroup()`. |
| **Campo `Username` (`OutlinedTextField`)** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L189-L209`) | 🔴 Fallo | **Comprensible / Perceptible (3.3.2, 1.4.11, 2.1.1):** Solo `placeholder` (sin `label`); `leadingIcon` ruidoso con texto duplicado; borde sin foco `#1E1E1E` sobre `#121212` = **1.12:1** (**< 3:1**); `ImeAction.Next` salta al `Email` saltándose `Birthday`. |
| **Campo `Birthday` + `BirthdayPickerDialog`** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L213-L242`), `L583-L584` (`ui/auth/AuthScreen.kt#L583-L584`) | 🔴 Fallo | **Robusto / Perceptible (4.1.2, 1.4.11, 1.4.4):** `Box.clickable` envuelve `OutlinedTextField(enabled = false)` → TalkBack lo lee como **campo deshabilitado** sin `Role.Button` ni `onClickLabel`. Borde `#2A2A2A` / `#1E1E1E` sobre `#121212` = **1.31:1 / 1.12:1**. Fechas deshabilitadas en picker (`#55555C` sobre `#1E1E1E`) = **2.25:1**. `headline` del picker con `maxLines = 1` puede truncar al escalar fuente. |
| **Campo `Email` (`OutlinedTextField`)** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L247-L270`) | ⚠️ Mejorable | **Comprensible / Perceptible (3.3.2, 1.4.11, 3.2.4):** Sin `label`; `leadingIcon` usa icono `Person` en vez de correo y añade nodo descriptivo extra; borde sin foco `#1E1E1E` sobre `#121212` = **1.12:1**. *(Bien: `KeyboardType.Email` + `ImeAction.Next`.)* |
| **Campo `Password` + Toggle ojo** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L274-L315`) | ⚠️ Mejorable | **Comprensible / Perceptible (3.3.2, 1.4.11):** Sin `label`; borde sin foco **1.12:1**; `leadingIcon` duplicado. *(Bien: botón ver/ocultar en `IconButton` estándar ≥ 48 dp con `contentDescription` dinámico y `ImeAction.Done`.)* |
| **Banner inline de error** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L317-L333`), `L109-L113` (`ui/auth/AuthScreen.kt#L109-L113`) | ⚠️ Mejorable | **Robusto (4.1.3):** Sin `liveRegion = LiveRegionMode.Assertive` para anunciar errores de forma automática en TalkBack; se superpone con `Toast.LENGTH_LONG`. *(Bien: contraste `#FF8A8A` sobre `#2B1618` = **7.52:1**.)* |
| **Botón Entrar / Crear cuenta (cargando)** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L342-L353`) | 🔴 Fallo | **Perceptible (1.4.11) / Robusto (4.1.2):** En `isSubmitting`, el `CircularProgressIndicator(Color.Black)` sobre `Color.DarkGray` (`#444444`) tiene **2.12:1** (**< 3:1**) y carece de etiqueta de carga. *(Bien: altura `50.dp`.)* |
| **Enlace cambiar Login ↔ Registro** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L371-L379`) | 🔴 Riesgo a validar | **Operable (tamaño del objetivo):** `Text.clickable` sin padding ni `minimumInteractiveComponentSize` (~`19–22 dp` visuales), sin `Role.Button`. Medir el área efectiva: solo habría fallo de WCAG 2.5.8 AA si queda por debajo de `24×24 CSS px` y no cumple una excepción de espaciado u otra; `48×48 dp` sigue siendo la recomendación Android/Material. |
| **Botón Continuar con Google y Términos** | ``AuthScreen.kt`` (`ui/auth/AuthScreen.kt#L402-L423`) | ⚠️ Mejorable | **Perceptible / Comprensible (1.4.11):** Borde `#2A2A2A` sobre `#121212` = **1.31:1**; texto términos sin acción interactiva. |

---

### 3.3. Inicio y Feed Social (`home/`)

| Elemento / Campo | Ubicación | Estado | Hallazgo técnico y criterio WCAG / POUR |
|---|---|---|---|
| **Cabecera: Avatar propio (`OwnHomeAvatarButton`)** | ``HomeScreen.kt`` (`ui/home/HomeScreen.kt#L537-L590`) | 🔴 Fallo | **Operable / Perceptible (tamaño del objetivo, 1.1.1, 4.1.2):** `.size(46.dp)` (< `48 dp`); `combinedClickable` sin `onClickLabel` ni `onLongClickLabel`; `Canvas` de anillo 5 min no expone tiempo restante; `UserAvatar` hijo genera lectura redundante. |
| **Cabecera: Título `Caprichómetro`** | ``HomeScreen.kt`` (`ui/home/HomeScreen.kt#L265-L274`) | ⚠️ Mejorable | **Perceptible / Operable (1.3.1, 2.4.6):** Sin `semantics { heading() }`. |
| **Cabecera: Botón Amigos + Badge rojo** | ``HomeScreen.kt`` (`ui/home/HomeScreen.kt#L593-L635`) | 🔴 Fallo | **Operable / Perceptible / Robusto (tamaño del objetivo, 1.4.3, 4.1.2):** `Box(44.dp)` / `IconButton(40.dp)` (< `48 dp`); badge `#FFFFFF` (`10.sp`) sobre `#E53935` = **4.23:1** (**< 4.5:1**); `cdText` no anuncia `pendingRequestsCount`. |
| **Pestañas `Amigos` / `General` (`HomeFeedTabBar`)** | ``HomeFeedHeaderAndBanners.kt`` (`ui/home/HomeFeedHeaderAndBanners.kt#L121-L171`) | 🔴 Fallo | **Operable / Robusto (tamaño del objetivo, 1.3.1, 4.1.2):** `Box.clickable` de ~`36 dp` de alto (< `48 dp`), sin `Role.Tab`, sin `selected`, y contenedor sin `selectableGroup()`. |
| **Banner de ubicación en Amigos + botón `X`** | ``HomeFeedHeaderAndBanners.kt`` (`ui/home/HomeFeedHeaderAndBanners.kt#L72-L116`) | 🔴 Fallo | **Operable / Perceptible (tamaño del objetivo, 1.4.4):** `IconButton` cerrar forzado a `24.dp` (**24×24 dp < 48 dp**); texto a `12.sp` con `maxLines = 2, Ellipsis`. |
| **Estados vacío / permisos / error (`HomeScreen`)** | ``HomeScreen.kt`` (`ui/home/HomeScreen.kt#L351-L485`), ``HomeFeedHeaderAndBanners.kt`` (`ui/home/HomeFeedHeaderAndBanners.kt#L203-L320`) | ⚠️ Mejorable | **Robusto / Perceptible (4.1.3, 1.1.1, 2.4.6):** Errores sin `liveRegion`; emojis `"📍"`, `"🧭"`, `"🌍"`, `"👀"` expuestos en TalkBack; títulos sin `heading()`; en `L522` (`ui/home/HomeScreen.kt#L522`) `"Foto de la duda"` hardcodeado sin `stringResource`. |
| **Tarjeta de capricho (`CapriceFeedCard`)** | ``CapriceFeedCard.kt`` (`ui/home/CapriceFeedCard.kt#L96-L397`) | 🔴 Fallo | **Operable / Perceptible / Robusto (tamaño del objetivo, 1.1.1, 1.4.4, 4.1.2):** Fila del autor clickable de ~`42 dp` (< `48 dp`) sin `Role.Button`/`onClickLabel`; tarjeta sin `onClickLabel`; imagen usa `caprice.question` duplicando texto y no avisa que amplía; emojis `"🛍️"/"🎉"/"🏆"` leídos literalmente; mini-avatares (`18.dp`) leen `"Avatar de ..."` o inicial uno a uno antes del porcentaje; `maxLines = 1/2` con `Ellipsis`. |
| **Divisor `> 50 km` y Paginación (`HomeFeedList`)** | ``HomeFeedList.kt`` (`ui/home/HomeFeedList.kt#L149-L222`) | ⚠️ Mejorable | **Perceptible / Robusto (1.3.1, 2.4.6, 4.1.3):** Cabecera sin `heading()`; pie de paginación sin `liveRegion` al cargar más. |
| **Sheet de comentarios (`HomeFeedCommentsPreview`)** | ``HomeFeedCommentsPreview.kt`` (`ui/home/HomeFeedCommentsPreview.kt#L158-L272`) | 🔴 Fallo | **Operable / Comprensible (tamaño del objetivo, 3.3.2, 2.1.1):** Título sin `heading()`; campo sin `label`, ni `ImeAction.Send`, ni `KeyboardActions`; botón enviar `IconButton` de `46.dp` (< `48 dp`); avatar `30.dp` lee inicial redundante. |
| **Hoja visitante de autor (`GeneralAuthorProfileSheet`)** | ``GeneralAuthorProfileSheet.kt`` (`ui/home/GeneralAuthorProfileSheet.kt#L60-L103`) | ⚠️ Mejorable | **Robusto / Perceptible (2.4.6, 4.1.3, 1.1.1):** `@username` sin `heading()`; `requestError` sin `liveRegion`; inicial del avatar sin ocultar junto al nombre. *(Bien: botón acción de `50.dp`.)* |

---

### 3.4. Creación de Capricho (`caprice/CapriceScreen.kt` y `CapriceCreationSheets.kt`)

| Elemento / Campo | Ubicación | Estado | Hallazgo técnico y criterio WCAG / POUR |
|---|---|---|---|
| **Cabecera y títulos de sección** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L367-L383`), `L489-L690` (`ui/caprice/CapriceScreen.kt#L489-L690`) | ⚠️ Mejorable | **Perceptible / Operable (1.3.1, 2.4.6):** Sin `heading()` en título ni etiquetas de sección; no hay botón explícito de limpiar/descartar borrador. |
| **Selector tipo Compra / Plan** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L496-L547`) | 🔴 Fallo | **Robusto / Perceptible / Operable (1.4.1, 4.1.2, tamaño del objetivo):** Dos `Button` (`40 dp` por defecto, < `48 dp`) cuyo único estado seleccionado es el color; sin `Role.RadioButton` / `selected` y leen emojis literales (`"🛍️"`, `"🎉"`). |
| **Campos Pregunta, Opción A y Opción B** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L558-L637`), `L248-L291` (`ui/caprice/CapriceScreen.kt#L248-L291`) | 🔴 Fallo | **Comprensible / Perceptible / Operable (3.3.2, 1.4.11, 2.1.1, 4.1.3):** Sin `label` en `OutlinedTextField` (Opción A/B vienen pre-rellenos y el placeholder desaparece); sin `ImeAction.Next` / `KeyboardActions`; borde `#444444` sobre `#0F0F0F` = **1.97:1** (< `3:1`); sin contadores visuales/accesibles de límite `200`/`60` chars; validaciones disparan solo `Toast` sin `isError` ni texto inline. |
| **Campo Precio opcional** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L641-L681`) | 🔴 Fallo | **Perceptible / Operable (1.4.11, 3.3.2, 2.1.1, 4.1.3):** Etiqueta externa sin vincular como `label`; omite `ImeAction.Done`; borde `#444444` = **1.97:1**; error sin `liveRegion` ni `supportingText`. *(Bien: `singleLine`, `isError`, `KeyboardType.Decimal`, contraste error **6.01:1**.)* |
| **Caja Foto (añadir, cambiar y quitar)** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L693-L767`) | 🔴 Fallo | **Operable / Perceptible / Idioma (tamaño del objetivo, 1.4.11, 1.1.1, 3.1.2):** Botón `"Cambiar"` (`32 dp` de alto) y `IconButton` quitar (`32×32 dp`) **< 48 dp**; borde `#444444` sobre `#1C1C1C`/`#0F0F0F` = **1.71:1 / 1.97:1**; caja vacía sin `Role.Button`/`onClickLabel`; `"Foto seleccionada"` (`L703` (`ui/caprice/CapriceScreen.kt#L703`)) y `"Quitar foto"` (`L735` (`ui/caprice/CapriceScreen.kt#L735`)) hardcodeados en español. |
| **Sheet Fuente de Foto (`CapricePhotoSourceSheet`)** | ``CapriceCreationSheets.kt`` (`ui/caprice/CapriceCreationSheets.kt#L34-L138`) | ⚠️ Mejorable | **Perceptible / Operable (1.1.1, 2.4.6, 4.1.2):** Título sin `heading()`; filas sin `Role.Button`; **doble lectura** en Galería (`L93+99`) y Quitar foto (`L121+127`) por repetir el texto en `Icon.contentDescription`. *(Bien: altura ~`52 dp` ≥ `48 dp`.)* |
| **Bloque Duración 5 min** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L771-L784`) | ⚠️ Mejorable | **Perceptible (1.3.1):** Sin `semantics(mergeDescendants = true)` → fragmenta título y subtítulo. |
| **Selector Audiencia y `CapriceAudienceSheet`** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L788-L824`), ``CapriceCreationSheets.kt`` (`ui/caprice/CapriceCreationSheets.kt#L142-L281`) | 🔴 Fallo | **Robusto / Perceptible (4.1.2, 1.3.1, 1.1.1):** Fila audiencia sin `Role.Button`/`onClickLabel`; título del sheet sin `heading()`; cada fila de amigo tiene **doble nodo accesible** (`.clickable` en `Row` + `Checkbox` con `onCheckedChange` propio en vez de `Modifier.toggleable` unificado con `Role.Checkbox`) + `"Avatar de ..."` ruidoso. |
| **Switch "Mostrar también en General" + Ubicación** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L828-L940`) | 🔴 Fallo | **Robusto (4.1.2, 4.1.3, 1.3.1):** **`Switch` huérfano** sin `contentDescription` ni `toggleable`/`mergeDescendants` en la fila (TalkBack solo dice *"Interruptor, desactivado"*); estados de ubicación (`"Obteniendo..."`, `"✓ Zona aproximada..."`, error) sin `liveRegion`. |
| **Botón Publicar y `Card` de error** | ``CapriceScreen.kt`` (`ui/caprice/CapriceScreen.kt#L386-L476`) | ⚠️ Mejorable | **Robusto / Perceptible (4.1.3, 1.4.3):** En estado deshabilitado, `#888888` sobre `#2C2C2E` = **3.93:1** (< `4.5:1`); `CircularProgressIndicator` en envío sin etiqueta; `Card` de error sin `liveRegion`. *(Bien: botón activo `52.dp`, contraste negro sobre lima **18.1:1**.)* |

---

### 3.5. Amistades e Invitación (`friendship/AddFriendScreen.kt` e `InviteFriendBottomSheet.kt`)

| Elemento / Campo | Ubicación | Estado | Hallazgo técnico y criterio WCAG / POUR |
|---|---|---|---|
| **Botón volver y encabezados** | ``AddFriendScreen.kt`` (`ui/friendship/AddFriendScreen.kt#L128-L174`), `L478-L621` (`ui/friendship/AddFriendScreen.kt#L478-L621`) | 🔴 Fallo | **Operable (tamaño del objetivo) / Perceptible (2.4.6):** Botón Atrás forzado a **`32×32 dp`** (< `48 dp`); títulos (`Tu gente`, `SOLICITUDES`, `MIS AMIGOS`) sin `heading()`. |
| **Buscador `@username` + Sugerencias + Error inline** | ``AddFriendScreen.kt`` (`ui/friendship/AddFriendScreen.kt#L179-L325`) | 🔴 Fallo | **Operable / Comprensible / Robusto (tamaño del objetivo, 3.3.2, 4.1.3):** Sin `label` en `OutlinedTextField`; `leadingIcon` ruidoso (`"Buscar"`); indicador de carga sin descripción; **botón `X` del banner de error de `24×24 dp`** (< `48 dp`); banner de error y aparición de sugerencias/resultados sin `liveRegion`; filas de sugerencias de ~`44 dp` (< `48 dp`) sin `Role.Button`. *(Bien: `ImeAction.Search` + `Enter`/`NumPadEnter` + banner persistente.)* |
| **Tarjeta usuario encontrado + Botón `Añadir`** | ``AddFriendScreen.kt`` (`ui/friendship/AddFriendScreen.kt#L328-L468`) | 🔴 Fallo | **Operable / Robusto (tamaño del objetivo, 4.1.2, 4.1.3):** Botón **`Añadir` de `36 dp` de alto** (< `48 dp`); spinner interno sin etiqueta; área clickable del usuario sin `Role.Button`/`onClickLabel`; contador numérico de solicitudes lee solo una cifra sin contexto (`"N solicitudes"`). |
| **Solicitudes entrantes (`Aceptar` / `Rechazar`)** | ``AddFriendScreen.kt`` (`ui/friendship/AddFriendScreen.kt#L514-L606`) | 🔴 Fallo | **Operable / Comprensible (tamaño del objetivo, 2.4.6, 4.1.2):** Botón **`Aceptar` de `38 dp`** y botón **`Rechazar` de `32×32 dp`** (< `48 dp`); ninguno incluye `@username` en su descripción accesible (ambigüedad con varias solicitudes). |
| **Lista `MIS AMIGOS` + menú opciones** | ``AddFriendScreen.kt`` (`ui/friendship/AddFriendScreen.kt#L637-L731`) | 🔴 Fallo | **Operable / Perceptible / Comprensible (tamaño del objetivo, 1.4.11, 3.2.4):** Botón menú de **`32×32 dp`** (< `48 dp`) con icono `Icons.Default.Check` (inconsistente con menú `MoreVert`) y sin `@username` en descripción; fila del amigo sin `Role.Button`/`onClickLabel` y borde `#28282B` sobre `#0D0D0D`/`#1A1A1D` = ~**1.32:1** (< `3:1`). |
| **Tarjeta VIP Invitación (`InviteFriendBottomSheet`)** | ``InviteFriendBottomSheet.kt`` (`ui/friendship/InviteFriendBottomSheet.kt#L52-L225`) | 🔴 Fallo | **Operable / Robusto (tamaño del objetivo, 4.1.2, 4.1.3):** `UserAvatar` clickable de **`44 dp`** (< `48 dp`) sin `Role.Button`/`onClickLabel`; píldora de enlace copiar de ~`36–40 dp` (< `48 dp`) sin `Role.Button`; copia confirmada solo por `Toast`. *(Bien: botones Copiar/Compartir principales de `48–52 dp` y alto contraste.)* |

---

### 3.6. Votación Activa y Veredicto (`voting/`) + `PollVotersSection` + `FullScreenImageViewer`

| Elemento / Campo | Ubicación | Estado | Hallazgo técnico y criterio WCAG / POUR |
|---|---|---|---|
| **Cabecera: Título y Avatar clickable** | ``ActivePollScreen.kt`` (`ui/voting/ActivePollScreen.kt#L266-L291`), ``ResultScreen.kt`` (`ui/voting/ResultScreen.kt#L137-L162`) | 🔴 Fallo | **Operable / Comprensible (tamaño del objetivo, 3.2.4, 2.4.6):** Título sin `heading()` y en `ResultScreen` pulsar `"El veredicto"` abre perfil ajeno sin indicio; avatar clickable de **`32×32 dp`** (< `48 dp`); acción repetida en 3 nodos (título, avatar, píldora). |
| **Píldoras de autor/audiencia y ubicación** | ``ActivePollScreen.kt`` (`ui/voting/ActivePollScreen.kt#L315-L339`), ``ActivePollComponents.kt`` (`ui/voting/ActivePollComponents.kt#L88-L127`) | 🔴 Fallo | **Operable / Perceptible / Robusto (tamaño del objetivo, 1.4.11, 4.1.3):** Píldora autor clickable de ~`26–28 dp` de alto (< `48 dp`) sin `Role.Button`; bordes `#2C2C30` sobre `#0F0F0F`/`#1A1A1D` = **1.38:1 / 1.25:1** (< `3:1`); `CapriceLocationPill` no anuncia con `liveRegion` cuando pasa de `"Resolviendo…"` a lugar resuelto. |
| **Reloj cuenta atrás (`timeDisplay`) y auto-cierre** | ``ActivePollScreen.kt`` (`ui/voting/ActivePollScreen.kt#L177-L221`), `L368-L414` (`ui/voting/ActivePollScreen.kt#L368-L414`) | ⚠️ Mejorable | **Operable / Perceptible (2.2.1, 1.3.1, 4.1.2):** Sin `contentDescription` en tiempo natural (`"Quedan 4 minutos y 55 segundos"` vs `"04:55"`); actualización cada `1000 ms` sin hitos accesibles ni pausa; al vencer, cambia a `ResultScreen` tras `1200 ms` antes de permitir leer el veredicto en pantalla con TalkBack. |
| **Foto ampliable y `FullScreenImageViewer`** | ``ActivePollScreen.kt`` (`ui/voting/ActivePollScreen.kt#L468-L511`), ``FullScreenImageViewer.kt`` (`ui/components/FullScreenImageViewer.kt#L44-L161`) | 🔴 Fallo | **Operable / Perceptible / Idioma (tamaño del objetivo, 2.5.1, 1.1.1, 3.1.2):** `AsyncImage` repite `questionText`; en el visor, botón cerrar de **`42×42 dp`** (< `48 dp`), zoom solo por gestos complejos (pinch/doble tap sin botones alternativos) y 3 strings en español hardcodeados (`"Imagen ampliada"`, `"Cerrar"`, `"Doble toque para restablecer"`). |
| **Tarjetas Opción A/B (`PollOptionCard` / `ResultBar`)** | ``ActivePollComponents.kt`` (`ui/voting/ActivePollComponents.kt#L130-L236`), ``ResultComponents.kt`` (`ui/voting/ResultComponents.kt#L58-L105`) | 🔴 Fallo | **Robusto / Perceptible (4.1.2, 1.3.1, 1.4.11):** `PollOptionCard` sin `Role.RadioButton`, sin `selected = isSelectedByUser`, omite `label` A/B y porcentaje dinámico sin `liveRegion`; `ResultBar` sin `mergeDescendants` y con `"🏆"` literal; bordes `#2C2C30` = **1.25–1.38:1** (< `3:1`). |
| **Botón Rectificar, caja amarilla y errores de voto** | ``ActivePollScreen.kt`` (`ui/voting/ActivePollScreen.kt#L581-L688`) | ⚠️ Mejorable | **Robusto (4.1.3):** Caja `"RECTIFICANDO TU VOTO"` y tarjeta `Card` de error de voto carecen de `liveRegion`. |
| **Botón Ver votantes y hoja `PollVotersSheet`** | ``PollVotersSection.kt`` (`ui/components/PollVotersSection.kt#L51-L241`) | 🔴 Fallo | **Operable / Perceptible (tamaño del objetivo, 1.1.1, 2.4.6):** Botón de ~`40 dp` (< `48 dp`) sin `Role.Button`; hasta 4 mini-avatares leen `"Avatar de ..."` antes de `"Ver votantes (N)"`; título y grupos de la hoja sin `heading()`. |
| **Decisión Final (`FinalDecisionCard` / botones)** | ``ResultComponents.kt`` (`ui/voting/ResultComponents.kt#L108-L316`) | 🔴 Fallo | **Robusto / Perceptible (4.1.2, 4.1.3, 1.4.4, 1.4.11):** Sin `heading()` ni `Role.RadioButton`/`selected` en botones (usa `" ✓"` literal); borde inactivo `#4A4A50` sobre `#1A1A1D` = **1.96:1** (< `3:1`); `maxLines = 1, Ellipsis` trunca opciones largas; `LinearProgressIndicator`, confirmación y error sin `liveRegion`/`contentDescription`. |

---

### 3.7. Perfil, Recuerdos, Estadísticas y Ajustes (`profile/`)

| Elemento / Campo | Ubicación | Estado | Hallazgo técnico y criterio WCAG / POUR |
|---|---|---|---|
| **Cabecera Perfil (Atrás, Más, Volver, Ajustes)** | ``ProfileScreen.kt`` (`ui/profile/ProfileScreen.kt#L684-L761`) | 🔴 Fallo | **Operable / Perceptible (tamaño del objetivo, 2.4.6, 1.4.4):** Los 5 `IconButton` están forzados a **`36×36 dp`** (< `48 dp`); `@username` (`L698` (`ui/profile/ProfileScreen.kt#L698`)) y `displayName` (`L837` (`ui/profile/ProfileScreen.kt#L837`)) sin `heading()`; `@username` sin `maxLines`/`Ellipsis` puede chocar con los botones. |
| **Avatar Perfil + Botón `+` editar foto + Modal foto** | ``ProfileScreen.kt`` (`ui/profile/ProfileScreen.kt#L347-L429`), `L772-L830` (`ui/profile/ProfileScreen.kt#L772-L830`), `L975` (`ui/profile/ProfileScreen.kt#L975`) | 🔴 Fallo | **Operable / Perceptible / Idioma (tamaño del objetivo, 1.4.3, 1.4.11, 3.1.2):** Botón `+` de **`28×28 dp`** (< `48 dp`) con `"Editar perfil"` hardcodeado y sin `Role.Button`; `"Avatar de ..."` / `"Foto de perfil de ..."` (`L975` (`ui/profile/ProfileScreen.kt#L975`)) hardcodeados; en el modal de foto, **`"Quitar foto de perfil"` (`#E5484D` sobre `#1C1C1E`) = 4.35:1 (FALLA 4.5:1)**; drag handle `#48484A` sobre `#161616` = **1.98:1**. |
| **Estadísticas cabecera (`StatColumn`) y Bio + Diálogo Bio** | ``ProfileComponents.kt`` (`ui/profile/ProfileComponents.kt#L79-L94`), ``ProfileScreen.kt`` (`ui/profile/ProfileScreen.kt#L465-L510`) | 🔴 Fallo | **Perceptible / Robusto (1.3.1, 1.4.3, 1.4.11, 4.1.3):** `StatColumn` sin `mergeDescendants` (lee número y etiqueta por separado); placeholder de bio (`#8E8E93@0.5` sobre `#161616` = **2.32:1**, FALLA AA); borde `OutlinedTextField` `#232325` sobre `#161616` = **1.15:1** (**FALLA 3:1**); error y `CircularProgressIndicator` al guardar sin `liveRegion`/`contentDescription`. |
| **Pestañas Recuerdos / Estadísticas** | ``ProfileScreen.kt`` (`ui/profile/ProfileScreen.kt#L885-L927`) | 🔴 Fallo | **Operable / Robusto (tamaño del objetivo, 4.1.2):** Alto total **`44.5 dp`** (< `48 dp`); declaran `Role.Tab` pero **omiten `selected = (selectedTab == 0/1)`**. |
| **Carga inicial y Diálogo bloqueante** | ``ProfileScreen.kt`` (`ui/profile/ProfileScreen.kt#L634-L644`), `L980-L1008` (`ui/profile/ProfileScreen.kt#L980-L1008`) | 🔴 Fallo | **Robusto / Idioma (4.1.2, 4.1.3, 3.1.2):** `CircularProgressIndicator` de carga sin descripción; diálogo bloqueante tiene `"Eliminando cuenta..."` y `"Procesando..."` **hardcodeados en español** sin `liveRegion`. |
| **Pestaña Recuerdos (`MemoryCard`, estado vacío, paginación)** | ``ProfileMemoriesTab.kt`` (`ui/profile/ProfileMemoriesTab.kt#L69-L406`) | 🔴 Fallo Crítico | **Perceptible (1.1.1, 1.4.3, 1.4.4) / Robusto (4.1.2):**<br>1. **Sellos verde/rojo (`L352-368`) con `contentDescription = null`** → usuarios ciegos no saben si la decisión fue aceptada o rechazada; sello `"⏱️"` sin texto.<br>2. **Contrastes rotos:** texto pie `#3A3A3C` sobre `#0D0D0D` = **1.71:1**; texto blanco sobre gradientes claros sin foto sin scrim (`#D99B66`: **2.29/1.87:1**, `#D97925`: **2.97/2.28:1**, `#8C7A6B`: **3.88/2.88:1**, `#9C7A5B`: **3.71/2.77:1**).<br>3. `AsyncImage` repite título (`L273`); textos de `9–11.sp` en `aspectRatio(0.78f)` fijo; emoji `"💭"` y de categoría expuestos; botón cargar más en progreso muestra spinner mudo. |
| **Pestaña Estadísticas (`DecisionDonutChart`, Categorías, `"Ver todas"`)** | ``ProfileStatsTab.kt`` (`ui/profile/ProfileStatsTab.kt#L71-L271`) | 🔴 Fallo | **Perceptible / Operable (1.1.1, 1.4.11, tamaño del objetivo):**<br>1. **`Canvas` Donut (`L201-229`) sin descripción accesible** y pista `#2B2E24` sobre `#1C1C1E` = **1.23:1** (**< 3:1**); `"Hice caso"` y `"de mis amigos"` en nodos separados.<br>2. **Botón `"Ver todas"` de ~`24–26 dp` de alto** (< `48 dp`) sin `Role.Button`.<br>3. Título sin `heading()`; `CategoryStatItem` sin `Role.Button`/`onClickLabel`; `Row` 4 columnas rígido a escala 200%. |
| **Sheet Categorías (`ProfileCategoriesSheet`)** | ``ProfileCategoriesSheet.kt`` (`ui/profile/ProfileCategoriesSheet.kt#L70-L206`) | 🔴 Fallo | **Operable / Robusto / Perceptible (tamaño del objetivo, 4.1.2, 1.4.11):** Chips `CategoryChip` de ~`33 dp` (< `48 dp`) y sin `selected`/`Role.Tab`; drag handle `#5A5A5E` = **2.64:1**; título sin `heading()`; filas con emoji sin ocultar, sin `Role.Button` y sin `liveRegion` al filtrar. |
| **Ajustes, Idioma, Privacidad (`ProfileSettingsSheet`)** | ``ProfileSettingsSheet.kt`` (`ui/profile/ProfileSettingsSheet.kt#L69-L480`) | 🔴 Fallo Crítico | **Operable / Robusto / Perceptible (tamaño del objetivo, 4.1.2, 1.4.3, 2.1.2):**<br>1. Sin `BackHandler` para volver de Idioma/Privacidad al menú de Ajustes.<br>2. **Doble lectura en `"Cerrar sesión"`** (`Icon.contentDescription` + `Text` idénticos).<br>3. **Idioma:** opciones sin `Role.RadioButton`/`selected` (TalkBack no dice cuál está activo); botón atrás de **`32×32 dp`** (< `48 dp`).<br>4. **Privacidad:** botón atrás de **`32×32 dp`**, fila bloqueado de **`34 dp`**, botón `"Desbloquear"` de **`32 dp`** (con `"..."` mudo al cargar); **botón `"Eliminar cuenta permanentemente"` (`#E5484D` sobre `#2A1416`) = 4.43:1 (< 4.5:1)**; drag handle = **2.64:1**; títulos sin `heading()`. |

---

## 4. Tabla Comparativa de Principios POUR (Estado Actual de Caprichómetro)

| Principio POUR | Valoración | Fortalezas | Principales Brechas Detectadas |
|---|---|---|---|
| **Perceptible** | 🟠 **Buen contraste principal; hallazgos de semántica y contraste por validar** | `sp` en el 100 % de textos; alto contraste en texto principal y botones lima (`11–19:1`). | Sellos verde/rojo de `MemoryCard` sin `contentDescription` (1.1.1); donut `Canvas` e icono cámara nav bar sin descripción; pares bajos en gradientes `MemoryCard` (`1.87–3.88:1`), footer `#3A3A3C` (`1.71:1`), placeholder bio (`2.32:1`), badge Home (`4.23:1`) y botones rojos (`4.35–4.43:1`). Confirmar si cada ratio incumple según uso, tamaño, estado activo y color renderizado; revisar lecturas duplicadas, iniciales y emojis sueltos. |
| **Operable** | 🔴 **Riesgo medio-alto** | Flujo teclado/IME cuidado en `AuthScreen` y `AddFriendScreen`; navegación atrás global limpia; orientaciones libres. | Más de 20 controles declaran medidas visuales por debajo de la recomendación Android de `48×48 dp` (aprox. `20–46 dp`); falta medir áreas táctiles y su separación antes de clasificarlos. También faltan `heading()` para navegación rápida y botones alternativos al zoom por gestos (2.5.1); faltan `ImeAction.Next/Send/Done` en `CapriceScreen` y comentarios; el reloj de 1 s cambia en `1200 ms` y no tiene `BackHandler` en subhojas de Ajustes. |
| **Comprensible** | 🟠 **Cumple parcialmente** | Sistema completo ES/EN en caliente + `UiErrorTranslator`; ayudas contextuales en Compra/Plan y fechas. | `OutlinedTextField` sin `label` persistente en Auth, Creación, Comentarios y Amigos; errores de creación/amistad en `Toast`; botones de listas (`Aceptar`, `Rechazar`, menú amigo) sin `@username` en su descripción; icono `Check` usado como menú en `AddFriendScreen`; ~10 strings sueltos aún en español (`UserAvatar`, `FullScreenImageViewer`, diálogo bloqueo/eliminación `ProfileScreen`, `CapriceScreen` foto). |
| **Robusto** | 🔴 **Riesgo alto para TalkBack** | Controles nativos de Material 3 en diálogos, `DatePicker` y scroll. | Faltan roles y estados (`Role.Tab`, `Role.RadioButton`, `selected`, `toggleable`) en pestañas, chips Compra/Plan, opciones A/B, selector de idioma y fila de amigo en Audiencia; `Switch` de `General` huérfano sin texto asociado; ausencia total de `liveRegion` para errores dinámicos, progreso, `OfflineStatusBanner` y caja de rectificación. |

---

## 5. Matriz de contraste calculada (posibles criterios 1.4.3 y 1.4.11)

Fórmula sRGB: $L = 0.2126 R_{\text{lin}} + 0.7152 G_{\text{lin}} + 0.0722 B_{\text{lin}}$, $CR = (\max L + 0.05)/(\min L + 0.05)$. Como referencia WCAG AA: **texto normal `4.5:1`** y **texto grande o información visual no textual relevante `3:1`**, cuando aplica el criterio. La categoría de texto grande se define en WCAG; no se debe convertir directamente `sp` a `CSS px`.

### 5.1. Pares con ratios bajos detectados (la aplicabilidad requiere revisión)

En esta tabla, `FAIL` significa únicamente que el ratio calculado está por debajo del umbral indicado. No confirma por sí mismo un incumplimiento: hay que comprobar el color realmente renderizado, el estado activo/inactivo y si ese borde o gráfico es necesario para reconocer el control o la información. Los controles inactivos no tienen requisito de contraste en los criterios citados; los límites de un botón tampoco necesitan `3:1` si su texto, icono o contexto ya permiten identificarlo.

| Color Foreground | Color Background | Uso real en código | Ratio | Normal (≥4.5) | UI / Grande (≥3.0) |
|---|---|---|---:|:---:|:---:|
| `#1E1E1E` | `#121212` | Borde inputs sin foco (`AuthScreen.kt`) | **1.12:1** | — | **FAIL** |
| `#232325` | `#161616` | Borde `OutlinedTextField` bio (`ProfileScreen.kt:476`) | **1.15:1** | — | **FAIL** |
| `#2B2E24` | `#1C1C1E` | Pista inactiva del Donut (`ProfileStatsTab.kt:209`) | **1.23:1** | — | **FAIL** |
| `#2C2C30` | `#1A1A1D` / `#0F0F0F` | Bordes opciones y píldoras (`ActivePollComponents`, `ResultComponents`) | **1.25 / 1.38:1** | — | **FAIL** |
| `#2A2A2A` | `#121212` | Borde Birthday con texto y botón Google (`AuthScreen.kt`) | **1.31:1** | — | **FAIL** |
| `#28282B` | `#0D0D0D` / `#1A1A1D` | Borde tarjetas amigos (`AddFriendScreen.kt:650`) | ~**1.32:1** | — | **FAIL** |
| `#3A3A3C` | `#0D0D0D` | Texto pie `"Ver mis recuerdos"` (`ProfileMemoriesTab.kt:252`) | **1.71:1** | **Bajo; revisar si es texto normal activo** | **Bajo; revisar si es texto grande activo** |
| `#444444` (`DarkGray`) | `#1C1C1C` / `#0F0F0F` / `#121212` | Bordes inputs/foto (`CapriceScreen.kt`) y loader sobre `DarkGray` (`AuthScreen.kt`) | **1.75 / 1.97 / 1.92:1** | **FAIL** | **FAIL** |
| `#4A4A50` | `#1A1A1D` / `#1E1E1E` | Borde botón decisión (`ResultComponents.kt:285`) y Picker (`AuthScreen.kt`) | **1.96 / 1.89:1** | **FAIL** | **FAIL** |
| `#FFFFFF@0.70` | `#D99B66` / `#D97925` / `#9C7A5B` / `#8C7A6B` | Subtítulo `9.sp` en `MemoryCard` sin foto (`ProfileMemoriesTab.kt:313`) | **1.87 / 2.28 / 2.77 / 2.88:1** | **Bajo si está activo y transmite contenido** | **Bajo si está activo y transmite contenido** |
| `#48484A` / `#5A5A5E` | `#161616` | Drag handles en sheets de Perfil (`ProfileScreen`, `Categories`, `Settings`) | **1.98 / 2.64:1** | — | **FAIL** |
| `#000000` sobre `#444444` | — | `CircularProgressIndicator` durante el envío (`AuthScreen.kt:350`; comprobar si es información de progreso activa) | **2.12:1** | — | **Bajo; revisar contexto** |
| `#55555C` | `#1E1E1E` | Fechas inactivas en `BirthdayPickerDialog` (`AuthScreen.kt:511`) | **2.25:1** | **No exigido si están inactivas** | **No exigido si están inactivas** |
| `#8E8E93@0.5` (`#525254`) | `#161616` | Placeholder de bio (`ProfileScreen.kt:470`) | **2.32:1** | **Bajo; revisar si es texto normal activo** | **Bajo; revisar si es texto grande activo** |
| `#FFFFFF@0.95` | `#D99B66` / `#D97925` / `#9C7A5B` / `#8C7A6B` | Título tarjeta `MemoryCard` sin foto (`ProfileMemoriesTab.kt:302`) | **2.29 / 2.97 / 3.71 / 3.88:1** | **Bajo si es texto normal activo** | **Bajo en fondos con ratio <3:1** |
| `#888888` (`Gray`) | `#2C2C2E` | Texto del botón Publicar deshabilitado (`CapriceScreen.kt:445`) | **3.93:1** | **No exigido si está deshabilitado** | **No exigido si está deshabilitado** |
| `#FFFFFF` | `#E53935` | Badge contador rojo `10.sp` (`HomeScreen.kt:629`) | **4.23:1** | **FAIL** | PASS |
| `#E5484D` | `#1C1C1E` / `#2A1416` | `"Quitar foto de perfil"` (`ProfileScreen.kt:423`) y `"Eliminar cuenta"` (`ProfileSettingsSheet.kt:345`) | **4.35 / 4.43:1** | **FAIL** | PASS |

### 5.2. Referencia rápida de paleta principal sobre fondos reales (todos `PASS`)

| FG \ BG | `#0D0D0D` | `#0F0F0F` | `#121212` | `#1A1A1A` | `#1E1E1E` | `#1A1A1D` | `#2B181A` |
|---|---|---|---|---|---|---|---|
| `#FFFFFF` | 19.44:1 | 19.17:1 | 18.73:1 | 17.40:1 | 16.67:1 | 17.36:1 | 16.82:1 |
| `#D8FF52` | 16.98:1 | 16.75:1 | 16.37:1 | 15.20:1 | 14.56:1 | 15.17:1 | 14.70:1 |
| `#D4FF00` | 16.75:1 | 16.52:1 | 16.15:1 | 15.00:1 | 14.37:1 | 14.97:1 | 14.50:1 |
| `#B8E636` | 13.34:1 | 13.15:1 | 12.85:1 | 11.94:1 | 11.44:1 | 11.91:1 | 11.54:1 |
| `#FFD54F` | 13.77:1 | 13.58:1 | 13.28:1 | 12.33:1 | 11.81:1 | 12.31:1 | 11.92:1 |
| `#FFB4B4` | 11.51:1 | 11.35:1 | 11.10:1 | 10.31:1 | 9.88:1 | 10.29:1 | 9.97:1 |
| `#AAAAAA` | 8.37:1 | 8.25:1 | 8.06:1 | 7.49:1 | 7.18:1 | 7.47:1 | 7.24:1 |
| `#FF6B6B` | 7.00:1 | 6.91:1 | 6.75:1 | 6.27:1 | 6.01:1 | 6.26:1 | 6.06:1 |
| `#8E8E93` | 5.96:1 | 5.88:1 | 5.75:1 | 5.34:1 | 5.11:1 | 5.33:1 | 5.16:1 |
| `#FF5252` | 6.09:1 | 6.01:1 | 5.87:1 | 5.45:1 | 5.22:1 | 5.44:1 | 5.27:1 |

*(Nota sobre grises/verdes de referencia externa: `#71717A` y `#6B7280` están en `3.45–4.02:1` sobre oscuros [FAIL texto normal], mientras `#4CAF50` logra `6.00–6.99:1` [PASS], aunque ninguno de esos tres hex se usa actualmente en `app/src/main`.)*

---

## 6. Plan de Mejoras Priorizado (Accionable en Android)

### Prioridad 1 — Problemas de mayor impacto en TalkBack, semántica y uso
1. **Medir y mejorar áreas táctiles:** verificar en ejecución el objetivo táctil efectivo y el espaciado de los controles listados. Si son pequeños o se solapan, ampliar el área interactiva hacia la recomendación Android/Material de `48×48 dp`, sin aumentar el tamaño visual de cada elemento cuando baste con padding o expansión del área táctil. Aplicar la prueba WCAG correspondiente por separado, con sus unidades y excepciones.
   - Candidatos: barra inferior (`44 dp`), botones/avatar de `HomeScreen` (`40–46 dp`), `X` de ubicación (`24 dp`), cerrar visor (`42 dp`), cabecera de perfil (`36 dp`), botón `+` del avatar (`28 dp`), pestañas del perfil (`44.5 dp`), controles de las subhojas (`32 dp`), `Ver todas` (`25 dp`), chips (`33 dp`), acciones de Amigos (`24–38 dp`), cambiar/quitar foto (`32 dp`), `PollVotersButton` (`40 dp`) y `FeedTabPill` (`36 dp`). Estos son tamaños declarados por el código; no se consideran fallos de WCAG hasta medir el objetivo efectivo y evaluar excepciones.
2. **Semántica esencial faltante para usuarios ciegos:**
   - Sellos de veredicto verde/rojo en `ProfileMemoriesTab.kt:352-368` (añadir `contentDescription` localizado: decidido A/B o aceptado/rechazado) y reloj `"⏱️"` (`L340`).
   - `DecisionDonutChart` (`ProfileStatsTab.kt:201`) y `CameraNavIcon` (`CapriceApp.kt:715`) con `semantics { contentDescription = ... }`.
   - `Switch` de `"Mostrar también en General"` (`CapriceScreen.kt:860`): mover `.toggleable(..., role = Role.Switch)` al `Row` padre y marcar `onCheckedChange = null` o `clearAndSetSemantics` para asociar título+subtítulo.
   - `CapriceAudienceSheet`: usar `Modifier.toggleable(value = isChecked, role = Role.Checkbox)` en la fila entera y `onCheckedChange = null` en el `Checkbox`.
   - `Birthday` en `AuthScreen.kt:213`: reemplazar patrón clickable+`enabled = false` por `semantics { role = Role.Button; onClick(label = ...) }` o `mergeDescendants` + `isEnabled` limpio.
   - `Role.Tab` + `selected` + `selectableGroup()` en: barra inferior, tabs de `AuthScreen`, tabs `Amigos`/`General`, tabs de `ProfileScreen`, `CategoryChip` y `LanguagePickerSubSheet` (`Role.RadioButton`), Compra/Plan (`Role.RadioButton`), `PollOptionCard` y `DecisionOptionButtons`.
3. **Validar y corregir los contrastes que sí aplican:**
   - `ProfileMemoriesTab.kt:252`: subir `#3A3A3C` → mínimo `#7C7C80` / `#8E8E93` (de `1.71:1` a `> 4.68:1`).
   - `ProfileMemoriesTab.kt:300-319`: añadir *scrim* oscuro (`Color.Black.copy(alpha = 0.45f)`) o oscurecer los 4 gradientes claros para que título y subtítulo superen `4.5:1`.
   - `ProfileStatsTab.kt:209`: aclarar pista inactiva del donut de `#2B2E24` (`1.23:1`) a `#585C4E` / borde `≥ 3.0:1`.
   - Subir rojos de texto `#E5484D` en `ProfileScreen.kt:423` y `ProfileSettingsSheet.kt:345` a `#FF6B6B` / `#F26D72` (`> 5.0:1` sobre `#1C1C1E` / `#2A1416`), y ajustar badge Home `#E53935` (`4.23:1`) a `#C62828` (`5.62:1` con blanco) o texto negro si se usa tono más claro.
   - Revisar el placeholder de bio `#8E8E93@0.5` (`2.32:1`) según su función de texto; subir el rojo de acciones activas si sigue por debajo de `4.5:1`; y mejorar el badge activo si el número es texto normal. El texto de controles deshabilitados no debe contarse como incumplimiento WCAG, aunque se puede aclarar por legibilidad. Para bordes, cambiar únicamente los que sean necesarios para identificar el control; para el indicador de progreso, confirmar primero si comunica un estado activo y cómo lo percibe TalkBack.

### Prioridad 2 — Importantes (Usabilidad con TalkBack, teclados y coherencia)
4. **`label` persistente en todos los `OutlinedTextField`** (`AuthScreen`, `CapriceScreen`, `AddFriendScreen`, `HomeFeedCommentsPreview`, bio en `ProfileScreen`), eliminando `contentDescription` redundante de los `leadingIcon`.
5. **`liveRegion` (`LiveRegionMode.Assertive / Polite`)** en todos los banners de error, `OfflineStatusBanner`, barra de progreso, estado de ubicación en `CapriceScreen`/`ActivePollComponents`, confirmación `"RECTIFICANDO TU VOTO"`, porcentajes tras votar y paginación.
6. **Eliminar dobles lecturas y textos hardcodeados en español:**
   - Parametrizar `UserAvatar` (`decorative: Boolean = false`) para no repetir `"Avatar de ..."` ni iniciales junto a `@username`.
   - Quitar `contentDescription` duplicado en `ProfileSettingsSheet.kt:176` (`"Cerrar sesión"`), `CapriceCreationSheets.kt:93,121`, e imágenes de `CapriceFeedCard`, `ActivePollScreen`, `ResultScreen`, `MemoryCard` (usar `"Ampliar foto"` o `poll_enlarge_photo_cd`, nunca repetir `question`).
   - Pasar a `strings.xml` ES/EN los últimos textos fijos: `FullScreenImageViewer` (`"Imagen ampliada"`, `"Cerrar"`, `"Doble toque para restablecer"`), `ProfileScreen` (`"Editar perfil"`, `"Eliminando cuenta..."`, `"Procesando..."`, `"Foto de perfil de @..."`), `CapriceScreen` (`"Foto seleccionada"`, `"Quitar foto"`), `HomeScreen` (`"Foto de la duda"`) y `UserAvatar` (`"Avatar de ..."`).
7. **Jerarquía de encabezados (`semantics { heading() }`), `BackHandler` y contadores:** añadir `heading()` en todos los títulos principales, secciones y sheets; `BackHandler` en subhojas de `ProfileSettingsSheet`; contadores visibles de `200`/`60` chars en `CapriceScreen`; `ImeAction.Next/Send` en Creación y Comentarios; y botones `+` / `−` / `Restablecer` en `FullScreenImageViewer`.

### Prioridad 3 — Recomendadas / Evolutivas
8. **Adopción del tema Material (`CaprichometroTheme` + `Typography` completa):** conectar `CapriceApp` a `CaprichometroTheme` para facilitar futuro soporte de alto contraste / tema claro y estilos semánticos (`titleLarge`, `bodyLarge`, `labelMedium`).
9. **Pruebas automatizadas y manuales:** probar si `AccessibilityChecks.enable()` detecta correctamente los elementos Compose de `CapriceUiSmokeTest` y `ProfileAndAuthUiSmokeTest`; complementar con aserciones de semantics de Compose y recorridos manuales con TalkBack, aumento de texto y toques reales. No dar por cubierta una regresión de `48 dp` o contraste solo porque pase la comprobación automática.
