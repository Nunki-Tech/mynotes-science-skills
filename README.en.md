# MyNotes.Science skills

*[Español](README.md)*

[Agent Skills](https://agentskills.io) that help an assistant (Claude, Claude Code and other compatible agents) work well with [MyNotes.Science](https://mynotes.science) through its MCP server. MyNotes.Science covers scientific notes with LaTeX and chemistry, notebooks, spaced-repetition decks, tests with 22 question types, and study results.

> **Status:** testing. The development server is `https://devmcp.mynotes.science/mcp`; the public address will be `https://mcp.mynotes.science/mcp`.

The skills are written in Spanish, with an English summary at the end of each `SKILL.md`. Tool names are Spanish (`buscar_notas`, `proponer_borrador`, …).

## Skills

| Skill | What it covers |
|---|---|
| [`mynotes-science`](skills/mynotes-science/SKILL.md) | Main skill: how the connection works (app open, permissions, drafts inbox), which tool to use, and common errors. |
| [`mynotes-notas`](skills/mynotes-notas/SKILL.md) | Creating, importing, editing and organising notes and notebooks (Markdown, LaTeX, tables, SMILES, whiteboards). |
| [`mynotes-estudio`](skills/mynotes-estudio/SKILL.md) | Flashcard decks, tests and exams, the question bank, and study results. |

More module skills will be added as the MCP server supports them: formulas and CAS, chemistry, PDF reading, Python, Lean, and the classroom for teachers.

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
