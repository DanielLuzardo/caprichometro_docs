# Organización del Equipo, Proceso Git y Entrega — Caprichómetro

> Documento base alineado con las secciones **«Proceso de desarrollo y repositorio GitHub»**, **«Entrega»** y el apartado **8 (Proceso de desarrollo y gestión del proyecto)** de la memoria PAMN.
>
> **Regla importante del enunciado para la memoria PDF:** En GitHub sí se documentan los integrantes y su contribución, pero **en la memoria PDF final debe figurar solo el nombre de la app, el número del grupo y NO incluir los nombres de los integrantes**.

---

## 1. Integrantes y reparto de responsabilidades

| Integrante (usuario GitHub) | Rol principal | Áreas cubiertas |
|---|---|---|
| **Adrián** (`adri0` / `adrianrobaina102`) | Desarrollo **Android** (Kotlin + Jetpack Compose) | Arquitectura hexagonal Android, Auth/Google Sign-In, Amistades/VIP, Creación WebP, Feeds Amigos/General, Votación/Veredicto, Perfil, Notificaciones, Accesibilidad WCAG y suite JUnit 5/Compose Test. |
| **Daniel** (`DanielLuzardo`) | Desarrollo **iOS** (Swift + SwiftUI) | Arquitectura hexagonal iOS, paridad funcional completa de Auth, Amistades, Caprichos/Feeds, Votaciones, Perfil/Estadísticas, localización ES/EN, CI iOS, mediciones físicas y auditoría técnica compartida. |
| **Compartido** (`caprichometro_docs`) | Diseño, contrato y QA cruzado | Contrato de datos Firebase, ADRs, fixtures JSON canónicos, `ROADMAP.md` y revisión cruzada de criterios. |

---

## 2. Etapas, ramas y flujo de seguimiento

1. **Planificación y ramas funcionales:** Trabajo organizado en 5 ramas funcionales acordadas en [`git-workflow.md`](git-workflow.md) (`feature/authentication`, `feature/friendships`, `feature/caprices`, `feature/voting`, `feature/profile`), integradas sobre `develop` y estabilizadas en `main`.
2. **Seguimiento con Issues, Hitos y Pull Requests:**
   - `[COMPLETAR POR EL EQUIPO: añadir enlaces reales a los Milestones / Project board, Issues representativos y Pull Requests de GitHub antes de generar la memoria]`.
3. **Evolución del plan:**
   - Inicialmente se partió de un monorepo conjunto y posteriormente se separaron los repositorios nativos (`Caprichometro-Android` y `caprichometro_ios`) manteniendo un único submódulo de documentación (`shared-docs` → `caprichometro_docs`) y fixtures JSON compartidos para garantizar la compatibilidad total de datos.
   - Se incorporó un flujo de revisión cruzada entre plataformas que permitió detectar y corregir diferencias de audiencia selectiva, límites de consultas Spark y criterios de accesibilidad.

---

## 3. Checklist final antes de la entrega en Aula Virtual

- [ ] **Visibilidad del repositorio de docs:** Hacer público `caprichometro_docs` (o dar acceso al profesorado) junto con los repositorios de Android e iOS para que `git clone --recurse-submodules` funcione sin tokens privados.
- [ ] **README de entrega en Android e iOS:** Incluir capturas de pantalla reales, instrucciones de ejecución y demo, y actualizar el conteo de tests (`44` archivos XML / `213` unit tests en Android).
- [ ] **Etiqueta / Release y Hash de commit:** Crear `tag` / `release` final en `main` tras el último merge y anotar el commit exacto.
- [ ] **Artefactos del Aula Virtual:**
  - Documento `.txt` con el enlace al repositorio de GitHub *(verificar con el profesorado si el enlace se omite de la memoria PDF o se incluye en ambos según la nota de la pág. 2 del enunciado)*.
  - Memoria en PDF con los 10 apartados, nombre de la app y **número de grupo sin nombres personales**.
  - APK de demostración en Android (opcional) e instrucciones de compilación iOS.
