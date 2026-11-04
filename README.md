# Caprichómetro — documentación

Guías y contrato de datos compartidos de Caprichómetro para Android e iOS. Las aplicaciones incorporan este repositorio como submódulo en `shared-docs/`.

## Documentos disponibles

| Documento | Contenido |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Entrada para la IA y reglas para mantener esta documentación. |
| [Guía común](agent-guides/common.md) | Acuerdos compartidos de producto, arquitectura y desarrollo. |
| [Guía Android](agent-guides/android.md) | Particularidades de la aplicación Android. |
| [Guía iOS](agent-guides/ios.md) | Particularidades de SwiftUI, composición y pruebas de iOS. |
| [Roadmap Android y ampliación iOS](roadmaps/ROADMAP.md) | Copia íntegra del original Android y tareas técnicas de paridad añadidas por Codex. |
| [Contrato de Firebase](architecture/firebase-data-contract.md) | Colecciones, campos, estados de amistad y bloqueos. |
| [Módulos de Arquitectura](architecture/README.md) | Diseños modulares: Arquitectura Hexagonal, Usuarios/Perfil, Caprichos y Notificaciones. |
| [Flujo de Git](development/git-workflow.md) | Ramas, commits y actualización de `shared-docs`. |

## Estructura

```text
agent-guides/             Instrucciones comunes y de cada plataforma.
product/                  Carpeta reservada para flujos de producto.
architecture/             Contrato de datos compartido y arquitecturas de subsistemas.
architecture/decisions/   Carpeta reservada para decisiones técnicas.
development/              Convenciones de Git.
roadmaps/                 Hojas de ruta y ampliaciones de paridad por plataforma.
```

El contrato y las guías distinguen lo implementado de lo pendiente. Ambos clientes gestionan amistades, bloqueos y actualizaciones durante la sesión. iOS muestra un contador de solicitudes pendientes en el icono de amigos. Android también tiene perfiles con caprichos guardados, navegación inferior, invitaciones para compartir y desbloqueo; en iOS siguen pendientes los perfiles, las invitaciones y el desbloqueo. iOS ya tiene pestañas Inicio y Crear, un feed de hasta 20 caprichos de amigos, validaciones de pregunta y respuestas, cuenta atrás de cinco minutos y avisos locales de publicación y cierre. Las tarjetas del feed abren el detalle con el autor, los minutos restantes o el tiempo desde el cierre. Los avisos iOS detectan publicaciones nuevas de amigos con la app abierta, recuperan solo el último pendiente por amigo al volver y conservan un historial por cuenta. Pulsar un aviso propio o de un amigo abre el documento por ID cuando la sesión está preparada. El banner y su pulsación real siguen pendientes de comprobar en dispositivo; no hay push remotas con la app cerrada. El feed se carga de forma puntual; los votos, los resultados y la recuperación automática de la pantalla activa al reiniciar siguen pendientes en iOS. Las estadísticas y los resultados Android incluyen datos de demostración. Android documenta la selección de fotos, compresión WebP y almacenamiento Base64/Storage. iOS ya permite una foto opcional desde cámara o galería, la comprime a WebP, guarda Base64 en `imageUrl` y la muestra en el feed y el poll. La captura física y el permiso real de cámara, y el recorrido completo con fotos reales, siguen pendientes de comprobación en iPhone. Los votos persistidos todavía no están implementados en ninguna plataforma. Las reglas específicas de protección de bloqueos siguen pendientes.

El flujo de Git permite integrar una rama funcional en `develop` directamente cuando trabaja una sola persona. Las pull requests son opcionales, salvo que las reglas del repositorio las exijan.
