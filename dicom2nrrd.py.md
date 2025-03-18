# Conversión de DICOM a NRRD para Imágenes Médicas

## Descripción

Este script permite convertir imágenes médicas en formato DICOM a NRRD, incluyendo imágenes de tomografía computarizada (CT) y segmentaciones (SEG). Utiliza `plastimatch` para la conversión de CT y `SimpleITK` para procesar y resamplear las segmentaciones.

## Funcionamiento

- Convierte imágenes DICOM de CT a NRRD usando `plastimatch`.
- Detecta automáticamente archivos DICOM de segmentación válidos (SEG).
- Resamplea la segmentación al mismo espacio que la imagen de CT para garantizar alineación.
- Permite procesar un solo caso o múltiples casos dentro de una estructura de carpetas organizada.

## Uso

Ejecuta el script y sigue las instrucciones interactivas:

```sh
python dicom2nrrd.py
