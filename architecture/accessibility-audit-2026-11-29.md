# Auditoría de accesibilidad — Caprichómetro

> **Resultados registrados:** Android, 7/7 escenarios superados en un Samsung Galaxy A53 (4 de diciembre de 2026); iOS, 7/7 escenarios superados en un iPhone 12 y en el simulador (5 de diciembre de 2026). En Android también se registraron `WcagContrastVerificationTest` y `lintDebug` sin errores.
>
> El 7/7 cuenta escenarios de prueba, no es una puntuación global ni una certificación WCAG. La captura de Xcode adjunta acredita la ejecución de iOS; el paquete `.xcresult` completo no está incluido.

## Qué se comprobó

- **Android:** Accessibility Test Framework (ATF) en siete pantallas y modales; además, comprobaciones de contraste y lint.
- **iOS:** auditoría de XCTest en siete escenarios. Revisa contraste, área interactiva, descripciones accesibles y roles.
- Las auditorías automáticas ayudan a detectar problemas frecuentes, pero no sustituyen una revisión manual con TalkBack o VoiceOver, texto ampliado y uso real de la app.
- En iOS, el test abre las vistas SwiftUI reales (feed, creación, votación, perfil y hojas de edición/denuncia), pero mediante `AccessibilityAuditHost`, con datos y repositorios de prueba. En modo `DEBUG`, este host sustituye la composición completa de producción; por eso no muestra toda la navegación ni necesariamente coincide visualmente con la app final. Valida la accesibilidad de esas vistas con datos controlados, no la paridad visual de la aplicación completa.

## Android — estado tras la remediación

### Lo que ya está bien resuelto en toda la app

- **Escalado de texto (`sp`):** el 100 % de los textos y `lineHeight` usan `.sp` (sin `.dp` en tipografía).
- **Contraste principal en modo oscuro:** blanco `#FFFFFF` (`16.67–19.44:1`), lima `#D4FF00` (`14.37–16.75:1`), `#B8E636` (`11.44–13.34:1`), negro sobre lima (`14.41–18.35:1`), texto secundario `#9E9EA4` / `#AAAAAA` (`5.36–8.37:1`) y banners de error con texto `#FF8A8A` / `#FFB4B4` (`7.52–10.0:1`) cumplen holgadamente WCAG AA.
- **Soporte de teclado en `AuthScreen` y `AddFriendScreen`:** `imePadding()`, `windowSoftInputMode="adjustResize"`, `ImeAction.Next/Done/Search` y manejo de `Key.Enter`.
- **Controles clave a tamaño completo:** botones principales CTA (`50–52 dp`), botón Atrás de `ActivePollScreen`/`ResultScreen` (`48 dp`), `OfflineStatusBanner` con texto de alto contraste (`9.33–11.51:1`) y orientación libre en `AndroidManifest.xml`.

### Debilidades iniciales detectadas y estado tras la remediación

1. **✅ Corregido — `semantics { heading() }`:** añadidos encabezados semánticos en títulos de pantalla, secciones y hojas modales.
2. **✅ Corregido — Objetivos táctiles `≥ 48×48 dp`:** ampliadas las áreas interactivas con `defaultMinSize(minHeight = 48.dp)` / `IconButton(size(48.dp))` en barra inferior, `HomeScreen`, `CapriceScreen`, `AddFriendScreen`, `ActivePollScreen`, `ResultScreen`, `ProfileScreen` y hojas modales.
3. **✅ Corregido — Inputs y etiquetas:** vinculadas etiquetas y `contentDescription` / `label` persistentes en formularios.
4. **✅ Corregido — Roles y estados (`Role.Tab`, `Role.RadioButton`, `Role.Switch`, `Role.Checkbox`, `selected`):** añadidos en navegación, tabs, categorías, opciones de encuesta, selector de idioma y switches.
5. **✅ Corregido — Contrastes sRGB:** ajustados bordes (`#65656E`), badges (`#C62828`), acciones rojas (`#FF6B6B`), pistas del donut (`#686D5B`), scrims y texto secundario; verificado con `WcagContrastVerificationTest` (**BUILD SUCCESSFUL**).
6. **✅ Corregido — Regiones vivas (`liveRegion`):** añadidas en errores inline, `OfflineStatusBanner`, preparación GPS, rectificación de voto, porcentajes y paginación.
7. **✅ Corregido — Lecturas dobles y sellos:** `UserAvatar(decorative = true)` y descripciones accesibles en sellos de `MemoryCard` y `DecisionDonutChart`.

## Qué analizan las pruebas

### iOS

- **Auditoría de interfaz (`AccessibilityScreenAuditTests`):** en cada uno de los siete escenarios, XCTest ejecuta `performAccessibilityAudit` con cuatro comprobaciones: contraste, tamaño del área interactiva, descripción accesible suficiente y rasgos/roles del elemento. Los escenarios cubren feed, creación, votación activa, veredicto, recuerdos y estadísticas, edición y denuncia.
- **Pruebas de apoyo (`AccessibilityAuditTests`):** calculan ratios de contraste sRGB para pares de colores definidos, comprueban que el mínimo configurado para los objetivos táctiles sea de 44 puntos y verifican en archivos fuente etiquetas, traits y el modificador de área accesible de algunos controles clave. No miden el tamaño real de cada control en pantalla.

### Android

- **Auditoría de interfaz (`AccessibilityAtfAuditTest`):** activa las comprobaciones predeterminadas de Google Accessibility Test Framework y las ejecuta sobre el árbol accesible de Compose en siete escenas: feed, creación, votación activa, veredicto, recuerdos y estadísticas, edición y denuncia. Los tests usan datos y repositorios falsos para que las pantallas sean deterministas.
- **Contraste (`WcagContrastVerificationTest`):** calcula luminancia relativa sRGB y comprueba pares concretos de texto, badges, bordes, indicadores y fondos. Exige `4.5:1` para texto activo y `3:1` para indicadores no textuales.

Estas comprobaciones cubren los casos enumerados y las reglas automatizadas de cada herramienta. No comparan capturas píxel a píxel, no cubren todos los estados posibles de la app y no sustituyen una revisión manual con VoiceOver o TalkBack.

## Resultados de la auditoría

### iOS

La captura muestra el resultado de XCTest en un iPhone 12 con iOS 27.2.1: los siete escenarios de accesibilidad pasaron. El paquete completo de resultados de Xcode (`.xcresult`) no se conservó; la captura es la evidencia disponible en este repositorio.

![Resultados de la auditoría de accesibilidad iOS: 7 tests superados en iPhone 12](../captures/testing/ios-accessibility-audit-results.png)

### Android

La ejecución registrada en un Samsung Galaxy A53 también superó los siete escenarios. Las comprobaciones de contraste y `lintDebug` terminaron sin errores. No se guardó aquí el informe generado por Android Studio; el resultado queda resumido en este documento.

## Mejoras aplicadas

La revisión ayudó a mejorar las etiquetas y los roles accesibles, las áreas táctiles, el contraste y los avisos de cambios en pantalla. Se quitaron los hallazgos antiguos para que el informe refleje mejor el estado después de esas correcciones.
