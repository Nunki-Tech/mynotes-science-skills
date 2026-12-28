---
name: mynotes-calculo
description: Do maths, plots, formulas and chemistry lookups in MyNotes.Science through its MCP server — symbolic algebra (simplify, differentiate, integrate, solve) and unit conversion with `calcular`, function or data plots with `graficar`, searching formulas inside notes with `buscar_formula`, adding a LaTeX formula to a note with `insertar_formula`, and molecules (`describir_molecula`, `buscar_molecula`, `insertar_molecula`). Use it whenever the user wants to compute, derive, integrate, solve an equation, convert units, plot a function or CSV, find where a formula appears in their notes, get the molar mass or formula of a compound, or put a formula or molecule into a note, even if they only say "derívame esto", "cuánto pesa el CuSO4·5H2O" or "busca dónde usé la ecuación de Nernst".
license: MIT
---

# Cálculo, fórmulas y química en MyNotes.Science

Requiere el servidor MCP conectado y la **app abierta** (ver **mynotes-science**). Todo se calcula en el dispositivo de la persona (SymPy local, calculadora segura, motor químico), nunca en el servidor. Argumentos exactos: `../mynotes-science/references/herramientas.md`.

## Permisos

| Herramientas | Permiso |
|---|---|
| `calcular`, `graficar`, `resolver_algebra`, `derivar_integrar`, `analizar_estructura`, `simular`, `mezclar_sustancias` | `calculo:usar` |
| `buscar_formula`, `buscar_molecula` | `notas:leer` |
| `insertar_formula`, `insertar_molecula`, `insertar_resultado_laboratorio` | `notas:crear` |
| `describir_molecula` | `calculo:usar` (no lee notas) |

## Calcular

`calcular` recibe `expresion` y `operacion` (`simplificar`, `derivar`, `integrar`, `resolver`, `evaluar` —por defecto— o `unidades`).

- **Operaciones simbólicas** (`simplificar`, `derivar`, `integrar`, `resolver`): `expresion` en **LaTeX** (`x^2-4=0`) y, si hay más de una variable, `variable`. Usan el CAS local; si el motor matemático no está descargado, el error lo dice: pídele que lo descargue en la app, no calcules «de cabeza» como si fuera el resultado de la herramienta.
- **Evaluar** una cuenta numérica: sintaxis de calculadora (`5 km/h`).
- **Convertir unidades**: `operacion: "unidades"` con `unidadDestino` obligatoria (`m`, `km/h`, `J`).
- Cita siempre el resultado que devuelve la herramienta; si lo explicas, separa «resultado de la app» de «mi explicación».

## Graficar

`graficar` **devuelve datos** (puntos y descripción), no una imagen: úsalos para describir la gráfica, comparar o redactar. Entrada, una de tres: `expresion` (función de `x`, p. ej. `x^2` o `sin(x)`; con LaTeX usa el CAS), `datos` (puntos `x,y`) o `csv` (columnas `x,y`). Rango con `desde` y `hasta` (por defecto −10 a 10) y `titulo`. Si no hay un cliente que pinte la gráfica, no afirmes que «la gráfica está en la app».

## Fórmulas en las notas

- `buscar_formula` (`consulta`, `cuadernoId?`, `cursor?`): busca por estructura matemática o por texto LaTeX en las notas. Luego `leer_nota` con el id devuelto.
- `insertar_formula` (`idNota`, `latex`, `enBloque?`, `recuadrada?` — recuadro a mano para un resultado final, solo en bloque —, `comentario?`): **propone** añadir la fórmula al final de una nota de documento; llega como borrador a la bandeja y la nota no cambia hasta que la persona lo acepte. Requiere la app abierta (no se encola).
- Escribe LaTeX limpio: sin `$` envolventes en `latex`; `enBloque: true` para `$$…$$`.

## Química

- `describir_molecula` (`smiles` o `formula`): fórmula molecular, masa molar y propiedades básicas. Con una **fórmula** (`H2O`, `CuSO4·5H2O`, `SO4^2-`) usa las masas atómicas de la app y no lee las notas.
- `buscar_molecula` (`consulta`): si la consulta es un SMILES válido busca por **subestructura**; si no, por texto en el título de la nota o en el SMILES.
- `insertar_molecula` (`idNota`, `smiles`, `nombre?`, `comentario?`): propone un bloque de molécula al final de la nota, como borrador. El SMILES debe ser válido.
- No inventes un SMILES de memoria para una molécula compleja: si dudas, dilo y pide confirmar la estructura.

## Laboratorio

- `resolver_algebra`: sistemas con pasos y fracciones exactas. Da `ecuaciones` **o** `matriz`, no las dos.
- `derivar_integrar`: el resultado con cada regla aplicada. Para explicar un procedimiento, mejor que `calcular`.
- `simular`: un modelo de física, química o estadística con sus parámetros; los que salen de rango se rechazan.
- `mezclar_sustancias`: solo conoce reacciones comprobadas. Si responde «No lo sé», dilo así y no completes con tu memoria. Si avisa de peligro, transmite el aviso sin añadir cantidades ni pasos.
- `insertar_resultado_laboratorio`: propone añadir el resultado a una nota; pasa por la bandeja.

## Qué no hacer

- No presentes como resultado de la app lo que calculaste tú.
- No insertes en una nota sin que la persona lo haya pedido; no hay inserción directa, siempre pasa por la bandeja.
- No reintentes en bucle un error de motor no descargado: es un fallo no reintentable.

## Ejemplo

Petición: «Deriva x²·sin x, grafica la función entre −5 y 5 y añade el resultado a mi nota de Cálculo I».

1. `calcular` `{"expresion":"x^2\\sin x","operacion":"derivar","variable":"x"}`.
2. `graficar` `{"expresion":"x^2*sin(x)","desde":-5,"hasta":5,"titulo":"x² sen x"}`.
3. `buscar_notas` («Cálculo I») → `insertar_formula` con el LaTeX devuelto y `enBloque: true`.
4. Responde con el resultado, resume la forma de la gráfica a partir de los puntos y di que la fórmula espera en la bandeja para aceptarla.

## English summary

Computation runs on the person's device and needs the app open. `calcular` does simplify/derive/integrate/solve (LaTeX, local CAS), evaluate and unit conversion (`unidadDestino` required); both it and `graficar` need `calculo:usar`. `graficar` returns data points, not an image. `buscar_formula`/`buscar_molecula` need `notas:leer`; `insertar_formula`/`insertar_molecula` need `notas:crear` and only propose a draft in the inbox. `describir_molecula` gives formula and molar mass from SMILES or a formula. Quote the tool's result, never invent SMILES, and do not retry a missing-engine error.
