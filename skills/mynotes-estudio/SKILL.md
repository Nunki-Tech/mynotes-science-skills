---
name: mynotes-estudio
description: Build and improve study material in MyNotes.Science through its MCP server — flashcard decks for spaced repetition (FSRS), tests and exams with 22 question types (multiple choice, numeric with units, symbolic math, formula gaps, chemistry, code, step-by-step, open answers with rubric…), question banks and study results. Use it whenever the user wants flashcards, a quiz, a mock exam, practice questions or a study plan from their MyNotes notes, wants to review what they keep getting wrong, or asks to extend an existing deck or test, even if they just say "hazme preguntas de este tema" or "quiero repasar para el parcial".
license: MIT
---

# Estudio en MyNotes.Science: mazos, tests y resultados

Requiere el servidor MCP de MyNotes.Science conectado y la app abierta (ver la skill **mynotes-science**). Argumentos exactos de cada herramienta: `../mynotes-science/references/herramientas.md`. Esta skill te ayuda a producir material que **se aprende bien**, no solo material que «parece completo».

## Principios de aprendizaje (por qué así)

- **Recuperación activa**: preguntas que obligan a recordar, no a reconocer. Prefiere respuesta corta, numérica o de huecos a una opción múltiple trivial.
- **Una idea por tarjeta**: tarjetas atómicas que se recuerdan o no, sin listas largas en el reverso; el repaso espaciado (FSRS) funciona peor con tarjetas compuestas.
- **Retroalimentación que explica**: cada pregunta lleva `retroalimentacion` con el porqué; en las difíciles, `pistas` graduadas.
- **Errores como guía**: usa los resultados para reforzar lo que se falla, sin tono de culpa.

## Mazos de tarjetas

| Situación | Herramienta |
|---|---|
| Mazo nuevo para revisar antes de guardarlo | `proponer_borrador` con `tipo: "mazo"`, `titulo`, `tarjetas: [{anverso, reverso}]`, `cuadernoId`, `comentario` (por defecto) |
| La persona pidió crearlo ya | `crear_tarjetas` (`tituloMazo` o `cuadernoId`, `tarjetas`) |
| Ampliar o corregir un mazo existente | `leer_mazo` (`idMazo`) y luego `editar_tarjetas` (`idMazo`, `tarjetasAnadir`); pide confirmación en la app |

Anverso y reverso aceptan Markdown, LaTeX y bloques `smiles`. Buenas tarjetas:

- Anverso: una pregunta concreta («¿Qué mide la entalpía?», «$\frac{d}{dx}\sin x = \;?$»).
- Reverso: la respuesta mínima y, si ayuda, una línea de contexto.
- Evita las tarjetas «sí/no» y las que se responden por la forma de la pregunta.
- Para conceptos en ambos sentidos (término ↔ definición), crea dos tarjetas.

## Tests y exámenes

Los tests **siempre** se crean y amplían con `proponer_borrador` (`tipo: "test"`). Antes de escribir uno:

1. Lee `references/evaluacion.md` (el mismo contenido que el recurso `mynotes://ayuda/evaluacion`): campos, ajustes, los 22 tipos y sus campos obligatorios.
2. `leer_banco_preguntas` para no repetir preguntas y reutilizar categorías.
3. Para ampliar un test: `leer_test` (`idTest`) y envía `idTest` con **solo** las preguntas nuevas.

Elegir el tipo según lo que se quiere medir:

| Objetivo | Tipos |
|---|---|
| Recordar un dato o término | `respuesta_corta`, `huecos`, `verdadero_falso` (con moderación) |
| Calcular | `numerica`, `numerica_unidades` (con `unidad`, `tolerancia`, `cifrasSignificativas`), `pasos` |
| Manipular expresiones | `simbolica`, `formula`, `huecos_formula` |
| Razonar o demostrar | `derivacion`, `abierta` con `rubrica`, `interpretacion` |
| Relacionar u ordenar | `emparejar`, `ordenar`, `etiquetar` |
| Química | `quimica` (`smiles`, `dibujo`, `ecuacion`) |
| Programación y datos | `codigo`, `codigo_pruebas`, `datos`, `grafica` |
| Distinguir conceptos parecidos | `opcion_multiple` con distractores plausibles (errores típicos reales) |

Ajustes recomendados:

- **Para estudiar**: `ajustes.modo: "practica"`, `comportamiento: "interactiva"` con `pistas`. Añade `pedirConfianza: true` solo si la persona lo quiere: así indica lo segura que está antes de ver la respuesta.
- **Para un simulacro**: `modo: "evaluacion"`, `comportamiento: "diferida"`, `tiempoLimiteS`, `revision.momento: "alCerrar"`.
- `guardarEnBanco: true` si las preguntas deben poder reutilizarse.

Si la app devuelve `VALIDACION_INVALIDA` con una ruta (`preguntas[3].respuesta`), corrige solo ese campo y reenvía.

## Qué toca hoy y pendientes de clase

- `leer_hoy` (permiso `estudio:leer`, app abierta): tarjetas de repaso pendientes, hasta 3 mazos y tests recientes, temporizador y lectura reciente. Si la concesión también tiene `notas:leer`, añade los títulos de hasta 3 notas recientes. Empieza por ella cuando pidan «¿qué repaso hoy?» y ofrece un plan corto con eso.
- Si la persona es estudiante en el aula de MyNotes: `listar_mis_clases` → `leer_pendientes_clase` (`claseId`) da fechas límite, estado e intentos (permiso `aula:leer`, funciona con la app cerrada). Ordena el estudio por fecha límite. Para Google Classroom: `listar_cursos_classroom` → `listar_trabajos_classroom` (`classroom:leer`).
- Con `calendario:leer`, `listar_eventos` ayuda a repartir sesiones antes de un examen; no agendes (`crear_evento`) sin que lo pidan.

## Resultados y plan de repaso

- `leer_resultados_estudio` (`idTest`, `idMazo` o `cuadernoId`, `limite`): fallos recientes. Con `agregado: true`, por test, obtienes:
  - facilidad y discriminación de cada pregunta;
  - los distractores más elegidos;
  - el dominio por tema y las preguntas más falladas.
- Úsalo para:
  - proponer un mazo de refuerzo con lo más fallado;
  - reescribir las preguntas mal planteadas (discriminación baja o negativa);
  - sugerir un plan corto: sesiones breves y frecuentes, lo flojo primero y mezcla de temas cuando ya hay base.

## Ejemplo

Petición: «Hazme un test para practicar estequiometría con lo que tengo en mis notas».

1. `buscar_notas` («estequiometría») → `leer_nota` de las 2 notas relevantes.
2. `leer_banco_preguntas` (`categoria: "Estequiometría"`) → hay 3 preguntas; no se repiten.
3. `proponer_borrador`, `tipo: "test"`, con 8 preguntas:
   - 3 `numerica_unidades` (moles y gramos, con `tolerancia`);
   - 2 `quimica` modalidad `ecuacion` (ajustar reacciones);
   - 2 `respuesta_corta`;
   - 1 `opcion_multiple` con distractores de errores típicos (olvidar el coeficiente).
   Todas con `retroalimentacion`. `ajustes.modo: "practica"`, `comportamiento: "interactiva"`.
4. Responde: «Está en tu bandeja; al aceptarlo lo encuentras en tu cuaderno de Química».

## English summary

Decks: prefer `proponer_borrador` (`tipo: "mazo"`), atomic cards, Markdown, LaTeX and SMILES allowed; `editar_tarjetas` is confirmed in the app. Tests are always proposed as drafts (`tipo: "test"`). Read `references/evaluacion.md` first, check `leer_banco_preguntas` to avoid duplicates, and pick question types by learning goal. Always include `retroalimentacion`. Use `leer_hoy` to see what is due today and `leer_pendientes_clase` for class deadlines. Use `leer_resultados_estudio` with `agregado: true` to target weak topics and fix poorly discriminating questions.
