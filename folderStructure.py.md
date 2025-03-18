# Reorganizador de Carpetas de Imágenes Médicas (CT y SEG)

## Descripción

Este script automatiza la organización de datos médicos en carpetas estructuradas. Se encarga de buscar, identificar y mover archivos de tomografía computarizada (CT) y segmentaciones (SEG) dentro de una estructura organizada.

## Funcionamiento

- Busca automáticamente la carpeta de imágenes CT en los datos del paciente.
- Identifica la carpeta de segmentación (SEG) si está disponible.
- Copia los archivos a carpetas `CT/` y `SEG/` dentro de la carpeta del paciente.
- Elimina la estructura de carpetas original para simplificar la organización.

## Uso

Ejecuta el script y proporciona la ruta de la carpeta raíz donde se encuentran los datos de los pacientes:

```sh
python folderStructure.py
