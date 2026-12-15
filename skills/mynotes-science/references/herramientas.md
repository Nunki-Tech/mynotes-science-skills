# Herramientas del servidor MCP de MyNotes.Science

Argumentos exactos (con `?` los opcionales) y lo que devuelven. Si el cliente muestra un esquema distinto en `tools/list`, manda el del cliente: el servidor puede haber añadido campos.

**Resultados.** Cada herramienta devuelve `structuredContent` (el objeto de la columna «Devuelve») y un texto breve; lee el objeto estructurado. Las respuestas de más de 200 KB se rechazan con `LIMITE_EXCEDIDO`.

**Paginación.** Las listas (`buscar_notas`, `listar_cuadernos`, `leer_mazo`, `leer_banco_preguntas`, `leer_resultados_estudio`) devuelven como mucho 50 elementos y, si hay más, un `siguienteCursor`. Para la página siguiente repite la llamada con los mismos argumentos y `cursor: <siguienteCursor>`. Sin `siguienteCursor` no hay más páginas. El cursor es opaco: no lo construyas ni lo modifiques.

## Notas y cuadernos (permiso `notas:*`)

| Herramienta | Argumentos | Devuelve / efecto |
|---|---|---|
| `buscar_notas` | `consulta` (1–500), `limite?` (1–50, por defecto 20), `cursor?` | `{ notas: [{ id, titulo, cuadernoId, cuaderno, fragmento, modificada }], siguienteCursor? }`. Búsqueda de texto completo; **no filtra por etiqueta** (no hay filtro de etiquetas todavía: busca por texto y comprueba las etiquetas con `leer_nota`). |
| `leer_nota` | `idNota` | `{ id, titulo, cuadernoId, cuaderno, etiquetas, modificada, contenidoMarkdown }` |
| `listar_cuadernos` | `cursor?` | `{ cuadernos: [{ id, nombre, notas }], siguienteCursor? }` (cuadernos no archivados; `notas` = número de notas). |
| `crear_nota` | `titulo`, `contenidoMarkdown`, `cuadernoId?`, `carpeta?` (`"Desde IA"`) | Crea la nota (deshacible). Pasará a borrador; prefiere `proponer_borrador`. |
| `importar_markdown` | `titulo`, `markdown`, `idNotaExistente?`, `cuadernoId?`, `carpeta?`, `modo?` (`crear` \| `anadir` \| `reemplazar`) | Crea o amplía una nota respetando bloques. |
| `editar_nota` | `idNota`, `titulo?`, `contenidoMarkdown?` | Pide confirmación en la app. |
| `borrar_nota` | `idNota` | Pide confirmación; la nota va a la papelera (30 días, deshacible). |
| `crear_cuaderno` | `nombre`, `padreId?`, `color?` | Directo. |
| `renombrar_cuaderno` | `cuadernoId`, `nombre` | Pide confirmación. |
| `mover_nota` | `idNota`, `cuadernoId` (o `null` para la raíz) | Directo, deshacible. |
| `etiquetar_nota` | `idNota`, `etiquetas` (hasta 50, de 1 a 60 caracteres) | **Reemplaza** la lista de etiquetas. |
| `fijar_nota` | `idNota`, `fijada` (booleano) | Directo. |
| `leer_tablero` | `idNota` | Tablero en el formato de `mynotes://ayuda/tablero`. |

## Estudio (permiso `estudio:*`)

| Herramienta | Argumentos | Devuelve / efecto |
|---|---|---|
| `leer_mazo` | `idMazo`, `cursor?` | `{ mazo, tarjetas, siguienteCursor? }` (50 tarjetas por página). |
| `leer_test` | `idTest` | Test con preguntas y ajustes. |
| `crear_tarjetas` | `tarjetas` (`[{ anverso, reverso }]`, 1–1000), `tituloMazo?`, `cuadernoId?` | Crea el mazo directamente. |
| `editar_tarjetas` | `idMazo`, `tituloMazo?`, `tarjetasAnadir?` | Pide confirmación. |
| `leer_banco_preguntas` | `categoria?`, `etiqueta?`, `tipo?`, `texto?`, `limite?` (1–50, por defecto 30), `cursor?` | `{ total, preguntas, categorias, siguienteCursor? }`: preguntas reutilizables con categoría, etiquetas y tipo. |
| `leer_resultados_estudio` | `cuadernoId?`, `idTest?`, `idMazo?`, `limite?` (1–50, por defecto 20), `agregado?`, `cursor?` | `{ intentos, totalTarjetas, agregado?, siguienteCursor? }`: fallos recientes; con `agregado: true`, por test: facilidad, discriminación, distractores, dominio por tema y preguntas más falladas. |

## Borradores

| Herramienta | Argumentos | Efecto |
|---|---|---|
| `proponer_borrador` | `tipo` (`nota` \| `test` \| `mazo` \| `tablero`), `titulo`, `cuadernoId?`, `comentario?`; según el tipo: `contenidoMarkdown` e `idNota?` (nota), `tarjetas` (mazo), `descripcion`, `preguntas`, `ajustes`, `idTest?`, `guardarEnBanco?` (test), `tablero` e `idNota?` (tablero) | Llega a la bandeja de la app (Ajustes → Asistentes). No se guarda hasta que la persona acepta. |

## Cuenta (permiso `cuenta:leer`, funcionan con la app cerrada)

| Herramienta | Argumentos | Devuelve |
|---|---|---|
| `mi_cuenta` | — | `{ plan: { clave, nombre }, estado, periodo?, funciones, mcp: { usadas, limite, restantes, reinicio } }`: plan, funciones activas y llamadas MCP del día. Sin correos ni datos personales. |
| `mis_creditos` | — | `{ saldo, reservado, deuda, cupoPeriodo, consumoMes, vence?, recargas: { cantidad, creditos } }` |

**Cuota diaria.** Cada llamada a cualquier herramienta consume una de la cuota MCP del día (Gratis 200, Pro 2000, Institución 10 000; se reinicia a medianoche UTC). Agrupa el trabajo: busca una vez y lee solo lo necesario.

## Recursos

`mynotes://ayuda/formatos`, `mynotes://ayuda/evaluacion`, `mynotes://ayuda/tablero`.

Los nombres de herramienta pueden aparecer con un prefijo del cliente (p. ej. `mcp__mynotes__buscar_notas`); es el mismo servidor.
