# Formato de tablero para MCP

Subconjunto documentado del lienzo de MyNotes.Science que un asistente puede leer (`leer_tablero`) y proponer (`proponer_borrador` con `tipo: "tablero"`). Nada se guarda hasta que la persona acepta en la bandeja de la app; con `idNota`, aceptar reemplaza el contenido de ese tablero y la app conserva el anterior para deshacer. La fuente de los límites es el módulo `puente-mcp` de `@nunki-tech/mns-contracts` (`parseBoardDraft`); la app vuelve a validar el resultado con el validador de su dominio.

## Ejemplo

```json
{
  "tipo": "tablero",
  "titulo": "Ciclo de Krebs",
  "comentario": "Resumen visual de los primeros pasos",
  "tablero": {
    "fondo": "puntos",
    "objetos": [
      { "tipo": "adhesiva", "id": "a", "x": 0, "y": 0, "w": 220, "h": 120, "color": "amarillo", "texto": "Acetil-CoA + oxalacetato" },
      { "tipo": "forma", "id": "b", "forma": "elipse", "x": 360, "y": 0, "w": 200, "h": 120, "color": "indigo" },
      { "tipo": "conector", "x": 220, "y": 60, "dx": 140, "dy": 0, "desde": "a", "hasta": "b", "flecha": true },
      { "tipo": "texto", "x": 0, "y": 180, "w": 400, "texto": "**Citrato**: $C_6H_8O_7$", "tamano": 20 }
    ],
    "trazos": [{ "color": "rojo", "grosor": 3, "puntos": [[0, 300], [80, 320], [160, 300]] }]
  }
}
```

## Sistema de coordenadas

Píxeles del lienzo, origen arriba a la izquierda, `x` hacia la derecha e `y` hacia abajo. Cualquier coordenada o desplazamiento está entre −100 000 y 100 000. `w` y `h` entre 4 y 5000. La cámara no forma parte del formato (no se sincroniza).

## Campos del tablero

| Campo | Contenido |
|---|---|
| `fondo` | `liso`, `rayado`, `cuadricula`, `puntos` (por defecto), `milimetrado`, `isometrico`, `ingenieria`, `cornell` o `pentagrama`. |
| `objetos` | Hasta 500, en orden de apilado (el último queda encima; `z` lo sustituye). |
| `trazos` | Hasta 200. |

## Objetos

Comunes: `tipo`, `x`, `y`, `id` (alias local: letras, números, `-` y `_`, hasta 40; único en el tablero), `z`, `rotacion` (grados, −360 a 360).

| `tipo` | Campos propios |
|---|---|
| `forma` | `forma` (`rect`, `elipse`, `rombo`, `triangulo`), `w`, `h`, `color`, `grosor` (0,5–12), `relleno` (`amarillo`, `verde`, `rosa`, `azul`). |
| `texto` | `w`, `texto`, `tamano` (8–96; 16 por defecto). |
| `adhesiva` | `w`, `h`, `color` (`amarillo`, `verde`, `rosa`, `azul`), `texto`. |
| `conector` | `dx`, `dy` (va de x,y a x+dx,y+dy), `desde` y `hasta` (alias `id` de otros objetos; la app los une), `flecha` (verdadero por defecto), `color`, `grosor`. |
| `imagen` | `w`, `h`, `archivoId`, `alt`. |

- **Texto**: hasta 5000 caracteres; Markdown en línea (negrita, cursiva, código) y fórmulas `$...$`.
- **Colores de tinta** (`color`): `tinta`, `acento`, `indigo`, `rojo`, `ambar`, `cian`, `violeta`, `gris`. Son ranuras del tema: cambian solas entre claro y oscuro.

## Trazos

`puntos`: pares `[x, y]`, de 2 a 500. `herramienta`: `lapiz` (por defecto) o `resaltador`. `color`, `grosor` (0,5–24), `opacidad` (0,05–1). La app añade tiempo y presión; el trazo se dibuja tal cual.

## Medios

MCP no sube archivos. Un objeto `imagen` solo referencia un `archivoId` que ya está en la biblioteca (lo devuelve `leer_tablero`, p. ej. al editar un tablero con imágenes). Al aceptar, si el archivo no existe, la app descarta ese objeto y lo avisa. Los objetos `bloque` del lienzo (resultado de convertir otras notas) se devuelven al leer como `texto` con el texto del bloque (o un marcador `[tipo]` si no tiene texto) y no se escriben de vuelta.

## Límites y validación

- Máximo 500 objetos, 200 trazos, 500 puntos por trazo y 2 MiB por propuesta.
- El Worker MCP valida con estos límites y devuelve al asistente la ruta del campo en cada error (`tablero.objetos[3].w`); la app valida de nuevo antes de mostrar el borrador y otra vez al aceptar.
- Confirmación: el tablero aparece en la bandeja con vista de resumen (cantidad de objetos y trazos); la persona decide Aceptar, Editar o Descartar. Nada llega a la biblioteca antes.

## Recomendaciones de diseño

Separar los objetos al menos 20 px, dejar sitio a los conectores y mantener un tablero legible (menos de 40 objetos). Usar `adhesiva` para ideas, `forma` con `texto` encima para nodos y `conector` con `flecha` para relaciones.
