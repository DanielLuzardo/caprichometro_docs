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

El estado actual por plataforma está en la [hoja de ruta](roadmaps/ROADMAP.md), que distingue funciones completas de las diferencias abiertas. iOS ya incluye Inicio/Amigos, Para ti con publicaciones públicas optativas por ubicación aproximada, Crear, Perfil, recuerdos/estadísticas, fotos, votaciones en tiempo real, resultados y avisos locales. El contrato de `nearbyCell`, la audiencia y las consultas está en el [contrato Firebase](architecture/firebase-data-contract.md). Las diferencias y optimizaciones opcionales están ordenadas al final del roadmap: Pase de Círculo Privado en iOS, verificar Para ti en Android, seguridad de la audiencia selectiva y la optimización de bloqueos. La matriz indica el estado real de cada plataforma.

El flujo de Git permite integrar una rama funcional en `develop` directamente cuando trabaja una sola persona. Las pull requests son opcionales, salvo que las reglas del repositorio las exijan.
