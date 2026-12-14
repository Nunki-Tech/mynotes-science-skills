# Evaluación: cómo proponer exámenes válidos a la primera

Un examen se propone con `proponer_borrador` y `tipo: "test"`. Nada se guarda hasta que la persona acepta en la bandeja de la app (Aceptar, Editar o Descartar). Para añadir preguntas a un test existente (`leer_test` da su `idTest`) se envía `idTest` con solo las preguntas nuevas y, si hace falta, `ajustes`. Asignar a una Clase solo se hace desde la app.

## Campos del borrador

- `titulo` (1–300), `descripcion`, `cuadernoId` (de `listar_cuadernos`), `comentario` (por qué lo propone el asistente).
- `preguntas` (1–500). `guardarEnBanco`: al aceptar copia las preguntas al banco con su `categoria` y `etiquetas`.
- `ajustes`:
  - `modo`: `practica` o `evaluacion`; `notaAprobado` (0–1, p. ej. 0.6); `tiempoLimiteS` (0 = sin límite); `intentosMax` (0 = sin límite).
  - `comportamiento` y `pedirConfianza`: valores por defecto de las preguntas que no declaran los suyos.
  - `alumno`: `escala` (`cero-cinco`, `cero-diez`, `porcentaje`, `puntos`), `barajarPreguntas`, `barajarOpciones`, `tomar` (N preguntas al azar del total), `categorias` (pools: `[{ categoria, tomar }]` toma N al azar de las preguntas de esa categoría), `formulas`, `calculadora`, `tabla`, `confianza`, `pantallaCompleta`.
  - `revision`: `{ momento: "inmediatamente" | "alCerrar" | "nunca", mostrar: [...] }` con `respuestaPropia`, `correcta`, `puntuacion`, `retroalimentacion`, `respuestaCorrecta`.

## Campos comunes de toda pregunta

`tipo`, `enunciado` (Markdown y LaTeX `$...$`; química con bloques `smiles`), `puntos` (1 por defecto), `tema`, `retroalimentacion` (explicación que se muestra al revisar), `pistas` (`[{ texto, penalizacion }]`, graduadas; cada pista revelada resta su penalización), `solucionDesarrollada`, `categoria`, `etiquetas`, `datos` (valores fijos, aleatorios por intento y derivados), más la configuración pedagógica de abajo.

## Comportamientos de pregunta (estilo Moodle)

- `diferida`: todo se corrige al entregar (examen). Es el valor por defecto.
- `inmediata`: se corrige al responder, sin cambiar la respuesta.
- `interactiva`: tras fallar se muestra la pista y se puede intentar de nuevo; `maxIntentos` (2 por defecto) y `penalizacionIntento` por cada intento adicional.
- `adaptativa`: varios intentos, con o sin penalización.
- `explicacion`: además se pide justificar la respuesta.
- `pedirConfianza: true`: puntuación por certeza (CBM). La persona indica su seguridad (baja, media o alta); un error con mucha seguridad penaliza más. Muy útil para estudiar.

## Tipos de pregunta

Simples (respuesta resumida):

- `opcion_multiple`: `opciones` (2–20) y `respuesta` (índice desde 0, texto de la opción, o lista para varias correctas; no pueden ser correctas todas).
- `verdadero_falso`: `respuesta` `true` o `false`.
- `respuesta_corta`: `respuesta` (texto o lista de respuestas aceptadas); `ignoraMayusculas` e `ignoraTildes` (verdadero por defecto).
- `emparejar`: `respuesta` como `[[izquierda, derecha], ...]` (mínimo 2 pares).
- `ordenar`: `respuesta` con el orden correcto (mínimo 2 elementos distintos); `opciones` opcional con el orden en que se muestran (los mismos elementos).

Del editor:

- `numerica`: `valor`, `tolerancia` (0), `toleranciaRelativa` (false), `unidad`, `expresion` (calcula la respuesta con los `datos`).
- `numerica_unidades`: `valor`, `unidad` conocida (m, km/h, N…), `expresion`, `toleranciaAbsoluta`, `toleranciaRelativa`, `ordenMagnitud`, `cifrasSignificativas`.
- `formula` y `simbolica`: `solucion` (expresión); `simbolica` admite `forma` (`factorizada`, `expandida`, `simplificada`), `constanteIntegracion` y `dominio`.
- `huecos`: `texto` con marcas `{{id}}` y `huecos: [{ id, aceptadas: [...] }]`.
- `huecos_formula`: `tex` con `\square` por hueco y `huecos: [{ solucion }]` (el mismo número); `comparacion`: `literal` o `simbolica`.
- `etiquetar`: `zonas: [{ texto, etiquetaCorrecta }]` y `etiquetas` disponibles.
- `codigo`: `codigo` y `salidaEsperada`. `codigo_pruebas`: `funcion` y `casos: [{ entrada, salida, visible }]`.
- `abierta`: `rubrica: [{ criterio, puntos, palabras: [...] }]` (corrección guiada por criterios; la revisión final es de la persona).
- `interpretacion`: `estimulo` y `subpreguntas` (cualquier tipo salvo otra interpretación).
- `pasos`: `pasos: [{ id, valor, tolerancia, dependeDe, errorArrastrado, expresion, texto }]` (mínimo 2).
- `derivacion`: `pasos` (texto, mínimo 2), `senuelos`, `pasoErroneo`.
- `grafica`: `modalidad` (`emparejar`, `marcar-puntos`, `esbozar`), `solucion`, `tolerancia`.
- `datos`: `csv`, `operacion`, `valor`, `tolerancia`, `unidad`.
- `quimica`: `modalidad` (`smiles`, `dibujo`, `ecuacion`) y `solucion`.

## Buenas prácticas

1. Consultar `leer_banco_preguntas` antes de crear: evita repetir y reutiliza categorías para los pools.
2. Para estudiar: `comportamiento: "interactiva"` con pistas y `pedirConfianza: true`. Para un simulacro: `diferida` con `tiempoLimiteS` y `revision.momento: "alCerrar"`.
3. Escribir siempre `retroalimentacion` (por qué la respuesta es correcta) y, en las difíciles, pistas graduadas.
4. Si la propuesta se rechaza por validación, el mensaje indica la ruta del campo (p. ej. `preguntas[3].respuesta`): corregirlo y reenviar.
5. Tras aceptar, `leer_resultados_estudio` con `agregado: true` devuelve facilidad, discriminación, distractores y dominio por tema.

## Límites conocidos

- La retroalimentación es por pregunta (`retroalimentacion`), no por opción: el modelo del editor aún no guarda texto por opción.
- Las preguntas se identifican por posición; los pools por categoría usan `categorias` en `ajustes.alumno`.
