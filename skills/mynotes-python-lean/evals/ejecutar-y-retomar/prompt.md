---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

El servidor MCP de MyNotes.Science no está conectado en este entorno. En lugar de llamarlo, escribe en plan.md la secuencia exacta de llamadas a herramientas MCP que harías (nombre de herramienta y argumentos JSON completos, en orden) y, al final, el mensaje que darías a la persona. Supón que la primera llamada a ejecutar_celda devuelve estado en_curso con idEjecucion «e1». Petición: «Ejecuta la celda 2 de mi cuaderno de Regresión y dime si este lema compila en Lean: theorem t (a b : Nat) : a + b = b + a := Nat.add_comm a b».
