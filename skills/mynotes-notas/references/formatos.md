# Formatos aceptados en MyNotes.Science

## 1. Notas Markdown e importación (`importar_markdown`, `crear_nota`)
- **Texto y estructura**: Markdown estándar (CommonMark) con encabezados `#`, listas, citas y enlaces.
- **Matemáticas (LaTeX)**:
  - En línea: `$E = mc^2$`
  - En bloque:
    ```markdown
    $$
    \int_a^b f(x)\,dx = F(b) - F(a)
    $$
    ```
- **Tablas**: Tablas GFM con cabecera y separador `| --- | --- |`.
- **Moléculas (SMILES)**: Bloques de código etiquetados con `smiles`:
  ```markdown
  ```smiles
  CC(=O)OC1=CC=CC=C1C(=O)O
  ```
  ```
- **Bloques de MyNotes**: Respeta los bloques existentes al usar `importar_markdown` en modo `anadir` o `reemplazar`.

## 2. Tests y exámenes (`proponer_borrador` con `tipo: "test"`)
Siempre llegan como borrador a la bandeja; el esquema completo está en `mynotes://ayuda/evaluacion`.

## 3. Mazos de tarjetas (`crear_tarjetas`, `editar_tarjetas` o `proponer_borrador` con `tipo: "mazo"`)
Cada tarjeta contiene:
- `anverso`: pregunta o concepto (1 a 20.000 caracteres, admite Markdown y LaTeX)
- `reverso`: respuesta o explicación (1 a 20.000 caracteres, admite Markdown y LaTeX)

## 4. Borradores (`proponer_borrador`)
Notas, tests, mazos y tableros se pueden proponer como borrador: llegan a la bandeja de la app y no se guardan hasta que la persona acepta.
- Tests y exámenes: `mynotes://ayuda/evaluacion`.
- Tableros: `mynotes://ayuda/tablero`.
