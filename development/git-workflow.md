# Flujo de trabajo con Git — Caprichómetro

Convención acordada para los repositorios separados de Android e iOS.

## Ramas

| Rama | Uso |
| --- | --- |
| `main` | Versiones estables. Si el repo ya usa `master`, conserva ese nombre. |
| `develop` | Integración del trabajo. |
| `feature/authentication` | Registro, inicio y cierre de sesión. |
| `feature/friendships` | Búsqueda de usuarios, solicitudes y amigos. |
| `feature/caprices` | Creación, consulta y fotos de caprichos. |
| `feature/voting` | Votación, contador y resultados. |
| `feature/profile` | Datos y pantalla del perfil. |

Estas son las **cinco ramas funcionales acordadas**. Cada tarea se trabaja en la del bloque correspondiente: las fotos van en `feature/caprices` y el contador en `feature/voting`. No hace falta crear una rama distinta para cada pantalla o cambio pequeño. Añadir otra rama funcional requiere acordarlo con el equipo.

## Trabajo habitual

1. Parte de `develop` actualizado y crea la rama funcional que corresponda. Si ya existe, comprueba que incorpora los cambios de `develop` necesarios para la tarea.
2. Realiza los cambios pedidos y guárdalos en commits relacionados con esa tarea.
3. Abre una pull request desde la rama funcional hacia `develop`.
4. Revisa e integra el cambio. Cuando el conjunto de `develop` esté listo como versión estable, se integra en `main`.

Para una tarea posterior del mismo bloque se reutiliza el nombre de su rama, partiendo de `develop` actualizado. Si la rama se eliminó después de integrarla, se puede crear de nuevo con el mismo nombre.

Mientras se mantenga el monorepo actual, respeta sus ramas existentes, como `develop-ios` y `develop-android`. Esta guía no renombra ni crea ramas por sí sola.

## Commits

Los títulos se escriben en inglés y describen lo que incluye el commit. Prefijos utilizados: `feat` para funciones, `fix` para arreglos, `test` para pruebas, `docs` para documentación y `chore` para organización o mantenimiento.

Ejemplos:

```text
feat: add caprice photos
fix: skip friend requests without a profile
docs: update Firebase data contract
```

## Documentación compartida como submódulo

Cuando esté configurado, `shared-docs/` apuntará al repositorio `caprichometro_docs`. Cada app guardará una referencia a un commit concreto de documentación.

Si una tarea cambia los datos compartidos de Firebase:

1. Actualiza también `architecture/firebase-data-contract.md` en el repo de documentación.
2. Haz commit y publica los cambios del repo docs.
3. En la app, guarda en su commit la nueva referencia de `shared-docs/`.
4. Tu compañero actualiza el submódulo a esa revisión publicada y guarda la referencia en su repo para recibir la documentación.

Los cambios de docs y los de la app tienen commits separados porque pertenecen a repositorios distintos. Hacer commit solo en la app no publica el contenido modificado dentro del submódulo. La actualización automática entre repositorios todavía no está configurada.
