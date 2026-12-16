---
name: mynotes-grafo
description: Search across a person's whole MyNotes.Science library and work with its link graph and per-notebook references through the MCP server — global search over notes, readings, decks and tests (`buscar`), the graph of links between notes (`leer_grafo`, neighbours and shortest path), linking two notes with `[[Título]]` (`enlazar_notas`), listing references of a notebook (`leer_bibliografia`) and adding a reference from a DOI, BibTeX or ISBN (`agregar_referencia`). Use it whenever the user asks "¿dónde tengo algo sobre…?", how their notes relate, what links to a note, which notes are isolated or central, wants to connect two notes, or wants to cite a paper or book, add a DOI or manage a notebook's references, even if they never say "grafo".
license: MIT
---

# Búsqueda, grafo y referencias en MyNotes.Science

Requiere el servidor MCP conectado (ver **mynotes-science**). Las lecturas y la búsqueda necesitan la **app abierta**. Argumentos exactos: `../mynotes-science/references/herramientas.md`.

## Buscar

- `buscar` (`consulta`, `tipos?`, `cursor?`): busca en notas, lecturas de los cuadernos, mazos y tests a la vez. Para los mazos, el **id es el nombre del mazo** (úsalo en `leer_mazo`). Máximo 50 resultados o 200 KB por página; sigue con `siguienteCursor`.
- Si solo buscas notas, `buscar_notas` es más directo. Para fórmulas o moléculas dentro de las notas, ver **mynotes-calculo**.
- Tras buscar, lee con la herramienta del tipo (`leer_nota`, `leer_mazo`, `leer_test`, `leer_lectura`) y los ids reales.

## Grafo de enlaces

`leer_grafo` (`notaId?`, `destinoId?`, `cursor?`), solo lectura, incluye los nodos de notas Python:

| Argumentos | Resultado |
|---|---|
| ninguno | grafo completo, ordenado por grado (los más conectados primero) |
| `notaId` | esa nota y sus vecinos |
| `notaId` y `destinoId` | la ruta más corta entre ambas |

Úsalo para explicar cómo se relacionan temas, detectar notas muy conectadas o aisladas y sugerir enlaces que faltan. No inventes relaciones: describe solo lo que devuelve el grafo.

## Enlazar notas

`enlazar_notas` (`origenId`, `destinoId`) añade **al final de la nota de origen** el enlace `[[Título]]` de la nota de destino. Ambas deben ser de documento y con título único. No duplica un enlace existente. Se aplica directo y es deshacible; con la app cerrada queda cifrado en el buzón (`encolado: true`). Propón los enlaces y pide confirmación antes de hacer varios.

## Referencias por cuaderno

Las referencias pertenecen a cada cuaderno.

- `leer_bibliografia` (`cuadernoId?`, `notaId?`, `cursor?`): lista las referencias del cuaderno (`cuadernoId`, o el cuaderno de `notaId`), o solo las citadas con `[@clave]` en `notaId`.
- `agregar_referencia`: recibe `cuadernoId` (o lo deduce de `notaId`) y una de estas entradas: `doi` (se resuelve en Crossref), `bibtex`, o `isbn` **junto con** `titulo` (la app no consulta catálogos de libros). Con `notaId` la cita además con `[@clave]` al final de esa nota de documento.
- No duplica referencias y la persona puede deshacerlo. Con la app cerrada queda en el buzón (`encolado: true`).
- No inventes DOIs, autores ni años: si la persona no da un DOI, BibTeX o ISBN y título, pídelo.
- Antes de agregar, `leer_bibliografia` para ver si ya existe en ese cuaderno.

## Permisos

`buscar`, `leer_grafo` y `leer_bibliografia` exigen `notas:leer`; `enlazar_notas` y `agregar_referencia` exigen `notas:editar` (se aplican directo, se pueden deshacer y con la app cerrada se encolan en el buzón). Si una responde «Permiso requerido: X», explica el ámbito X y que puede concederlo en Ajustes → Asistentes.

## Ejemplo

Petición: «¿Qué notas se relacionan con mi nota de Entropía? Enlázala con Segunda ley y cita el DOI 10.xxxx/ejemplo en ella».

1. `buscar_notas` → `idNota` de ambas.
2. `leer_grafo` `{"notaId":"<entropía>"}` → vecinos; resume.
3. `enlazar_notas` `{"origenId":"<entropía>","destinoId":"<segunda ley>"}`.
4. `leer_bibliografia`, luego `agregar_referencia` `{"doi":"…","notaId":"<entropía>"}`.

## English summary

`buscar` searches notes, readings, decks (id = deck name) and tests at once, paginated. `leer_grafo` reads the link graph: no arguments gives the full graph by degree, `notaId` its neighbours, `notaId`+`destinoId` the shortest path. `enlazar_notas` appends `[[Title]]` to the source note (no duplicates, undoable, queued if the app is closed). References are per-notebook: `leer_bibliografia` lists references for a `cuadernoId` (or deduced from `notaId`); `agregar_referencia` takes a DOI, BibTeX or an ISBN with `titulo`, plus `cuadernoId` or `notaId`, optionally citing it in a note with `[@key]`. Never invent DOIs or authors; check the notebook's references first.
