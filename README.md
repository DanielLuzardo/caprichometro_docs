# Caprichómetro — documentación

Guías y contrato de datos compartidos de Caprichómetro para Android e iOS. Las aplicaciones incorporan este repositorio como submódulo en `shared-docs/`.

## Documentos disponibles

| Documento | Contenido |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Entrada para la IA y reglas para mantener esta documentación. |
| [Guía común](agent-guides/common.md) | Acuerdos compartidos de producto, arquitectura y desarrollo. |
| [Guía Android](agent-guides/android.md) | Particularidades de la aplicación Android. |
| [Guía iOS](agent-guides/ios.md) | Particularidades de SwiftUI, composición y pruebas de iOS. |
| [Contrato de Firebase](architecture/firebase-data-contract.md) | Colecciones, campos, estados de amistad y bloqueos. |
| [Flujo de Git](development/git-workflow.md) | Ramas, commits y actualización de `shared-docs`. |

## Estructura

```text
agent-guides/             Instrucciones comunes y de cada plataforma.
product/                  Carpeta reservada para flujos de producto.
architecture/             Contrato de datos compartido.
architecture/decisions/   Carpeta reservada para decisiones técnicas.
development/              Convenciones de Git.
```

El contrato y las guías distinguen lo implementado de lo pendiente. El bloqueo está implementado en el cliente iOS; la adaptación Android, las reglas específicas y el desbloqueo desde perfiles siguen pendientes.
