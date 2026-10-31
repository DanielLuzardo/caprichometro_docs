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

El contrato y las guías distinguen lo implementado de lo pendiente. Android e iOS ya implementan bloqueos en sus clientes. iOS también actualiza solicitudes y amigos durante la sesión y muestra el número de solicitudes pendientes en el icono de amigos. Las reglas específicas de protección de bloqueos y el desbloqueo desde perfiles siguen pendientes.
