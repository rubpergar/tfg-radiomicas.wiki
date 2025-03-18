# Comparador de Archivos NRRD

## Descripción

Este script compara dos archivos NRRD para verificar si son idénticos o presentan diferencias en los datos o en los metadatos del encabezado.

## Funcionamiento

- Carga y lee los datos de dos archivos `.nrrd`.
- Compara los datos numéricos en los volúmenes de imágenes.
- Compara los encabezados, excluyendo el campo `modification_time` para evitar diferencias irrelevantes.
- Muestra en la consola las diferencias encontradas en los encabezados y datos, si las hay.

## Uso
Ejecuta el script y proporciona las rutas de los dos archivos NRRD a comparar:
  ```sh
  python nrrdComparison.py