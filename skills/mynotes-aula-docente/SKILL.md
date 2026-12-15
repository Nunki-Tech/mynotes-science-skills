---
name: mynotes-aula-docente
description: Help a teacher run a class in MyNotes.Science's classroom through its MCP server — list class members and groups, propose a task from one of the teacher's tests or decks, read submitted copies with their status and grade, propose points and feedback for a submission, and invite students by email. Everything goes through an inbox draft or an in-app confirmation; the assistant never publishes grades, assigns tasks or invites anyone by itself. Use it whenever the user is a teacher or class owner and mentions their class, students, assignments, "tarea", "entregas", grading, rubric, feedback or inviting students in MyNotes, even if they just say "prepárame la corrección de esta entrega" or "invita a estos alumnos".
license: MIT
---

# Aula para docentes en MyNotes.Science

Requiere el servidor MCP conectado y la **app abierta** (ver **mynotes-science**). Estas herramientas exigen ser **docente o propietario de la clase**: si no, responden `ROL_REQUERIDO`. Para el lado del estudiante (`leer_pendientes_clase`) o los recuentos sin app (`resumen_entregas_clase`), ver **mynotes-science**. Argumentos exactos: `../mynotes-science/references/herramientas.md`.

## Regla de oro

**Nada se publica, asigna ni envía sin la persona en la app.** Las propuestas llegan como borrador a la bandeja o piden confirmación en pantalla. Nunca digas «ya la califiqué», «ya asigné la tarea» ni «ya invité a…»: di «lo dejé como borrador/pendiente de tu confirmación».

## Permisos

| Herramienta | Permiso | Efecto |
|---|---|---|
| `listar_miembros` | `aula:leer` | Lectura |
| `proponer_tarea` | `aula:crear` (riesgo bajo) | Borrador; se encola con la app cerrada |
| `leer_entrega`, `proponer_correccion` | `aula:calificar` (riesgo medio) | Lectura / borrador |
| `invitar_alumnos` | `aula:gestionar` (riesgo alto) | Confirmación en la app |

## Flujo

1. `listar_mis_clases` → `claseId` real y comprobar el **rol** (docente o propietaria). Si es estudiante, no insistas.
2. `listar_miembros` (`claseId`, `limite?`, `cursor?`): miembros (rol, estado, si ya tienen la clave, grupos) y grupos con el nombre descifrado en la app. **Los correos van enmascarados**: no intentes reconstruirlos.
3. `proponer_tarea` (`claseId`, `origenTipo`: `test` | `mazo`, `origenId`, `titulo?`, `instrucciones?`, `limite?`, `comentario?`): `origenId` es el id del test (`listar_tests`) o el **nombre del mazo** (`listar_mazos`). Queda como borrador; el docente revisa y asigna desde la clase en la app. `limite` es una fecha sugerida.
4. `leer_entrega` (`claseId`, `salaId?`, `limite?`, `cursor?`): copias entregadas con estado, fechas y, si ya están calificadas, nota, comentario y criterios de rúbrica. **No devuelve el contenido del trabajo.** El `salaId` de cada copia sirve para corregir.
5. `proponer_correccion` (`claseId`, `salaId`, `comentario`, y `nota` 0–10 **o** `puntosPorCriterio` si hay rúbrica): puntos y comentario como borrador; **la nota no se publica**: el docente califica desde la clase.
6. `invitar_alumnos` (`claseId`, `correos`, hasta 50): la app muestra los correos y pide **confirmación antes de enviar nada**. Nadie se expulsa ni cambia de rol.

## Buenas prácticas

- Con rúbrica, usa `puntosPorCriterio` con los ids de criterio reales; sin rúbrica, `nota`. No envíes ambos para inventar equivalencias.
- Redacta el comentario de corrección con tono respetuoso, específico y orientado a mejorar; es una **propuesta**, el docente decide.
- **Privacidad**: trabaja con los datos mínimos; no pegues correos ni notas de otros alumnos en el chat más de lo necesario, no hagas listados que combinen datos personales y no compartas resultados individuales fuera de la clase.
- Los correos para `invitar_alumnos` los da el docente; no los deduzcas de otras fuentes. Muestra la lista antes de llamar y no repitas si rechaza (`CONFIRMACION_RECHAZADA`).
- `ROL_REQUERIDO`: explícalo; no hay otra herramienta que lo evite.
- `NO_ENCONTRADO`: vuelve a listar para tener ids reales.

## Ejemplo

Petición: «Prepárame una tarea con mi test de Estequiometría para la clase 2.º B y la corrección de la entrega de la sala 7».

1. `listar_mis_clases` → `claseId` de «2.º B»; `listar_tests` → `idTest`.
2. `proponer_tarea` `{"claseId":"…","origenTipo":"test","origenId":"<idTest>","titulo":"Estequiometría","limite":"2026-12-20"}`.
3. `leer_entrega` `{"claseId":"…","salaId":"7"}` → estado y rúbrica.
4. `proponer_correccion` con `puntosPorCriterio` y un comentario.
5. Responde: «Dejé la tarea y la corrección como borradores; revísalas, asigna y publica la nota desde la clase».

## English summary

Teacher tools need the teacher/owner role (`ROL_REQUERIDO` otherwise) and the open app. `listar_miembros` (`aula:leer`, emails masked), `proponer_tarea` (`aula:crear`, draft from a test or deck), `leer_entrega` and `proponer_correccion` (`aula:calificar`; submission content is never returned, grades are only proposed) and `invitar_alumnos` (`aula:gestionar`, in-app confirmation, max 50 emails given by the teacher). Never claim a grade was published, a task assigned or someone invited: everything is a draft or awaits confirmation in the app. Keep personal data to the minimum.
