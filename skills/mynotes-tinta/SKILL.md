---
name: mynotes-tinta
description: Read handwritten ink and create diagrams in a person's MyNotes.Science through its MCP server — read the ink and whiteboard canvas of a note recognised as text and LaTeX (`leer_lienzo`), convert ink into LaTeX or note blocks as an inbox draft (`convertir_tinta`), and propose Mermaid or concept-map diagrams (`crear_diagrama`). Use it whenever the user mentions handwritten notes, ink, a canvas or whiteboard, "mi letra", digitising or transcribing handwriting, or asks for a flow chart, sequence, class or state diagram, concept map or mind map for a note, even if they say only "pásame esto a limpio" or "hazme un esquema".
license: MIT
---

# Tinta y diagramas en MyNotes.Science

Requiere el servidor MCP conectado y la **app abierta** para leer y convertir (ver **mynotes-science**). El reconocimiento usa el motor local de la app; nunca recibes imágenes ni trazos en bruto. Argumentos exactos: `../mynotes-science/references/herramientas.md`.

## Permisos

| Herramienta | Permiso |
|---|---|
| `leer_lienzo` | `notas:leer` |
| `convertir_tinta`, `crear_diagrama` | `notas:crear` |

## Leer tinta

`leer_lienzo` (`idNota`, `bloqueId?`, `limite?`, `cursor?`): el contenido manuscrito reconocido **por región, como texto y LaTeX**. Por defecto 10 bloques por página; sigue con `siguienteCursor`. El `idNota` sale de `buscar_notas`.

- Si el modelo de reconocimiento **no está descargado**, devuelve lo que se puede leer sin modelo (tablas y diagramas) y marca `completo: false` con un `aviso`. Cuéntaselo a la persona y pídele que descargue el modelo en la app; no completes tú lo que falta.
- El reconocimiento puede equivocarse con letra difícil o símbolos parecidos (`x`/`×`, `1`/`l`): señala las dudas en lugar de afirmar.

## Convertir tinta

`convertir_tinta` (`idNota`, `destino`, `bloqueId?`, `comentario?`):

- `destino: "latex"`: añade solo las **fórmulas** reconocidas.
- `destino: "bloques"`: propone los bloques de la nota (texto, fórmulas, listas, tablas, diagramas).

El resultado es un **borrador en la bandeja**: la nota no cambia hasta que la persona lo acepta. Si falta el modelo local, el error lo dice. Con `bloqueId` se limita a un bloque. Esta conversión **no se encola** con la app cerrada.

## Crear diagramas

`crear_diagrama` (`familia`, `codigo`, `idNota?`, `titulo?`, `comentario?`):

| `familia` | Sintaxis |
|---|---|
| `flujo` | Mermaid `graph` |
| `clases` | Mermaid `classDiagram` |
| `secuencia` | Mermaid `sequenceDiagram` |
| `estados` | Mermaid `stateDiagram-v2` |
| `mapa` | mapa conceptual (formato propio de la app) |
| `mapaMental` | mapa mental (formato propio de la app) |

- El código se **valida con el analizador de la app**: si no es válido, devuelve los motivos; corrige y reenvía.
- Con `idNota` se añade al final de esa nota; sin ella se propone una **nota nueva** (usa `titulo`).
- Es borrador en la bandeja; con la app cerrada queda cifrado en el buzón (`encolado: true`): di que llegará al abrir la app.
- Mantén los diagramas pequeños y legibles (menos de ~15 nodos); si el tema es grande, parte en varios.
- Para el formato propio (`mapa`, `mapaMental`) consulta el recurso `mynotes://ayuda/formatos` antes de escribir el código.

## Ejemplo

Petición: «Pasa a limpio la tinta de mi nota Cinética y haz un diagrama de flujo del mecanismo».

1. `buscar_notas` («Cinética») → `idNota`.
2. `leer_lienzo` `{"idNota":"…"}`; revisa `completo` y `aviso`.
3. `convertir_tinta` `{"idNota":"…","destino":"bloques","comentario":"Transcripción de la tinta"}`.
4. `crear_diagrama` `{"familia":"flujo","codigo":"graph TD\n  A[Reactivos] --> B[Estado de transición]\n  B --> C[Productos]","idNota":"…"}`.
5. Dile que ambos están en la bandeja para revisarlos.

## English summary

`leer_lienzo` returns handwritten ink recognised as text and LaTeX per region (never images); if the local model is missing it returns `completo: false` with an `aviso`. `convertir_tinta` (`destino`: `latex` or `bloques`) creates an inbox draft and is not queued. `crear_diagrama` proposes a Mermaid (`flujo`, `clases`, `secuencia`, `estados`) or app-native (`mapa`, `mapaMental`) diagram, validated by the app, appended to `idNota` or as a new note; queued if the app is closed. Read ink needs `notas:leer`, creation needs `notas:crear`. Flag recognition doubts instead of asserting.
