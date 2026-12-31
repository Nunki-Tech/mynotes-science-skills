# Skills de MyNotes.Science

*[English](README.en.md)*

Skills ([Agent Skills](https://agentskills.io)) para que un asistente (Claude, Claude Code u otros compatibles) trabaje bien con [MyNotes.Science](https://mynotes.science) a través de su servidor MCP: notas científicas con LaTeX y química, cuadernos, mazos de repaso espaciado, tests con 22 tipos de pregunta y resultados de estudio.

> **Estado:** en pruebas. El servidor de desarrollo es `https://devmcp.mynotes.science/mcp`; la dirección pública será `https://mcp.mynotes.science/mcp`.

## Skills

| Skill | Para qué |
|---|---|
| [`mynotes-science`](skills/mynotes-science/SKILL.md) | Principal: cómo funciona la conexión (app abierta, permisos, bandeja de borradores, buzón cifrado), qué herramienta usar y errores frecuentes. |
| [`mynotes-notas`](skills/mynotes-notas/SKILL.md) | Crear, importar, editar y organizar notas, informes desde plantilla y cuadernos (Markdown, LaTeX, tablas, SMILES, tableros). |
| [`mynotes-estudio`](skills/mynotes-estudio/SKILL.md) | Mazos, tests y exámenes, banco de preguntas, resultados, repaso en el chat (`practicar`), estadísticas, pomodoro y plan de estudio. |
| [`mynotes-calculo`](skills/mynotes-calculo/SKILL.md) | Cálculo simbólico y unidades, gráficas, búsqueda e inserción de fórmulas y química (masa molar, SMILES, subestructura). |
| [`mynotes-lectura`](skills/mynotes-lectura/SKILL.md) | PDF y EPUB: leer por página o capítulo, ver y crear marcas, resumir con el prompt `resumir_lectura`. |
| [`mynotes-grafo`](skills/mynotes-grafo/SKILL.md) | Búsqueda global, grafo de enlaces, enlazar notas y referencias por cuaderno (DOI, BibTeX, ISBN). |
| [`mynotes-python-lean`](skills/mynotes-python-lean/SKILL.md) | Notas Python (celdas Python y Lean; ejecutar celdas con confirmación e `idEjecucion`). |
| [`mynotes-tinta`](skills/mynotes-tinta/SKILL.md) | Leer tinta manuscrita, convertirla a LaTeX o bloques y crear diagramas Mermaid o mapas. |
| [`mynotes-aula-docente`](skills/mynotes-aula-docente/SKILL.md) | Para docentes: miembros, tareas, entregas, correcciones e invitaciones, siempre con borrador o confirmación en la app. |

## Herramientas del servidor

Son 148 herramientas y 12 prompts; los argumentos exactos están en [`references/herramientas.md`](skills/mynotes-science/references/herramientas.md).

| Área | Herramientas |
|---|---|
| Notas, informes y cuadernos | `buscar_notas`, `leer_nota`, `listar_cuadernos`, `crear_nota`, `crear_informe`, `importar_markdown`, `editar_nota`, `editar_identificacion_informe`, `borrar_nota`, `crear_cuaderno`, `renombrar_cuaderno`, `mover_nota`, `etiquetar_nota`, `fijar_nota`, `leer_tablero` |
| Borradores y estudio | `proponer_borrador`, `crear_tarjetas`, `editar_tarjetas`, `leer_mazo`, `leer_test`, `leer_banco_preguntas`, `leer_resultados_estudio`, `listar_mazos`, `listar_tests`, `repasos_pendientes`, `estadisticas_estudio`, `practicar`, `empezar_practica_libre`, `suspender_tarjeta`, `eliminar_tarjeta`, `eliminar_mazo`, `mover_mazo`, `mover_tarjetas`, `tests_estadisticas`, `reiniciar_tarjeta` |
| Pomodoro y Hoy | `iniciar_pomodoro`, `pausar_pomodoro`, `estado_pomodoro`, `ver_acuario`, `mover_elemento_acuario`, `leer_hoy` |
| Cálculo y química | `calcular`, `graficar`, `buscar_formula`, `insertar_formula`, `describir_molecula`, `buscar_molecula`, `insertar_molecula` |
| Comentarios | `leer_comentarios`, `crear_comentario`, `responder_comentario`, `resolver_comentario`, `borrar_comentario` |
| Lecturas | `listar_lecturas`, `leer_lectura`, `leer_marcas`, `crear_marca` |
| Búsqueda, grafo y referencias | `buscar`, `leer_grafo`, `enlazar_notas`, `leer_bibliografia`, `agregar_referencia` |
| Python y Lean | `listar_cuadernos_python`, `leer_cuaderno_python`, `ejecutar_celda`, `proponer_cuaderno_python`, `comprobar_lean`, `proponer_demostracion` |
| Tinta y diagramas | `leer_lienzo`, `convertir_tinta`, `crear_diagrama` |
| Aula del docente | `listar_miembros`, `proponer_tarea`, `leer_entrega`, `proponer_correccion`, `invitar_alumnos` |
| Aula del estudiante y Google | `listar_mis_clases`, `leer_pendientes_clase`, `resumen_entregas_clase`, `listar_eventos`, `crear_evento`, `listar_cursos_classroom`, `listar_trabajos_classroom` |
| Propuestas y cuenta | `listar_propuestas`, `leer_propuesta`, `crear_propuesta`, `votar_propuesta`, `comentar_propuesta`, `mi_cuenta`, `mis_creditos` |
| Pegatinas sobre una nota | `poner_pegatina_nota`, `mover_pegatina_nota`, `quitar_pegatina_nota` |
| Encargos a sus computadores | `ver_encargos_computador`, `pedir_encargo_computador`, `cancelar_encargo_computador` |
| Puntos, álbum, ropa y temporada | `ver_puntos`, `conseguir_objeto`, `ver_temporada`, `ajustar_temporada`, `ver_pegatinas`, `conseguir_pegatina`, `ver_ropa`, `conseguir_ropa`, `vestir_axi` |
| Láminas y reacciones | `calcular_lamina`, `insertar_lamina` |
| Rutinas, orden y app | `listar_rutinas`, `buscar_huecos`, `editar_rutina`, `describir_cuaderno`, `crear_etiqueta`, `listar_enlaces_rotos`, `arreglar_enlace`, `ver_tareas_en_marcha`, `cancelar_tarea`, `abrir_modulo` |
| Comunidad y grabaciones | `buscar_comunidad`, `leer_publicacion_comunidad`, `leer_transcripcion_grabacion` |

**Buzón cifrado.** Si tu app está cerrada, las 19 escrituras encolables (`proponer_borrador`, `crear_nota`, `crear_informe`, `importar_markdown`, `etiquetar_nota`, `fijar_nota`, `crear_cuaderno`, `suspender_tarjeta`, `reiniciar_tarjeta`, `crear_marca`, `proponer_cuaderno_python`, `proponer_demostracion`, `crear_diagrama`, `proponer_tarea`, `enlazar_notas`, `agregar_referencia`, `crear_comentario`, `responder_comentario` y `poner_pegatina_nota`) no fallan: el contenido se cifra de extremo a extremo y espera en un buzón que solo tu app puede abrir. El asistente recibe `encolado: true` y debe decirte que llegará a tu app (los borradores, a la bandeja) cuando abras MyNotes.Science; si no lo abres, caduca a los 30 días. Las lecturas, `mover_pegatina_nota`, `quitar_pegatina_nota`, los encargos al computador, `practicar`, `ejecutar_celda`, `invitar_alumnos` y lo que pide confirmación siguen necesitando la app abierta.

## 1. Conectar el servidor MCP

La conexión usa OAuth 2.1: el cliente abre MyNotes, eliges qué permisos concedes y vuelves al asistente. Las herramientas de notas y estudio se ejecutan en tu pestaña de MyNotes abierta; tus notas no se descifran en el servidor.

- **Claude (web o escritorio):** Ajustes → Conectores → Añadir conector personalizado → URL del servidor.
- **Claude Code:**
  ```bash
  claude mcp add --transport http mynotes https://devmcp.mynotes.science/mcp
  ```
- **VS Code** (`.vscode/mcp.json`):
  ```json
  { "servers": { "mynotes": { "type": "http", "url": "https://devmcp.mynotes.science/mcp" } } }
  ```
- **ChatGPT y otros clientes MCP:** añade un conector remoto con la misma URL (transporte HTTP «streamable» y OAuth).

Puedes revisar y revocar las conexiones en MyNotes → Ajustes → Asistentes.

## 2. Instalar las skills

- **Claude (web o escritorio):** comprime la carpeta de la skill (p. ej. `skills/mynotes-estudio`) y súbela en Ajustes → Capacidades → Skills.
- **Claude Code:** copia las carpetas a `~/.claude/skills/` (para todos tus proyectos) o a `.claude/skills/` de un proyecto:
  ```bash
  git clone https://github.com/Nunki-Tech/mynotes-science-skills
  cp -r mynotes-science-skills/skills/* ~/.claude/skills/
  ```
- **Otros agentes compatibles con Agent Skills:** usa la carpeta de cada skill tal cual (`SKILL.md` y `references/`).

## 3. Pruebas de las skills

Cada skill tiene casos en `skills/<skill>/evals/` con el formato que lee `claude plugin eval`. Desde la carpeta de una skill:

```bash
claude plugin eval .
```

## Contribuir

Las skills siguen las herramientas del servidor MCP de MyNotes. Si cambias una skill, añade o actualiza un caso en `evals/` y explica en el PR qué mejora.

## Licencia

[MIT](LICENSE)
