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
