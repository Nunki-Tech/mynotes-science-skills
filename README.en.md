# MyNotes.Science skills

*[Español](README.md)*

[Agent Skills](https://agentskills.io) that help an assistant (Claude, Claude Code and other compatible agents) work well with [MyNotes.Science](https://mynotes.science) through its MCP server. MyNotes.Science covers scientific notes with LaTeX and chemistry, notebooks, spaced-repetition decks, tests with 22 question types, and study results.

> **Status:** testing. The development server is `https://devmcp.mynotes.science/mcp`; the public address will be `https://mcp.mynotes.science/mcp`.

The skills are written in Spanish, with an English summary at the end of each `SKILL.md`. Tool names are Spanish (`buscar_notas`, `proponer_borrador`, …).

## Skills

| Skill | What it covers |
|---|---|
| [`mynotes-science`](skills/mynotes-science/SKILL.md) | Main skill: how the connection works (app open, permissions, drafts inbox, encrypted mailbox), which tool to use, and common errors. |
| [`mynotes-notas`](skills/mynotes-notas/SKILL.md) | Creating, importing, editing and organising notes, template-based reports and notebooks (Markdown, LaTeX, tables, SMILES, whiteboards). |
| [`mynotes-estudio`](skills/mynotes-estudio/SKILL.md) | Decks, tests and exams, the question bank, results, chat review (`practicar`), statistics, pomodoro and study plan. |
| [`mynotes-calculo`](skills/mynotes-calculo/SKILL.md) | Symbolic maths and units, plots, formula search and insertion, and chemistry (molar mass, SMILES, substructure). |
| [`mynotes-lectura`](skills/mynotes-lectura/SKILL.md) | PDFs and EPUBs: read by page or chapter, list and create marks, summarise with the `resumir_lectura` prompt. |
| [`mynotes-grafo`](skills/mynotes-grafo/SKILL.md) | Global search, link graph, linking notes and per-notebook references (DOI, BibTeX, ISBN). |
| [`mynotes-python-lean`](skills/mynotes-python-lean/SKILL.md) | Python notes (Python and Lean cells; run cells with confirmation and `idEjecucion`). |
| [`mynotes-tinta`](skills/mynotes-tinta/SKILL.md) | Read handwritten ink, convert it to LaTeX or blocks, and create Mermaid diagrams or maps. |
| [`mynotes-aula-docente`](skills/mynotes-aula-docente/SKILL.md) | For teachers: members, tasks, submissions, corrections and invitations, always via draft or in-app confirmation. |

## Server tools

There are 148 tools and 12 prompts; exact arguments are in [`references/herramientas.md`](skills/mynotes-science/references/herramientas.md) (in Spanish).

| Area | Tools |
|---|---|
| Notes, reports and notebooks | `buscar_notas`, `leer_nota`, `listar_cuadernos`, `crear_nota`, `crear_informe`, `importar_markdown`, `editar_nota`, `editar_identificacion_informe`, `borrar_nota`, `crear_cuaderno`, `renombrar_cuaderno`, `mover_nota`, `etiquetar_nota`, `fijar_nota`, `leer_tablero` |
| Drafts and study | `proponer_borrador`, `crear_tarjetas`, `editar_tarjetas`, `leer_mazo`, `leer_test`, `leer_banco_preguntas`, `leer_resultados_estudio`, `listar_mazos`, `listar_tests`, `repasos_pendientes`, `estadisticas_estudio`, `practicar`, `empezar_practica_libre`, `suspender_tarjeta`, `eliminar_tarjeta`, `eliminar_mazo`, `mover_mazo`, `mover_tarjetas`, `tests_estadisticas`, `reiniciar_tarjeta` |
| Pomodoro and Today | `iniciar_pomodoro`, `pausar_pomodoro`, `estado_pomodoro`, `ver_acuario`, `mover_elemento_acuario`, `leer_hoy` |
| Calculation and chemistry | `calcular`, `graficar`, `buscar_formula`, `insertar_formula`, `describir_molecula`, `buscar_molecula`, `insertar_molecula` |
| Comments | `leer_comentarios`, `crear_comentario`, `responder_comentario`, `resolver_comentario`, `borrar_comentario` |
| Readings | `listar_lecturas`, `leer_lectura`, `leer_marcas`, `crear_marca` |
| Search, graph and references | `buscar`, `leer_grafo`, `enlazar_notas`, `leer_bibliografia`, `agregar_referencia` |
| Python and Lean | `listar_cuadernos_python`, `leer_cuaderno_python`, `ejecutar_celda`, `proponer_cuaderno_python`, `comprobar_lean`, `proponer_demostracion` |
| Ink and diagrams | `leer_lienzo`, `convertir_tinta`, `crear_diagrama` |
| Teacher classroom | `listar_miembros`, `proponer_tarea`, `leer_entrega`, `proponer_correccion`, `invitar_alumnos` |
| Student classroom and Google | `listar_mis_clases`, `leer_pendientes_clase`, `resumen_entregas_clase`, `listar_eventos`, `crear_evento`, `listar_cursos_classroom`, `listar_trabajos_classroom` |
| Proposals and account | `listar_propuestas`, `leer_propuesta`, `crear_propuesta`, `votar_propuesta`, `comentar_propuesta`, `mi_cuenta`, `mis_creditos` |
| Stickers on a note sheet | `poner_pegatina_nota`, `mover_pegatina_nota`, `quitar_pegatina_nota` |
| Jobs for your computers | `ver_encargos_computador`, `pedir_encargo_computador`, `cancelar_encargo_computador` |
| Points, stickers, clothing and seasons | `ver_puntos`, `conseguir_objeto`, `ver_temporada`, `ajustar_temporada`, `ver_pegatinas`, `conseguir_pegatina`, `ver_ropa`, `conseguir_ropa`, `vestir_axi` |
| Science plates and reactions | `calcular_lamina`, `insertar_lamina` |
| Routines, housekeeping and app | `listar_rutinas`, `buscar_huecos`, `editar_rutina`, `describir_cuaderno`, `crear_etiqueta`, `listar_enlaces_rotos`, `arreglar_enlace`, `ver_tareas_en_marcha`, `cancelar_tarea`, `abrir_modulo` |
| Community and recordings | `buscar_comunidad`, `leer_publicacion_comunidad`, `leer_transcripcion_grabacion` |

**Encrypted mailbox.** If your app is closed, the 19 queueable writes (`proponer_borrador`, `crear_nota`, `crear_informe`, `importar_markdown`, `etiquetar_nota`, `fijar_nota`, `crear_cuaderno`, `suspender_tarjeta`, `reiniciar_tarjeta`, `crear_marca`, `proponer_cuaderno_python`, `proponer_demostracion`, `crear_diagrama`, `proponer_tarea`, `enlazar_notas`, `agregar_referencia`, `crear_comentario`, `responder_comentario` and `poner_pegatina_nota`) do not fail: the content is end-to-end encrypted and waits in a mailbox that only your app can open. The assistant receives `encolado: true` and should tell you it will arrive in your app (drafts in the inbox) when you open MyNotes.Science; if you never open it, it expires after 30 days. Reads, `mover_pegatina_nota`, `quitar_pegatina_nota`, computer jobs, `practicar`, `ejecutar_celda`, `invitar_alumnos` and anything that needs confirmation still require the open app.

## 1. Connect the MCP server

The connection uses OAuth 2.1: the client opens MyNotes, you choose which permissions to grant, and then you return to the assistant. Note and study tools run inside your open MyNotes tab, and your notes are never decrypted on the server.

- **Claude (web or desktop):** Settings → Connectors → Add custom connector, then enter the server URL.
- **Claude Code:**
  ```bash
  claude mcp add --transport http mynotes https://devmcp.mynotes.science/mcp
  ```
- **VS Code:** add the server to `.vscode/mcp.json`:
  ```json
  { "servers": { "mynotes": { "type": "http", "url": "https://devmcp.mynotes.science/mcp" } } }
  ```
- **ChatGPT and other MCP clients:** add a remote connector with the same URL, using streamable HTTP and OAuth.

You can review and revoke connections in MyNotes → Settings → Assistants.

## 2. Install the skills

- **Claude (web or desktop):** zip a skill folder (for example `skills/mynotes-estudio`) and upload it under Settings → Capabilities → Skills.
- **Claude Code:** copy the folders into `~/.claude/skills/` to use them in all your projects, or into a project's `.claude/skills/`.
- **Other Agent Skills agents:** use each skill folder as is (`SKILL.md` and `references/`).

## 3. Testing the skills

Each skill has test cases in `skills/<skill>/evals/`, in the format that `claude plugin eval` reads. Run this from a skill folder:

```bash
claude plugin eval .
```

## License

[MIT](LICENSE)
