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
3. Revisa los cambios y las comprobaciones realizadas. Integra la rama funcional en `develop`: se permite un merge directo cuando trabaja una sola persona; la pull request es opcional para conservar una descripción y revisión de la integración. Si el repositorio exige PR mediante reglas de protección, respétalas.
4. Actualiza `develop` local y remoto después de integrar. Cuando su contenido esté listo como versión estable, se integra en `main`.

El merge incorpora los commits ya guardados; los archivos modificados o nuevos sin commit no forman parte de la integración. No descartes ni incluyas trabajo pendiente sin revisarlo. El historial de commits se conserva también con un merge directo. Si se usa PR y se quieren conservar los commits individuales, utiliza **Create a merge commit**.

En GitHub Desktop, para un merge directo: actualiza `develop`, selecciónala como rama actual, elige **Choose a branch to merge into develop**, selecciona la rama funcional y confirma el merge. Revisa el resultado y pulsa **Push origin**.

Para una tarea posterior del mismo bloque se reutiliza el nombre de su rama, partiendo de `develop` actualizado. Si la rama se eliminó después de integrarla, se puede crear de nuevo con el mismo nombre.

Los repositorios Android e iOS ya están separados. El monorepo anterior se conserva como referencia; estas instrucciones no lo modifican ni renombran sus ramas.

## Commits

Los títulos se escriben en inglés y describen lo que incluye el commit. Prefijos utilizados: `feat` para funciones, `fix` para arreglos, `test` para pruebas, `docs` para documentación y `chore` para organización o mantenimiento. Todos los commits de `caprichometro_docs`, y los que solo cambian Markdown o la referencia de `shared-docs`, utilizan `docs:`.

Ejemplos:

```text
feat: add caprice photos
fix: skip friend requests without a profile
docs: update Firebase data contract
```

## Documentación compartida como submódulo

`shared-docs/` ya está configurado en ambas aplicaciones y apunta al repositorio `caprichometro_docs`. Cada app guarda una referencia a un commit concreto de documentación; no sigue automáticamente la última revisión.

Si una tarea cambia los datos compartidos de Firebase:

1. Actualiza también `architecture/firebase-data-contract.md` en el repo de documentación.
2. Haz commit y publica los cambios del repo docs.
3. En la app, guarda en su commit la nueva referencia de `shared-docs/`.
4. Tu compañero actualiza el submódulo a esa revisión publicada y guarda la referencia en su repo para recibir la documentación.

Los cambios de docs y los de la app tienen commits separados porque pertenecen a repositorios distintos. Hacer commit solo en la app no publica el contenido modificado dentro del submódulo. La actualización automática entre repositorios todavía no está configurada.

Para traer una revisión publicada desde la raíz de una app, con el submódulo sin cambios pendientes:

```bash
git -C shared-docs fetch origin main
git -C shared-docs switch --detach FETCH_HEAD
```

Después revisa los documentos y guarda el cambio de referencia en un commit `docs:` de la app. `git submodule update --init --recursive` recupera la revisión que la app tiene fijada, no necesariamente la más reciente. No apuntes una app publicada a un commit de docs que solo exista en tu ordenador: publica primero docs.
