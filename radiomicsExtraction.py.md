# Extracción de Características Radiómicas

## Descripción

Este script extrae características radiómicas a partir de imágenes médicas en formato NRRD (CT y SEG) utilizando la biblioteca **PyRadiomics**. Los resultados pueden guardarse en un archivo CSV o visualizarse en la consola.

## Funcionamiento

- Para cada paciente, el script busca archivos **CT.nrrd** y **SEG_MASK.nrrd** en la carpeta raíz.
- Extrae las características radiómicas con `PyRadiomics`.
- Guarda los resultados en un archivo CSV dentro de la carpeta del paciente o los muestra en la consola.
- Soporta la extracción para un solo paciente o múltiples pacientes en un lote.

## Uso
Ejecuta el script y sigue las instrucciones para seleccionar el modo de operación:
  ```sh
  python radiomicsExtraction.py
