# Herramientas del servidor MCP de MyNotes.Science

Argumentos exactos (con `?` los opcionales) y lo que devuelven. Si el cliente muestra un esquema distinto en `tools/list`, manda el del cliente: el servidor puede haber añadido campos.

**Resultados.** Cada herramienta devuelve `structuredContent` (el objeto de la columna «Devuelve») y un texto breve; lee el objeto estructurado. Las respuestas de más de 200 KB se rechazan con `LIMITE_EXCEDIDO`.

**Paginación.** Las listas (`buscar_notas`, `listar_cuadernos`, `leer_mazo`, `leer_banco_preguntas`, `leer_resultados_estudio`) devuelven como mucho 50 elementos y, si hay más, un `siguienteCursor`. Para la página siguiente repite la llamada con los mismos argumentos y `cursor: <siguienteCursor>`. Sin `siguienteCursor` no hay más páginas. El cursor es opaco: no lo construyas ni lo modifiques.

## Notas y cuadernos (permiso `notas:*`)

| Herramienta | Argumentos | Devuelve / efecto |
|---|---|---|
| `buscar_notas` | `consulta` (1–500), `limite?` (1–50, por defecto 20), `cursor?` | `{ notas: [{ id, titulo, cuadernoId, cuaderno, fragmento, modificada }], siguienteCursor? }`. Búsqueda de texto completo; **no filtra por etiqueta** (no hay filtro de etiquetas todavía: busca por texto y comprueba las etiquetas con `leer_nota`). |
| `leer_nota` | `idNota` | `{ id, titulo, cuadernoId, cuaderno, etiquetas, modificada, contenidoMarkdown, informe? }` |
| `listar_cuadernos` | `cursor?` | `{ cuadernos: [{ id, nombre, notas }], siguienteCursor? }` (cuadernos no archivados; `notas` = número de notas). |
| `crear_nota` | `titulo`, `contenidoMarkdown`, `cuadernoId?`, `carpeta?` (`"Desde IA"`) | Propone la nota como borrador en la bandeja; solo se crea directamente (deshacible) si la persona marcó «Aceptar siempre» para este asistente. Con la app cerrada, ver «Buzón cifrado». |
| `crear_informe` | `plantilla` (`laboratorio` \| `preinforme` \| `guia` \| `bitacora` \| `blanco`), `titulo?`, `cuadernoId?`, `identificacion?` (`institucion`, `asignatura`, `codigo`, `grupo`, `numero`, `tituloPractica`, `fecha`, `docente`, `integrantes`) | Crea una nota de tipo Informe desde plantilla y permite rellenar su identificación inicial. Con la app cerrada, ver «Buzón cifrado». |
| `importar_markdown` | `titulo`, `markdown`, `idNotaExistente?`, `cuadernoId?`, `carpeta?`, `modo?` (`crear` \| `anadir` \| `reemplazar`) | Borrador de nota en la bandeja (`crear`, `reemplazar`); `anadir` amplía una nota existente directamente. Con «Aceptar siempre» se aplica sin bandeja. Con la app cerrada, ver «Buzón cifrado». |
| `editar_nota` | `idNota`, `titulo?`, `contenidoMarkdown?` | Pide confirmación en la app. |
| `editar_identificacion_informe` | `idNota`, `institucion?`, `asignatura?`, `codigo?`, `grupo?`, `numero?`, `tituloPractica?`, `fecha?`, `docente?`, `integrantes?` | Rellena o actualiza la identificación de un informe existente tras confirmación en la app. |
| `borrar_nota` | `idNota` | Pide confirmación; la nota va a la papelera (30 días, deshacible). |
| `crear_cuaderno` | `nombre`, `padreId?`, `color?` | Directo. |
| `renombrar_cuaderno` | `cuadernoId`, `nombre` | Pide confirmación. |
| `mover_nota` | `idNota`, `cuadernoId` (o `null` para la raíz) | Directo, deshacible. |
| `etiquetar_nota` | `idNota`, `etiquetas` (hasta 50, de 1 a 60 caracteres) | **Reemplaza** la lista de etiquetas. |
| `fijar_nota` | `idNota`, `fijada` (booleano) | Directo. |
| `leer_tablero` | `idNota` | Tablero en el formato de `mynotes://ayuda/tablero`. |
| `proponer_marcas_nota` | `idNota`, `propuestas` (`bloqueId`, `inicio`, `fin`, `textoEsperado`, `trazo`, `color`, `motivo`) | Propone marcas de lectura sobre el texto; la persona acepta o descarta cada una. Permiso `notas:crear`. |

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

Ideas, errores y quejas en la comunidad de MyNotes.Science. Todas respetan si la función Propuestas está activa en la cuenta.

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `listar_propuestas` | `propuestas:leer` | `fase?` (`votacion` \| `aceptada` \| `en_curso` \| `hecha` \| `descartada`), `categoria?` (`idea` \| `queja` \| `error`), `orden?` (`votos` \| `recientes`), `q?`, `cursor?` | Propias e ideas/errores públicos en fases, 20 por página, con `siguienteCursor?`. |
| `leer_propuesta` | `propuestas:leer` | `id` (UUID de `listar_propuestas`) | Propuesta con su fase, votos, comentarios visibles y respuestas del equipo. |
| `crear_propuesta` | `propuestas:crear` | `categoria` (`idea` \| `queja` \| `error`), `titulo` (3–120), `cuerpo` (1–4000) | Ideas y errores son públicos desde el envío (fase `votacion`) y muestran el **nombre de perfil**; las quejas son privadas. **Pide confirmación antes de publicar.** Máx. 5 al día (`LIMITE_EXCEDIDO`). |
| `votar_propuesta` | `propuestas:crear` | `id` (UUID), `voto` (`a_favor` \| `en_contra` \| `ninguno`) | Emite o retira el voto en una propuesta pública. |
| `comentar_propuesta` | `propuestas:crear` | `id` (UUID), `cuerpo` (1–1000) | Publica un comentario en una propuesta con el **nombre de perfil**. **Pide confirmación antes de publicar.** |

Usa `crear_propuesta` y `comentar_propuesta` solo si la persona lo pide y tras enseñarle el texto que se publicará (y advertirle si será público con su nombre de perfil).

## Estudio ampliado (app abierta)

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `listar_mazos` | `estudio:leer` | `limite?`, `cursor?` | Mazos con total, pendientes hoy y nuevas; el id es el nombre. |
| `listar_tests` | `estudio:leer` | `limite?`, `cursor?` | Tests con modo, nº de preguntas e intentos. |
| `repasos_pendientes` | `estudio:leer` | `idMazo?`, `cursor?` | Cola de hoy por mazo y tiempo estimado; sin texto de tarjetas. |
| `estadisticas_estudio` | `estudio:leer` | `dias?`, `periodo?` | Estados, retención real y objetivo, racha, carga a 14 días, temas flojos. |
| `suspender_tarjeta` | `estudio:editar` | `idTarjeta`, `suspender?` | Directo, deshacible, encolable. |
| `eliminar_tarjeta` | `estudio:editar` | `idTarjeta` | Quita del mazo tras confirmación explícita en la app (siempre, aunque haya aceptación automática); se puede restaurar desde el registro. Requiere app abierta; no se encola. |
| `eliminar_mazo` | `estudio:editar` | `idMazo` | Quita el mazo completo tras confirmación en la app, que dice cuántas tarjetas se borran; restaurable desde el registro. Requiere app abierta; no se encola. |
| `mover_mazo` | `estudio:editar` | `idMazo`, `cuadernoId` (o `null`) | Cambia el mazo de cuaderno; `null` lo deja sin cuaderno. Deshacible. |
| `mover_tarjetas` | `estudio:editar` | `idsTarjeta` (hasta 200), `idMazo` | Mueve tarjetas a otro mazo conservando el historial; o todas o ninguna. Deshacible. |
| `tests_estadisticas` | `estudio:leer` | `cuadernoId?`, `etiquetas?`, `testId?`, `periodo?` (`30`, `90`, `365`), `modo?` | Resumen, evolución, medias por cuaderno, etiqueta, tema y tipo, y preguntas más falladas por identificador. Sin respuestas ni enunciados. |
| `ver_acuario` | `estudio:leer` | ninguno | Elementos desbloqueados, cuáles están colocados y cuántas sesiones faltan para el siguiente. Sin sesiones, temas ni notas. |
| `mover_elemento_acuario` | `estudio:editar` | `idElemento`, `x` (0 a 100), `y` | Coloca o mueve algo ya desbloqueado (agua: `y` 19,34 a 77,5; arena: 82,5 a 92,5; superficie: 65). No durante el enfoque. Deshacible. |
| `empezar_practica_libre` | `estudio:leer` | exactamente uno: `mazo`, `notaId` o `cuadernoId` | Abre práctica libre en la app y devuelve `{ cantidad }`. No altera vencimientos; requiere app abierta. |
| `reiniciar_tarjeta` | `estudio:editar` | `idTarjeta` | Deja la tarjeta como nueva; directo, deshacible, encolable. |
| `practicar` | `estudio:editar` | `idMazo?`, `idTarjeta?`, `revelar?`, `calificacion?` (1–4) | Una tarjeta por llamada; `calificacion` registra FSRS. No encolable. |
| `iniciar_pomodoro` | `estudio:editar` | `modo?` (`pomodoro` \| `personalizado` \| `sin-limite`), `preajuste?` (`25-5` \| `50-10` \| `libre` \| `personalizado`), `duracionMinutos?`, `descansoCortoMinutos?`, `descansoLargoMinutos?`, `ciclosHastaLargo?`, `etiqueta?`, `idNota?` | Inicia el temporizador con ciclo, descansos, tema y nota asociada opcionales. No inicia otro si ya hay uno activo. |
| `pausar_pomodoro` | `estudio:editar` | `accion?` (`pausar` \| `reanudar` \| `saltar` \| `detener`) | Pausa, reanuda, salta a la siguiente fase de enfoque o descanso, o detiene el temporizador. |
| `estado_pomodoro` | `estudio:leer` | `incluirHistorial?` | Ciclo, fase, `faseCiclo` (enfoque o descanso), descansos, tema, nota asociada y segundos; con `incluirHistorial: true`, últimas sesiones y piezas del acuario. |

## Lecturas (permisos `lectura:leer` y `lectura:editar`, app abierta)

| Herramienta | Argumentos | Devuelve / efecto |
|---|---|---|
| `listar_lecturas` | `limite?`, `cursor?` | PDF y EPUB con `idLectura`, título y formato. |
| `leer_lectura` | `idLectura`, `desde?`, `hasta?`, `cursor?` | Texto por página (PDF) o capítulo (EPUB) desde 1; máx. 10 unidades y ~100 000 caracteres. |
| `leer_marcas` | `idLectura?`, `tipo?`, `limite?`, `cursor?` | Resaltados, subrayados, marcadores y notas. |
| `crear_marca` (`lectura:editar`) | `idLectura`, `numero`, `cita?`, `tipo?`, `color?`, `comentario?`, `trazo?` (`circulo`, `subrayado`, `resaltado`, `corchetes`, `tachado`, `flecha`) | Directo, deshacible, encolable. La cita se copia del texto leído. |

Prompt `resumir_lectura` (`idLectura`, `desde`, `hasta`, `texto`).

## Cálculo, fórmulas y química (app abierta)

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `calcular` | `calculo:usar` | `expresion`, `operacion?` (`simplificar`, `derivar`, `integrar`, `resolver`, `evaluar`, `unidades`), `variable?`, `unidadDestino?` | Resultado del CAS local o de la calculadora. |
| `graficar` | `calculo:usar` | `expresion?`, `datos?`, `csv?`, `desde?`, `hasta?`, `titulo?` | Puntos y descripción de la gráfica. |
| `buscar_formula` | `notas:leer` | `consulta`, `cuadernoId?`, `cursor?` | Fórmulas encontradas en notas. |
| `insertar_formula` | `notas:crear` | `idNota`, `latex`, `enBloque?`, `recuadrada?`, `comentario?` | Borrador en la bandeja. No encolable. |
| `describir_molecula` | `calculo:usar` | `smiles?`, `formula?` | Fórmula, masa molar y propiedades. |
| `buscar_molecula` | `notas:leer` | `consulta`, `cursor?` | Por subestructura (SMILES) o por texto. |
| `insertar_molecula` | `notas:crear` | `idNota`, `smiles`, `nombre?`, `comentario?` | Borrador en la bandeja. No encolable. |

## Búsqueda, grafo y referencias por cuaderno (app abierta)

Permisos: `buscar`, `leer_grafo` y `leer_bibliografia` con `notas:leer`; `enlazar_notas`, `agregar_referencia`, `crear_comentario` y `responder_comentario` con `notas:editar`.

| Herramienta | Argumentos | Devuelve / efecto |
|---|---|---|
| `buscar` | `consulta`, `tipos?`, `cursor?` | Notas, lecturas, mazos (id = nombre) y tests. |
| `leer_grafo` | `notaId?`, `destinoId?`, `cursor?` | Grafo completo, vecinos de una nota o ruta más corta. |
| `enlazar_notas` | `origenId`, `destinoId` | Añade `[[Título]]` al final de la nota de origen; directo, deshacible, encolable. |
| `leer_bibliografia` | `cuadernoId?`, `notaId?`, `cursor?` | Referencias de un cuaderno (`cuadernoId` o el de `notaId`), o solo las citadas en `notaId`. |
| `agregar_referencia` | `doi?`, `bibtex?`, `isbn?` + `titulo?`, `cuadernoId?`, `notaId?` | Añade la referencia al cuaderno (`cuadernoId` o el de `notaId`) y opcionalmente la cita con `[@clave]`; encolable. |

## Python y Lean (notas de tipo `python`, app abierta)

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `listar_cuadernos_python` | `notas:leer` | `limite?`, `cursor?` | Notas de tipo `python` con título, número de celdas y fecha. |
| `leer_cuaderno_python` | `notas:leer` | `idCuaderno`, `incluirSalidas?`, `cursor?` | Celdas (Python, Lean y Markdown) de una nota `python` con salidas en texto. |
| `ejecutar_celda` | `python:ejecutar` | `idCuaderno?`, `idCelda?`, `codigo?`, `idEjecucion?`, `esperaSegundos?` (1–10) | Confirmación en la app la primera vez; si no termina: `estado: "en_curso"` + `idEjecucion`. |
| `proponer_cuaderno_python` | `notas:crear` | `titulo`, `celdas`, `comentario?` | Propone una nota de tipo `python` como borrador; encolable. |
| `comprobar_lean` | `calculo:usar` | `fuente?`, `idDemostracion?`, `idEjecucion?`, `esperaSegundos?` | Comprueba texto Lean o celdas Lean de una nota `python` (`idDemostracion`); patrón `en_curso`. |
| `proponer_demostracion` | `notas:crear` | `titulo`, `bloques`, `comentario?` | Propone una nota Python con bloques Lean como borrador; encolable. |

## Tinta y diagramas (app abierta)

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `leer_lienzo` | `notas:leer` | `idNota`, `bloqueId?`, `limite?`, `cursor?` | Tinta reconocida como texto y LaTeX; `completo` y `aviso`. |
| `convertir_tinta` | `notas:crear` | `idNota`, `destino` (`latex` \| `bloques`), `bloqueId?`, `comentario?` | Borrador. No encolable. |
| `crear_diagrama` | `notas:crear` | `familia` (`flujo`, `clases`, `secuencia`, `estados`, `mapa`, `mapaMental`), `codigo`, `idNota?`, `titulo?`, `comentario?` | Borrador validado; encolable. |

## Aula del docente (app abierta; `ROL_REQUERIDO` si no es docente ni propietario)

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `listar_miembros` | `aula:leer` | `claseId`, `limite?`, `cursor?` | Miembros y grupos; correos enmascarados. |
| `proponer_tarea` | `aula:crear` | `claseId`, `origenTipo` (`test` \| `mazo`), `origenId`, `titulo?`, `instrucciones?`, `limite?`, `comentario?` | Borrador; se asigna en la app; encolable. |
| `leer_entrega` | `aula:calificar` | `claseId`, `salaId?`, `limite?`, `cursor?` | Copias con estado, fechas y calificación; sin el trabajo. |
| `proponer_correccion` | `aula:calificar` | `claseId`, `salaId`, `comentario`, `nota?` o `puntosPorCriterio?` | Borrador; la nota se publica en la app. |
| `invitar_alumnos` | `aula:gestionar` | `claseId`, `correos` (máx. 50) | Confirmación en la app antes de enviar. |

## Puntos, álbum, ropa y temporada (app abierta)

Todo lo que gasta puntos o monedas lo confirma la persona en la app. Consulta antes (`ver_*`) para usar ids, precios y saldos reales.

| Herramienta | Permiso | Argumentos | Efecto |
|---|---|---|---|
| `ver_puntos` | `cuenta:leer` | — | Puntos ganados, gastados y disponibles, y objetos de la estantería con precio. |
| `conseguir_objeto` | `estudio:editar` | `id` (de `ver_puntos` o el premio de `ver_temporada`) | Gasta puntos o monedas de la temporada en curso; si ya estaba no cobra. |
| `ver_temporada` | `cuenta:leer` | — | Temporadas en curso y próximas, misiones de hoy y premio. No incluye cumpleaños ni celebraciones a elección (datos personales). |
| `ajustar_temporada` | `estudio:editar` | `nivel?` (`completa` \| `discreta` \| `ninguna`), `quitarEdicionActual?` | Indica al menos uno; la persona confirma. |
| `ver_pegatinas` | `cuenta:leer` | — | Álbum por secciones, precios y premios por recoger. |
| `conseguir_pegatina` | `estudio:editar` | exactamente uno de `id`, `sobre: true` o `premioSeccion` | Compra una pegatina o un sobre, o recoge el premio de una sección completa. |
| `ver_ropa` | `cuenta:leer` | — | Prendas de Axi: cuáles hay, cuáles lleva y cómo se consiguen. |
| `conseguir_ropa` | `estudio:editar` | `id` (de `ver_ropa`) | Compra una prenda; se puede deshacer durante 2 minutos. |
| `vestir_axi` | `estudio:editar` | `poner?`, `quitar?` | Pone o quita prendas que ya se tienen; deshacible. |

## Pegatinas sobre la hoja de una nota

Solo en notas de documento y con pegatinas que la persona ya tiene (`ver_pegatinas`). No desplazan el texto y cada cambio se puede deshacer. `x` es el centro como fracción del ancho de la hoja (0–1); `y`, el centro en px de hoja desde el borde superior del bloque; `tamano`, el lado en px (32–384; 96 al ponerla); `giro`, en grados.

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `poner_pegatina_nota` | `notas:editar` | `idNota`, `pegatina`, `bloqueId?` (por defecto, el primero), `x?`, `y?`, `tamano?`, `giro?` | `{ idPegatina, bloqueId }`. Encolable: con la app cerrada, ver «Buzón cifrado». |
| `mover_pegatina_nota` | `notas:editar` | `idNota`, `idPegatina`, `bloqueId?`, `x?`, `y?`, `tamano?`, `giro?` | `{ idPegatina, bloqueId }`; lo omitido no cambia. Requiere la app abierta. |
| `quitar_pegatina_nota` | `notas:editar` | `idNota`, `idPegatina` | `{ idPegatina, quitada }`; la pegatina sigue en el álbum. Requiere la app abierta. |

## Encargos a los computadores de la persona (app abierta)

El trabajo lo hace un computador de la cuenta con «Aceptar encargos de mis dispositivos» activado; si está cerrado, empieza al abrirlo. No usa la nube de IA ni gasta créditos. El resultado se revisa en la app antes de guardarse: **no digas que ya está hecho**.

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `ver_encargos_computador` | `notas:leer` | — | `{ computadores: [{ nombre, enLinea, acepta, modelo, esteEquipo }], encargos: [{ origenId, tipo, titulo?, estado, pausado, computador, porcentaje?, error? }] }`. `porcentaje` solo aparece si el computador lo envió. |
| `pedir_encargo_computador` | `notas:editar` | `tipo` (`transcribir` \| `tarjetas` \| `test` \| `resumen` \| `leer-pdf` \| `formulas`), `origenId`, `computador?` (nombre), `idioma?` (`es` \| `en`) | `{ origenId, tipo, computador, estado, enLinea }`. `origenId` es la grabación (`transcribir`), la nota (`tarjetas`, `test`, `resumen`) o la huella SHA-256 del PDF guardado en la app (`leer-pdf`, `formulas`). Si hay varios computadores y no se indica cuál, puede pedir que lo elijas. |
| `cancelar_encargo_computador` | `notas:editar` | `origenId` | `{ origenId, estado }`. No borra el origen. |

## Laboratorio (app abierta)

| Herramienta | Permiso | Argumentos | Devuelve / efecto |
|---|---|---|---|
| `resolver_algebra` | `calculo:usar` | `ecuaciones` o `matriz` (solo uno), `metodo?` (`gauss` \| `gauss-jordan` \| `cramer` \| `inversa` \| `minimos-cuadrados`) | Solución exacta en fracciones, clasificación y pasos. |
| `derivar_integrar` | `calculo:usar` | `operacion` (`derivar` \| `integrar` \| `integral_definida`), `expresion`, `variable?`, `desde?`, `hasta?` | Resultado con los pasos. |
| `analizar_estructura` | `calculo:usar` | `entrada`, `tipo?` (`formula` \| `smiles`) | Con fórmula: Hill, átomos, carga y masa molar. Con SMILES solo dice si es válido. |
| `simular` | `calculo:usar` | `modeloId`, `parametros?`, `pasos?` (1–600), `delta?` | Lecturas del modelo. Un `modeloId` desconocido devuelve la lista de los válidos. |
| `mezclar_sustancias` | `calculo:usar` | `sustancias` (2–6), `condicion?` (`mezcla` \| `calentamiento` \| `ignicion`), `mmol?` | Reacción comprobada, «sin reacción», aviso de peligro sin cantidades, o «No lo sé». |
| `insertar_resultado_laboratorio` | `notas:crear` | `idNota`, `contenidoMarkdown`, `titulo?`, `comentario?` | Borrador en la bandeja; la nota no cambia hasta que la persona lo acepta. |

## Láminas y reacciones (app abierta)

| Herramienta | Permiso | Argumentos | Efecto |
|---|---|---|---|
| `calcular_lamina` | `calculo:usar` | `lamina` (p. ej. `pendulo`, `gas`, `lente`, `reaccion`, `titula`), `valores?` | Lecturas de la lámina o reacción balanceada con masas y calor; no comprueba que la reacción ocurra. |
| `insertar_lamina` | `notas:crear` | `idNota`, `lamina`, `valores?`, `comentario?` | Borrador en la bandeja. |

## Rutinas, orden y app (app abierta)

| Herramienta | Permiso | Argumentos | Efecto |
|---|---|---|---|
| `listar_rutinas` | `estudio:leer` | — | Rutinas de estudio. Si Google no responde a tiempo, muestra la copia del dispositivo (`actualizadas: false`). |
| `buscar_huecos` | `estudio:leer` | `fecha?`, `periodo?` (`dia` \| `semana`), `minimoMin?` | Ratos libres entre las 8:00 y las 20:00; `googleConsultado: false` indica que no se miró Google. |
| `editar_rutina` | `estudio:editar` | `accion` (`crear` \| `cambiar` \| `pausar` \| `reanudar` \| `borrar`), `id?`, `titulo?`, `fecha?`, `hora?`, `duracionMin?`, `avisoMin?`, `dias?` (0 domingo a 6 sábado), `veces?` | La persona confirma; necesita Google Calendar. `pausar` y `reanudar` solo llevan `id`: en pausa no avisa (tampoco Google) ni ocupa huecos; `listar_rutinas` lo indica en `pausada`. |
| `describir_cuaderno` | `notas:editar` | `cuadernoId`, `texto` (máx. 400) | Reemplaza la descripción de la portada; deshacible. |
| `crear_etiqueta` | `notas:editar` | `nombre` («/» anida) | Crea una etiqueta suelta; deshacible. |
| `listar_enlaces_rotos` | `notas:leer` | `limite?`, `cursor?` | Enlaces a notas que no existen. |
| `arreglar_enlace` | `notas:editar` | `titulo`, `accion` (`enlazar` \| `crear` \| `quitar`), `idNota?` | Cambiar y quitar piden confirmación; deshacible. |
| `ver_tareas_en_marcha` | `cuenta:leer` | — | Tareas del centro «En marcha» y cuáles se pueden cancelar. |
| `cancelar_tarea` | `estudio:editar` | `id` | La persona confirma. |
| `abrir_modulo` | `cuenta:leer` | `modulo` (lista cerrada) | Lleva la app abierta a un módulo; no abre direcciones. |

## Comunidad y grabaciones

| Herramienta | Permiso | Argumentos | Efecto |
|---|---|---|---|
| `buscar_comunidad` | `comunidad:leer` | `texto?`, `materia?`, `nivel?`, `tipo?`, `orden?`, `limit?`, `offset?` | Publicaciones compartidas; solo lectura. |
| `leer_publicacion_comunidad` | `comunidad:leer` | `id` | Detalle de una publicación. |
| `votar_publicacion_comunidad` | `comunidad:votar` | `id`, `meSirve` (booleano) | Fija el «Me sirve» en nombre de la persona; repetir no lo deshace. |
| `preguntas_buscar` | `comunidad:leer` | `texto?`, `materia?`, `estado?` (`todas` \| `sin_responder` \| `resueltas` \| `mias`), `limit?` (1–50), `offset?` | `{ preguntas, total }`. Úsala antes de preparar una pregunta: puede estar respondida. |
| `pregunta_leer` | `comunidad:leer` | `id` | `{ pregunta }` con sus respuestas y comentarios. |
| `pregunta_borrador` | `comunidad:crear` | `titulo` (≤160), `texto`, `materia?`, `idioma?` (`es` \| `en`) | Deja un borrador en el equipo; **no publica**. Devuelve `ruta` para abrirlo. |
| `respuesta_borrador` | `comunidad:crear` | `preguntaId`, `texto` | Igual, como respuesta a una pregunta. |
| `publicacion_clonar` | `comunidad:crear` | `publicacionId`, `cuadernoId?` | Crea una copia privada tras confirmarlo la persona. Devuelve tipo, id local, origen y licencia. |
| `copia_comparar` | `comunidad:leer` | `tipo` (`nota` \| `cuaderno` \| `test` \| `mazo`), `raiz` (id local) | Qué bloques cambió la persona respecto a lo clonado y si hay versión más nueva. |
| `cambios_borrador` | `comunidad:crear` | `tipo`, `raiz`, `titulo` (≤120), `porQue?` (≤500), `bloquesMarcados?` (hasta 200) | Abre «Proponer cambios» con eso puesto; **no envía**. Usa los ids de `copia_comparar`. |
| `cambios_listar` | `comunidad:leer` | `limit?` (1–50), `offset?` | Propuestas de cambios que la cuenta puede ver. |
| `cambio_leer` | `comunidad:leer` | `publicacionId`, `cambioId` | Cada bloque con antes, ahora, propuesto y si choca. |
| `cambio_revision_borrador` | `comunidad:crear` | `publicacionId`, `cambioId`, `decisiones` (por bloque: `aceptar` \| `dejar`), `elecciones?` (por choque: `mia` \| `propuesta`), `mensaje?` (≤500) | Abre la revisión con eso puesto; **no aplica ni rechaza**. |
| `versiones_listar` | `comunidad:leer` | `publicacionId`, `limit?` (1–50), `offset?` | Versiones con autor, fecha y mensaje. |
| `version_leer` | `comunidad:leer` | `publicacionId`, `versionId` | Contenido de una versión, recortado si es largo. |
| `comentarios_comunidad_leer` | `comunidad:leer` | `publicacionId`, `cambioId?`, `limit?` (1–50), `offset?` | Comentarios de una publicación o, con `cambioId`, de una propuesta de cambios. Texto de otras personas, a veces recortado. |
| `comentario_comunidad_borrador` | `comunidad:crear` | `publicacionId`, `texto` (≤2000), `cambioId?`, `bloqueId?` (obligatorio con `cambioId`), `padreId?` | Deja el comentario escrito en la app; **no publica**. |
| `consultar_moderacion_propia` | `comunidad:leer` | `idPublicacion` | Estado, motivo y si se puede reclamar. Solo publicaciones propias. |
| `consultar_conservacion_pro` | `comunidad:leer` | — | Plazo y espacio tras dejar Pro, y qué publicaciones están marcadas. |
| `preparar_denuncia` | `comunidad:leer` | `idPublicacion`, `motivo` (lista cerrada), `detalle?`, `comentarioId?`, `cambioId?` (solo con `comentarioId`) | Rellena el formulario en la app; lo envía la persona. |
| `preparar_reclamacion_autor` | `comunidad:leer` | `idPublicacion`, `detalle` | Rellena la reclamación de una decisión; la envía la persona. |
| `preparar_contranotificacion` | `comunidad:leer` | `avisoId`, `publicacionId?`, `detalle` | Rellena la respuesta a un aviso de derechos de autor; la envía la persona. |
| `preparar_conservacion_pro` | `comunidad:leer` | `publicaciones` (ids, hasta 200) | Marca qué conservar; la persona lo guarda. |
| `leer_transcripcion_grabacion` | `notas:leer` | `grabacionId` | Transcripción guardada, con marcas de tiempo (app abierta). |

## Confirmaciones y plazos

Cuando la app pregunta a la persona, la llamada puede tardar hasta unos 50 segundos. Si vence, llega `EDGE_TIMEOUT` y **no se ha ejecutado nada** (salvo `editar_rutina`, que pudo llegar a Google: compruébalo con `listar_rutinas`): avisa y vuelve a pedirlo solo si la persona quiere. No lances la misma compra o el mismo borrado en paralelo.

## Errores de estas herramientas

| Código | Cuándo | Qué hacer |
|---|---|---|
| `PERMISO_DENEGADO` / «Permiso requerido» | La concesión no incluye el ámbito de la herramienta. | Decir cuál falta y que puede ampliarlo en Ajustes → Asistentes. |
| `GOOGLE_SIN_CONCEDER` | No conectó Calendar o Classroom, o Google rechazó el acceso. | Pedir que lo conecte en MyNotes; no reintentar. |
| `ROL_REQUERIDO` | Herramienta de docente (`resumen_entregas_clase`, `listar_miembros`, `leer_entrega`…) sin serlo en la clase. | Explicarlo; el estudiante usa `leer_pendientes_clase`. |
| `NO_ENCONTRADO` | Id de clase, curso o propuesta inexistente. | Volver a listar para obtener ids reales. |
| `VALIDACION_INVALIDA` | Fechas sin zona horaria, rango mayor de un año, texto fuera de longitud. | Corregir el campo indicado y reenviar. |
| `LIMITE_EXCEDIDO` | Más de 5 propuestas al día, u otro límite. | Informar y no insistir hoy. |

## Cuenta (permiso `cuenta:leer`, funcionan con la app cerrada)

| Herramienta | Argumentos | Devuelve |
|---|---|---|
| `mi_cuenta` | — | `{ plan: { clave, nombre }, estado, periodo?, funciones, mcp: { usadas, limite, restantes, reinicio }, espacio: { salas, buzon, comunidad, nube } }`: plan, funciones activas, llamadas MCP del día y espacio usado y permitido en bytes. Sin correos ni datos personales. |
| `mis_creditos` | — | `{ saldo, reservado, deuda, cupoPeriodo, consumoMes, vence?, recargas: { cantidad, creditos } }` |

**Cuota diaria.** Cada llamada a cualquier herramienta consume una de la cuota MCP del día (Gratis 200, Pro 2000, Institución 10 000; se reinicia a medianoche UTC). Agrupa el trabajo: busca una vez y lee solo lo necesario.

## Comentarios de notas

| Herramienta (permiso) | Argumentos | Notas |
| --- | --- | --- |
| `leer_comentarios` (`notas:leer`) | `idNota`, `incluirResueltos?`, `limite?` (hasta 50), `cursor?` | Exige además el permiso de lectura de comentarios del cuaderno. No devuelve nombres. |
| `crear_comentario` (`notas:editar`) | `idNota`, `idBloque`, `texto` (hasta 5000), `cita?` (hasta 500) | Encolable. Queda marcado como de un asistente. |
| `responder_comentario` (`notas:editar`) | `idNota`, `idComentario`, `texto` | Encolable. |
| `resolver_comentario` (`notas:editar`) | `idNota`, `idComentario` | Confirmación en la app. |
| `borrar_comentario` (`notas:editar`) | `idNota`, `idComentario`, `idRespuesta?` | Confirmación en la app. |

## Buzón cifrado (app cerrada, escrituras)

Si la app no está abierta, las escrituras encolables (`proponer_borrador`, `crear_nota`, `crear_informe`, `importar_markdown`, `etiquetar_nota`, `fijar_nota`, `crear_cuaderno`, `suspender_tarjeta`, `reiniciar_tarjeta`, `crear_marca`, `proponer_cuaderno_python`, `proponer_demostracion`, `crear_diagrama`, `proponer_tarea`, `enlazar_notas`, `agregar_referencia`, `crear_comentario` y `responder_comentario`) **no fallan**: el servidor cifra la petición extremo a extremo con la clave pública de la cuenta (ECDH P-256 + HKDF-SHA-256 + AES-256-GCM) y la deja en un buzón que solo la app de la persona puede descifrar. La respuesta trae `structuredContent` con `{ encolado: true, id, expira, mensaje }`. **Todavía no ha cambiado nada en la biblioteca.**

- Al abrir MyNotes con sesión, la app descarga el buzón: los borradores y notas pasan a la bandeja para que la persona los acepte; los cambios pequeños (etiquetas, fijar, crear cuaderno) se aplican con aviso y «Deshacer».
- **Caducidad y límites:** lo no recogido caduca a los 30 días (`expira`); hasta 200 pendientes por cuenta y 256 KB por petición. Pasado el límite, `LIMITE_EXCEDIDO` o `VALIDACION_INVALIDA`.
- Si el cliente admite confirmaciones, el servidor puede preguntar primero si la persona quiere dejarlo en el buzón; si responde que no llega `CONFIRMACION_RECHAZADA`.
- No se encolan las lecturas ni lo que exige confirmación (`editar_nota`, `editar_identificacion_informe`, `borrar_nota`, `mover_nota`, `renombrar_cuaderno`, `editar_tarjetas`, `ejecutar_celda`, `invitar_alumnos`) ni `practicar`, `insertar_formula`, `insertar_molecula` y `convertir_tinta`: siguen respondiendo `APP_NO_CONECTADA`.

**Qué decir:** no afirmes que la nota «ya existe» ni «se ha creado». Di algo como: «Lo he dejado cifrado en tu buzón; llegará como borrador a tu bandeja cuando abras MyNotes.Science y podrás aceptarlo o descartarlo. Caduca en 30 días si no lo abres». Menciona la fecha de `expira` si la necesitas. Si `mensaje` viene en la respuesta, puedes apoyarte en él, sin contradecirlo.

## Recursos

`mynotes://ayuda/formatos`, `mynotes://ayuda/evaluacion`, `mynotes://ayuda/tablero`.

## Prompts (12)

`crear_test_de_nota`, `explicar_paso_a_paso`, `exportar_gemini_notebook`, `importar_gemini_notebook`, `mazo_desde_lectura`, `plan_de_estudio`, `plan_de_repaso_semanal`, `repasar_fallos`, `resumen_y_tarjetas`, `resumir_lectura`, `tablero_de_concepto`, `test_de_cuaderno`.

Los nombres de herramienta pueden aparecer con un prefijo del cliente (p. ej. `mcp__mynotes__buscar_notas`); es el mismo servidor.
