# 📊 Extracción de características radiómicas

## ¿Qué hace este script?

Este módulo permite extraer características radiómicas a partir de imágenes médicas en formato NRRD.  

Utiliza la librería `pyradiomics` y permite trabajar tanto con un solo paciente como con múltiples carpetas de pacientes.

Las características extraídas pueden visualizarse por consola o guardarse automáticamente en un archivo `.csv`.

> Este script es el **segundo paso** del flujo de trabajo, tras la conversión de los archivos DICOM a NRRD.

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

Selecciona la opción `Extraer características radiómicas` en el menú principal.

<a> 
   <img width="600px" src="https://github.com/user-attachments/assets/b3847e7a-b4e6-4a24-aa18-9a377a3d5a5c" alt="Captura menú aplicación opción Extraer características radiómicas" />
</a>

### ⚙️ Opción 2: Ejecución directa

También puedes llamar esta funcionalidad directamente con:

```bash
python main.py --extract
```

---

## Ejemplo práctico

### 📙 Extracción de un solo caso

Una vez iniciado el script, simplemente sigue el flujo que se propone a través de la consola.

> Se usará como ejemplo el paciente `RIDER-1129164940-POST`, previamente convertido y guardado en `data\2.- Conversion`:

```plaintext
Introduce la cantidad de casos a procesar: 1

La carpeta del paciente debe contener ambos archivos: CT y SEG (en formato .nrrd)
Introduce la ruta de la carpeta del paciente: C:\Users\user\Downloads\tfg-radiomicas\data\2.- Conversion\RIDER-1129164940-POST

Nota: si eliges 'si', se guardarán las características extraídas en la misma carpeta del paciente.
      si eliges 'no', las características solo se mostrarán por consola.
¿Deseas guardar los resultados en un archivo CSV? (si/no): si

    [~] Extrayendo características radiómicas...
    [√] Características radiómicas guardadas en: C:/Users/user/Downloads/tfg-radiomicas/data/2.- Conversion/RIDER-1129164940-POST/RIDER-1129164940-POST_radiomics.csv

Presiona ENTER cuando hayas finalizado.
```

Si eliges no guardar el archivo, se mostrarán los resultados por pantalla:

```plaintext
¿Deseas guardar los resultados en un archivo CSV? (si/no): no

    [~] Extrayendo características radiómicas...

    Características extraídas:
  - original_shape_Elongation: 0.8290495480117419
  - original_shape_Flatness: 0.6449279546405671
  - original_shape_LeastAxisLength: 35.1809885109972
  - original_shape_MajorAxisLength: 54.55026140184041
    
   (Listado del resto de características radiómicas...)
  
    [√] Proceso completado.

Presiona ENTER cuando hayas finalizado la lectura.
```

### 📚 Extracción de múltiples casos

Una vez iniciado el script, simplemente sigue el flujo que se propone a través de la consola.

> Este modo permite procesar automáticamente todos los pacientes dentro de una carpeta raíz. 
> 
> 📁 **Nota:** Cada subcarpeta debe contener dos archivos: el volumen CT y su correspondiente máscara de segmentación en formato `.nrrd. Por ejemplo:
> 
> ```
> data\2.- Conversion\
> ├── PACIENTE_1-POST\
> │   ├── PACIENTE_1-POST_CT.nrrd
> │   └── PACIENTE_1-POST_SEG_MASK.nrrd
> ├── PACIENTE_1-PRE\
> │   ├── PACIENTE_1-PRE_CT.nrrd
> │   └── PACIENTE_1-PRE_SEG_MASK.nrrd
> ...
> ```

```plaintext
Introduce la cantidad de casos a procesar: 6

Cada subcarpeta debe contener ambos archivos: CT y SEG (en formato .nrrd)
Introduce la ruta que contiene todas las carpetas de pacientes: C:\Users\user\Downloads\tfg-radiomicas\data\2.- Conversion

Procesando paciente: RIDER-1129164940-POST
    [~] Extrayendo características radiómicas...
    [√] Características radiómicas guardadas en: C:/Users/user/Downloads/tfg-radiomicas/data/2.- Conversion/RIDER-1129164940-POST/RIDER-1129164940-POST_radiomics.csv

    (Extracción de características radiómicas del resto de casos...)

    [√] Proceso completado.

Presiona ENTER cuando hayas finalizado.
```

> Tras este proceso de conversión, se copiarán todos los resultados de la conversión en la carpeta `3.- Radiomicas` para poder seguir realizando la guía de forma más ordenada y modularizada.

Este paso es el principal de todo este flujo, ya que es el encargado de obtener las características radiómicas de todos los casos que se le hayan pasado.

---

## Consideraciones adicionales

- La segmentación debe estar en formato binario (`1` para la región segmentada, `0` para el fondo).
- Ambos archivos, CT y SEG, deben estar correctamente alineados.
> De estas 2 cosas se encarga el paso anterior [🧾 Conversión imágenes a NRRD](https://github.com/rubpergar/tfg-radiomicas/wiki/Conversi%C3%B3n-DICOM-NRRD)  

---

## Recursos relacionados

- [Documentación oficial del módulo csv](https://docs.python.org/3/library/csv.html)
- [Documentación oficial de pyradiomics](https://pyradiomics.readthedocs.io/en/latest/)
