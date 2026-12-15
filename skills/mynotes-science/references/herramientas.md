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
| `crear_nota` | `titulo`, `contenidoMarkdown`, `cuadernoId?`, `carpeta?` (`"Desde IA"`) | Propone la nota como borrador en la bandeja; solo se crea directamente (deshacible) si la persona marcó «Aceptar siempre» para este asistente. Con la app cerrada, ver «Buzón cifrado». |
| `importar_markdown` | `titulo`, `markdown`, `idNotaExistente?`, `cuadernoId?`, `carpeta?`, `modo?` (`crear` \| `anadir` \| `reemplazar`) | Borrador de nota en la bandeja (`crear`, `reemplazar`); `anadir` amplía una nota existente directamente. Con «Aceptar siempre» se aplica sin bandeja. Con la app cerrada, ver «Buzón cifrado». |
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

## Hoy (permiso `estudio:leer`, requiere la app abierta)

| Herramienta | Argumentos | Devuelve / efecto |
|---|---|---|
| `leer_hoy` | — | Resumen local del día, como la pantalla Hoy: `repaso` (tarjetas pendientes y hasta 3 mazos), `temporizador` (activo, fase, modo, segundos), `testsRecientes` (hasta 3), `lecturaReciente` y `notasRecientes`. **`notasRecientes` solo aparece si la concesión también tiene `notas:leer`**; son hasta 3 y solo el título, nunca el contenido. |

Úsala al empezar una sesión de estudio («¿qué toca hoy?»). Sin la app abierta responde `APP_NO_CONECTADA`.

## Calendario y Google Classroom (funcionan con la app cerrada)

Requieren que la persona haya conectado Google Calendar o Google Classroom en MyNotes.Science. Si no lo hizo, o Google rechazó el acceso, devuelven `GOOGLE_SIN_CONCEDER` (no reintentable): explícale que debe conectarlo en MyNotes y no insistas.

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `listar_eventos` | `calendario:leer` | `desde`, `hasta` (RFC 3339 con zona, p. ej. `2026-12-14T09:00:00-05:00`; rango de hasta un año), `maximo?` (1–50, por defecto 50), `cursor?` | Eventos del calendario principal, con `siguienteCursor?`. Solo lectura. |
| `crear_evento` | `calendario:crear` | `titulo` (1–200), `inicio`, `fin` (RFC 3339 con zona), `descripcion?` (hasta 2000), `lugar?` (hasta 200) | **Escritura directa** en el calendario principal, sin confirmación previa: pregunta antes si hay dudas y, después, di exactamente qué evento creaste. |
| `listar_cursos_classroom` | `classroom:leer` | `cursor?` | Cursos activos de Classroom, con `siguienteCursor?`. Solo lectura. |
| `listar_trabajos_classroom` | `classroom:leer` | `cursoId` (de `listar_cursos_classroom`), `cursor?` | Trabajos del curso con tipo, estado y fecha límite. Solo lectura. |

Cuándo usarlas: `listar_eventos` para planificar el estudio alrededor de exámenes y clases; `crear_evento` solo si la persona pide agendar algo; `listar_cursos_classroom` → `listar_trabajos_classroom` para ver entregas pendientes en Google Classroom.

## Aula de MyNotes (permiso `aula:leer`, funcionan con la app cerrada)

Solo metadatos: los nombres de clases y de personas van cifrados y no se devuelven.

| Herramienta | Argumentos | Devuelve / efecto |
|---|---|---|
| `listar_mis_clases` | — | Clases de la persona con `claseId`, rol (docente o estudiante), si es propietaria y si está archivada. |
| `leer_pendientes_clase` | `claseId` (UUID de `listar_mis_clases`) | Para el **estudiante**: tareas con fecha límite, estado de entrega (asignada, recibida, entregada, corregida) e intentos. Sin nombres ni contenido. Para quien es docente de la clase devuelve la lista vacía: usa `resumen_entregas_clase`. |
| `resumen_entregas_clase` | `claseId` | Para el **docente**: por cada tarea, recuentos de entregas por estado (asignada, recibida, entregada, corregida, solución liberada). Sin nombres ni contenido. Sin ser docente de la clase: `ROL_REQUERIDO`. |

Empieza siempre por `listar_mis_clases` para obtener ids reales y comprobar el rol. Un `claseId` inexistente o ajeno puede responder `NO_ENCONTRADO`.

## Propuestas (permisos `propuestas:leer` y `propuestas:crear`, funcionan con la app cerrada)

Ideas, quejas y errores que las personas envían al equipo de MyNotes.Science.

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `listar_propuestas` | `propuestas:leer` | `cursor?` | Las propias y las públicas ya aprobadas, de la más reciente a la más antigua, 20 por página, con `siguienteCursor?`. |
| `leer_propuesta` | `propuestas:leer` | `id` (UUID de `listar_propuestas`) | Propuesta con sus respuestas públicas (y las privadas si es propia). |
| `crear_propuesta` | `propuestas:crear` | `categoria` (`idea` \| `queja` \| `error`), `titulo` (3–120), `cuerpo` (1–4000) | Envía la propuesta en nombre de la persona; queda **en moderación**, no se publica hasta que se apruebe. Máximo 5 al día (`LIMITE_EXCEDIDO`). |

Usa `crear_propuesta` solo si la persona lo pide y tras enseñarle el texto que enviarás.

## Errores de estas herramientas

| Código | Cuándo | Qué hacer |
|---|---|---|
| `PERMISO_DENEGADO` / «Permiso requerido» | La concesión no incluye el ámbito de la herramienta. | Decir cuál falta y que puede ampliarlo en Ajustes → Asistentes. |
| `GOOGLE_SIN_CONCEDER` | No conectó Calendar o Classroom, o Google rechazó el acceso. | Pedir que lo conecte en MyNotes; no reintentar. |
| `ROL_REQUERIDO` | `resumen_entregas_clase` sin ser docente de la clase. | Explicarlo; el estudiante usa `leer_pendientes_clase`. |
| `NO_ENCONTRADO` | Id de clase, curso o propuesta inexistente. | Volver a listar para obtener ids reales. |
| `VALIDACION_INVALIDA` | Fechas sin zona horaria, rango mayor de un año, texto fuera de longitud. | Corregir el campo indicado y reenviar. |
| `LIMITE_EXCEDIDO` | Más de 5 propuestas al día, u otro límite. | Informar y no insistir hoy. |

## Cuenta (permiso `cuenta:leer`, funcionan con la app cerrada)

| Herramienta | Argumentos | Devuelve |
|---|---|---|
| `mi_cuenta` | — | `{ plan: { clave, nombre }, estado, periodo?, funciones, mcp: { usadas, limite, restantes, reinicio } }`: plan, funciones activas y llamadas MCP del día. Sin correos ni datos personales. |
| `mis_creditos` | — | `{ saldo, reservado, deuda, cupoPeriodo, consumoMes, vence?, recargas: { cantidad, creditos } }` |

**Cuota diaria.** Cada llamada a cualquier herramienta consume una de la cuota MCP del día (Gratis 200, Pro 2000, Institución 10 000; se reinicia a medianoche UTC). Agrupa el trabajo: busca una vez y lee solo lo necesario.

## Buzón cifrado (app cerrada, escrituras)

Si la app no está abierta, `proponer_borrador`, `crear_nota`, `importar_markdown`, `etiquetar_nota`, `fijar_nota` y `crear_cuaderno` **no fallan**: el servidor cifra la petición extremo a extremo con la clave pública de la cuenta (ECDH P-256 + HKDF-SHA-256 + AES-256-GCM) y la deja en un buzón que solo la app de la persona puede descifrar. La respuesta trae `structuredContent` con `{ encolado: true, id, expira, mensaje }`. **Todavía no ha cambiado nada en la biblioteca.**

- Al abrir MyNotes con sesión, la app descarga el buzón: los borradores y notas pasan a la bandeja para que la persona los acepte; los cambios pequeños (etiquetas, fijar, crear cuaderno) se aplican con aviso y «Deshacer».
- **Caducidad y límites:** lo no recogido caduca a los 30 días (`expira`); hasta 200 pendientes por cuenta y 256 KB por petición. Pasado el límite, `LIMITE_EXCEDIDO` o `VALIDACION_INVALIDA`.
- Si el cliente admite confirmaciones, el servidor puede preguntar primero si la persona quiere dejarlo en el buzón; si responde que no llega `CONFIRMACION_RECHAZADA`.
- No se encolan las lecturas ni lo que exige confirmación (`editar_nota`, `borrar_nota`, `mover_nota`, `renombrar_cuaderno`, `editar_tarjetas`): siguen respondiendo `APP_NO_CONECTADA`.

**Qué decir:** no afirmes que la nota «ya existe» ni «se ha creado». Di algo como: «Lo he dejado cifrado en tu buzón; llegará como borrador a tu bandeja cuando abras MyNotes.Science y podrás aceptarlo o descartarlo. Caduca en 30 días si no lo abres». Menciona la fecha de `expira` si la necesitas. Si `mensaje` viene en la respuesta, puedes apoyarte en él, sin contradecirlo.

## Recursos

`mynotes://ayuda/formatos`, `mynotes://ayuda/evaluacion`, `mynotes://ayuda/tablero`.

Los nombres de herramienta pueden aparecer con un prefijo del cliente (p. ej. `mcp__mynotes__buscar_notas`); es el mismo servidor.
