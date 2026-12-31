---
name: mynotes-estudio
description: Build and improve study material in MyNotes.Science through its MCP server — flashcard decks for spaced repetition (FSRS), tests and exams with 22 question types (multiple choice, numeric with units, symbolic math, formula gaps, chemistry, code, step-by-step, open answers with rubric…), question banks, daily review practice in chat (listing decks and tests, pending reviews, study statistics, suspend/reset cards, grading 1–4), the study timer and study plans. Use it whenever the user wants flashcards, a quiz, a mock exam, practice questions or a study plan from their MyNotes notes, wants to review what they keep getting wrong, asks to be quizzed card by card, wants study stats or a pomodoro, or asks to extend an existing deck or test, even if they just say "hazme preguntas de este tema" or "quiero repasar para el parcial".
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

## Repaso en el chat y pendientes

Herramientas de lectura (`estudio:leer`, app abierta):

- `listar_mazos` (`limite?`, `cursor?`): mazos con total, **pendientes hoy** y nuevas. **El id del mazo es su nombre**; sirve para `leer_mazo`, `repasos_pendientes` y `practicar`.
- `listar_tests`: tests con modo, nº de preguntas e intentos, sin las preguntas (para eso, `leer_test`).
- `repasos_pendientes` (`idMazo?`): cola de hoy por mazo, con los topes diarios y el tiempo estimado (≈20 s por repaso, ≈40 s por tarjeta nueva); no devuelve el texto de las tarjetas.
- `estadisticas_estudio` (`dias?`, por defecto 30): tarjetas por estado, retención real frente a la objetivo, racha, carga prevista a 14 días y temas flojos (menos del 80 % con al menos 3 respuestas).

Acciones (`estudio:editar`, directas y **deshacibles**):

- `suspender_tarjeta` (`idTarjeta`, `suspender?`: `true` por defecto, `false` reactiva). El `idTarjeta` sale de `leer_mazo` o `practicar`.
- `reiniciar_tarjeta` (`idTarjeta`): la deja como nueva y pendiente hoy y **borra su programación FSRS y su historial propio** (las estadísticas globales se conservan). Hazlo solo si la persona lo pide.
- Ambas se encolan con la app cerrada (`encolado: true`): se aplicarán al abrirla; no digas que ya están hechas.

`eliminar_tarjeta` (`idTarjeta`, permiso `estudio:editar`) quita la tarjeta del mazo y permite restaurarla desde el registro de la app. La app siempre presenta confirmación explícita; si se rechaza, no se borra nada. Requiere la app abierta y nunca se encola.

Mazos: `eliminar_mazo` (`idMazo`) borra el mazo completo; la app siempre confirma e indica cuántas tarjetas se van. `mover_mazo` (`idMazo`, `cuadernoId` o `null`) lo cambia de cuaderno y `mover_tarjetas` (`idsTarjeta`, `idMazo`) pasa tarjetas a otro mazo conservando su historial. Las tres usan `estudio:editar`, se pueden deshacer, requieren la app abierta y no se encolan.

`tests_estadisticas` (`estudio:leer`) da las cifras de tests con filtros `cuadernoId`, `etiquetas`, `testId`, `periodo` y `modo`, sin respuestas ni enunciados; para leer una pregunta concreta usa `leer_test`. `ver_acuario` y `mover_elemento_acuario` leen la colección y colocan solo lo ya desbloqueado; no crean sesiones ni desbloquean nada.

`empezar_practica_libre` (`mazo` **o** `notaId` **o** `cuadernoId`, exactamente uno; permiso `estudio:leer`) abre la sesión libre correspondiente en la app y devuelve `{ cantidad }`. Si no hay tarjetas, la app informa el error; esta sesión no modifica vencimientos y requiere la app abierta.

### `practicar`: una tarjeta por llamada

1. Sin `idTarjeta` (y `idMazo?` para limitar): devuelve la siguiente tarjeta pendiente, **solo el anverso**.
2. La persona **responde primero**; no reveles antes.
3. Con `idTarjeta` y `revelar: true`: devuelve también el reverso.
4. Pregunta cómo le fue y llama con `idTarjeta` y `calificacion`: **1 Otra vez, 2 Difícil, 3 Bien, 4 Fácil**. Registra la calificación FSRS como la pantalla de repaso y devuelve la siguiente pregunta.
5. No califiques tú en lugar de la persona. No se encola: requiere la app abierta.

### Pomodoro

`iniciar_pomodoro` (`modo?`: `pomodoro`, `personalizado`, `sin-limite`; `preajuste?`: `25-5`, `50-10`, `libre`, `personalizado`; `duracionMinutos?`; `descansoCortoMinutos?`; `descansoLargoMinutos?`; `ciclosHastaLargo?`; `etiqueta?`; `idNota?`) inicia el temporizador con ciclo, descansos, tema y nota asociada opcionales. No inicia otro si ya hay uno en marcha o en pausa. Consulta `estado_pomodoro` (`incluirHistorial?`) antes de iniciar: devuelve ciclo, fase, `faseCiclo` (`enfoque` o `descanso`), descansos, tema, nota asociada, segundos restantes/transcurridos y, con `incluirHistorial: true`, últimas sesiones completadas y piezas del acuario. `pausar_pomodoro` (`accion?`: `pausar`, `reanudar`, `saltar` fase, o `detener`) controla el temporizador activo. Requieren la app abierta.

### Prompt `plan_de_estudio`

`plan_de_estudio` (`diasDisponibles?`, `minutosPorDia?`) diseña un plan a partir de `repasos_pendientes`, `estadisticas_estudio` y el calendario (`listar_eventos`). Reparte sesiones cortas, lo flojo primero, y respeta el tiempo disponible. No agendes en el calendario sin que lo pidan. Para un plan basado en fallos de tests usa `plan_de_repaso_semanal`.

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

Decks: prefer `proponer_borrador` (`tipo: "mazo"`), atomic cards, Markdown, LaTeX and SMILES allowed; `editar_tarjetas` is confirmed in the app. Tests are always proposed as drafts (`tipo: "test"`). Read `references/evaluacion.md` first, check `leer_banco_preguntas` to avoid duplicates, and pick question types by learning goal. Always include `retroalimentacion`. Use `leer_hoy` to see what is due today and `leer_pendientes_clase` for class deadlines. Use `leer_resultados_estudio` with `agregado: true` to target weak topics and fix poorly discriminating questions. For daily review: `listar_mazos`, `listar_tests`, `repasos_pendientes` and `estadisticas_estudio` read state; `practicar` runs a card-by-card session (question first, then `revelar`, then `calificacion` 1–4 only as the person reports it); `eliminar_mazo` (confirmed in the app), `mover_mazo` and `mover_tarjetas` manage decks; `tests_estadisticas` returns test statistics; `ver_acuario`/`mover_elemento_acuario` read and arrange the pomodoro aquarium; `suspender_tarjeta`/`reiniciar_tarjeta` are direct, undoable and queued if the app is closed; the pomodoro tools (`iniciar_pomodoro`, `pausar_pomodoro`, `estado_pomodoro`) manage cycles, breaks, topic, linked note, skipping phases and session history; the `plan_de_estudio` prompt builds a plan from pending reviews, statistics and the calendar.
