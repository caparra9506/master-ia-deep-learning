# Trabajo previo: E1 «Descenso de gradiente a mano»

> Este documento recoge la práctica previa que hice antes de la entrega oficial (`../E1_Descenso_de_gradiente.ipynb`).
> La práctica está en `gradientes.ipynb`, en esta misma carpeta.

## Para qué sirvió
Antes de rellenar la plantilla oficial quise entender el descenso de gradiente programándolo desde cero en mi propio notebook de Colab:
- ajustar una recta `y = m·x + c` a unos datos;
- medir el error con el MSE;
- actualizar `m` y `c` en la dirección contraria al gradiente;
- ver cómo influye la tasa de aprendizaje (`lr`) en la convergencia.

## Qué hice, bloque a bloque
1. **Bloque 1: datos y modelo.** Generé los datos, escribí la función `predecir` y dibujé los datos junto con la recta.
2. **Bloque 2: función de pérdida.** Programé el MSE y añadí un slider interactivo (`interact`) para ver cómo cambia el error al mover `m` y `c` a mano.
3. **Bloque 3: entrenamiento.** Escribí la función `entrenar`, que calcula los gradientes `dm` y `dc` y actualiza los parámetros. También guardé la historia de los parámetros (`hist_m`) y la representé en una gráfica.
4. **Bloque 4: comparación con la solución exacta.** Comparé mi resultado con la solución analítica (OLS) y con `sklearn`.

### Resultados del bloque 4
| Método | m | c | MSE |
|---|---|---|---|
| OLS / sklearn (solución exacta) | 2.4915 | 0.9456 | ≈ 0.03773 |
| Mi descenso de gradiente | ≈ 2.4908 | ≈ 0.9464 | ≈ 0.0377 |

El descenso de gradiente llega prácticamente a la misma solución que el método exacto. La pequeña diferencia se debe al número de iteraciones y al valor de `lr`.

## Conceptos repasados
- MAE frente a RMSE: el RMSE penaliza más los errores grandes.
- «Aprender es optimizar» (Sesión 1): entrenar un modelo es minimizar una función de pérdida.

## Uso de IA (Escenario II)
Usé un asistente de IA (Claude) **como tutor**. Me explicó los conceptos, me dio pistas y revisó mi código. Las ayudas concretas fueron:
- la celda de `interact` (el slider interactivo);
- la corrección de las funciones `predecir` y `mse`;
- la corrección de la línea de la gráfica;
- la depuración de la función `entrenar`;
- las plantillas de las celdas del bloque 4 (OLS, sklearn, tabla comparativa y comprobación);
- una página web interactiva para entender el bloque 1: https://claude.ai/artifact/VG2CyfRsvhMBfpBvce4pAD

Las respuestas razonadas (✍️) de la entrega oficial las escribo yo con mis palabras, y los commits los hago yo.
