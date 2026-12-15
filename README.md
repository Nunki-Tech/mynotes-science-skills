# Skills de MyNotes.Science

*[English](README.en.md)*

Skills ([Agent Skills](https://agentskills.io)) para que un asistente (Claude, Claude Code u otros compatibles) trabaje bien con [MyNotes.Science](https://mynotes.science) a través de su servidor MCP: notas científicas con LaTeX y química, cuadernos, mazos de repaso espaciado, tests con 22 tipos de pregunta y resultados de estudio.

> **Estado:** en pruebas. El servidor de desarrollo es `https://devmcp.mynotes.science/mcp`; la dirección pública será `https://mcp.mynotes.science/mcp`.

## Skills

| Skill | Para qué |
|---|---|
| [`mynotes-science`](skills/mynotes-science/SKILL.md) | Principal: cómo funciona la conexión (app abierta, permisos, bandeja de borradores), qué herramienta usar y errores frecuentes. |
| [`mynotes-notas`](skills/mynotes-notas/SKILL.md) | Crear, importar, editar y organizar notas y cuadernos (Markdown, LaTeX, tablas, SMILES, tableros). |
| [`mynotes-estudio`](skills/mynotes-estudio/SKILL.md) | Mazos de tarjetas, tests y exámenes, banco de preguntas y resultados. |

Habrá más skills por módulo (fórmulas y cálculo, química, lectura de PDF, Python, Lean, aula para docentes) a medida que el servidor MCP las admita. Toda función nueva de MyNotes llega con su herramienta MCP y su skill.

## Herramientas del servidor

Son 33 herramientas; los argumentos exactos están en [`references/herramientas.md`](skills/mynotes-science/references/herramientas.md).

| Área | Herramientas |
|---|---|
| Notas y cuadernos | `buscar_notas`, `leer_nota`, `listar_cuadernos`, `crear_nota`, `importar_markdown`, `editar_nota`, `borrar_nota`, `crear_cuaderno`, `renombrar_cuaderno`, `mover_nota`, `etiquetar_nota`, `fijar_nota`, `leer_tablero` |
| Estudio | `leer_mazo`, `leer_test`, `crear_tarjetas`, `editar_tarjetas`, `leer_banco_preguntas`, `leer_resultados_estudio`, `proponer_borrador` |
| Hoy | `leer_hoy` |
| Calendario y Google Classroom | `listar_eventos`, `crear_evento`, `listar_cursos_classroom`, `listar_trabajos_classroom` |
| Aula de MyNotes | `listar_mis_clases`, `leer_pendientes_clase`, `resumen_entregas_clase` |
| Propuestas | `listar_propuestas`, `leer_propuesta`, `crear_propuesta` |
| Cuenta | `mi_cuenta`, `mis_creditos` |

**Buzón cifrado.** Si tu app está cerrada, las escrituras de notas (`crear_nota`, `importar_markdown`, `proponer_borrador`, etiquetas, fijar y crear cuaderno) no fallan: el contenido se cifra de extremo a extremo y espera en un buzón que solo tu app puede abrir. El asistente recibe `encolado: true` y debe decirte que llegará como borrador a tu bandeja cuando abras MyNotes.Science; si no lo abres, caduca a los 30 días. Las lecturas y lo que pide confirmación siguen necesitando la app abierta.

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
