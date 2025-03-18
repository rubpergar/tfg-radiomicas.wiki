# Comparador de archivos CSV

## Descripción

Este script permite comparar dos archivos CSV y detectar diferencias entre sus filas. Para cada valor distinto, calcula la variación porcentual y muestra un resumen de las diferencias encontradas.

## Funcionamiento

- Compara cada fila de ambos archivos CSV.
- Omite filas que contienen `diagnostics_Image-original_Hash` en la primera columna.
- Si hay diferencias, muestra las filas discrepantes y la variación porcentual de cada valor.
- Calcula y muestra la variación promedio de los valores distintos.
- Informa si los archivos son idénticos o si hay diferencias.

## Uso

Ejecuta el script y proporciona las rutas de los archivos CSV cuando se te solicite:

```sh
python csvComparison.py
