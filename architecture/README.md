# Arquitectura — Caprichómetro

Este directorio reúne las especificaciones técnicas, contratos y diseños modulares de la aplicación para Android e iOS.

---

## Contenido

* [**Contrato de Firebase**](firebase-data-contract.md): Estructura de colecciones Firestore, esquemas de documentos y estados.
* [**Módulos de Arquitectura**](modules/):
  * [**Arquitectura Hexagonal (Ports & Adapters)**](modules/hexagonal-architecture.md): Diagrama de capas, aislamiento del dominio y fábrica de dependencias.
  * [**Gestión de Usuarios, Amigos y Perfil**](modules/users-and-profile.md): Autenticación, `@username` único, solicitudes y diseño de perfil.
  * [**Creación y Ciclo de Caprichos**](modules/caprices.md): Validaciones (Chain of Responsibility), patrón Builder y persistencia.
  * [**Temporizador y Notificaciones**](modules/notifications.md): Ventana de 5 minutos, AlarmManager en Android y UserNotifications en iOS.
* [**Decisiones Técnicas**](decisions/): Registro de decisiones de diseño acordadas por el equipo.
