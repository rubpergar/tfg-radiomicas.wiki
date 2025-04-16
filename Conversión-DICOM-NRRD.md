# 🧾 Conversión de imágenes DICOM (CT y SEG) a NRRD 

## ¿Qué hace este script?

Este módulo permite convertir imágenes médicas en formato DICOM a formato NRRD.  
Convierte tanto volúmenes CT como máscaras de segmentación (SEG), preservando su geometría (espaciado, dirección y origen).

Funciona tanto para un solo paciente como para múltiples casos organizados en una estructura de carpetas.

> Este es el **primer paso** del flujo principal para poder extraer y analizar características radiómicas.

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

A continuación, selecciona la opción `Convertir DICOM a NRRD` en el menú principal:

<a> 
   <img width="600px" src="https://github.com/user-attachments/assets/54d16e28-819a-41c4-8280-957b6760646b" alt="Captura menú aplicación opción Convertir DICOM a NRRD" />
</a>

### ⚙️ Opción 2: Ejecución directa

También puedes llamar esta funcionalidad directamente con:

```bash
python main.py --convert
```

---

## Ejemplo práctico

### 📙 Conversión de un solo caso

Una vez iniciado el script, simplemente sigue el flujo que se propone a través de la consola.

> Usaremos de ejemplo el caso del paciente `RIDER-1129164940-POST`, incluido en la carpeta `data\1.- Correccion de estructura` del repositorio:

```plaintext
Introduce el número de casos a convertir: 1

Introduce la ruta de la carpeta con imágenes CT (dicom): C:\Users\user\Downloads\tfg-radiomicas\data\1.- Correccion de estructura\RIDER-1129164940-POST\CT
Introduce la ruta de la carpeta con la segmentación (dicom): C:\Users\user\Downloads\tfg-radiomicas\data\1.- Correccion de estructura\RIDER-1129164940-POST\SEG
Introduce la ruta donde guardar los archivos convertidos: C:\Users\user\Downloads
Introduce el nombre de la carpeta de salida: EJEMPLO_001

    [~] Procesando imágenes CT...
    [√] CT convertida → C:/Users/user/Downloads/EJEMPLO_001/EJEMPLO_001_CT.nrrd

    [~] Procesando segmentación...
    [√] SEG convertida y reescalada → C:/Users/user/Downloads/EJEMPLO_001/EJEMPLO_001_SEG_MASK.nrrd

    [√] Proceso completado.

Presiona ENTER cuando hayas finalizado.
```

### 📚 Conversión de múltiples casos

Una vez iniciado el script, simplemente sigue el flujo que se propone a través de la consola.

> Usaremos de ejemplo todos los casos de la carpeta `data\1.- Correccion de estructura` del repositorio:
>
> 📁 **Nota:** Para facilitar el proceso y asegurar el correcto funcionamiento del código, se espera que la estructura de carpetas sea la siguiente (los nombres pueden variar, pero se deberá seguir una estructura lo más parecida posible):
> 
> ```
>    CASOS/
>    │── PACIENTE_1-POST/
>    │   │── CT/
>    │   │   │── img1.dcm
>    │   │   └── ...
>    │   └── SEG/
>    │       └── seg.dcm
>    │── PACIENTE_1-PRE/
>    │   │── CT/
>    │   │   │── img1.dcm
>    │   │   └── ...
>    │   └── SEG/
>    │       └── seg.dcm
>    ...
> ```

```plaintext
Introduce el número de casos a convertir: 6

    (Recordatorio de la estructura sugerida)

Introduce la ruta a la carpeta raíz con los casos de los pacientes a convertir: C:\Users\user\Downloads\tfg-radiomicas\data\1.- Correccion de estructura
Introduce la ruta de salida de la conversión: C:\Users\user\Downloads\tfg-radiomicas\data\2.- Conversion

Procesando paciente: RIDER-1129164940-POST
    CT detectado en: C:\Users\rupg2\Downloads\tfg-radiomicas\data\1.- Correccion de estructura\RIDER-1129164940-POST\CT
    SEG detectado en: C:\Users\rupg2\Downloads\tfg-radiomicas\data\1.- Correccion de estructura\RIDER-1129164940-POST\SEG

    [~] Procesando imágenes CT...
    [√] CT convertida → C:/Users/rupg2/Downloads/tfg-radiomicas/data/2.- Conversion/RIDER-1129164940-POST/RIDER-1129164940-POST_CT.nrrd

    [~] Procesando segmentación...
    [√] SEG convertida y reescalada → C:/Users/rupg2/Downloads/tfg-radiomicas/data/2.- Conversion/RIDER-1129164940-POST/RIDER-1129164940-POST_SEG_MASK.nrrd

    (Conversión del resto de casos...)

    [√] Proceso completado.

Presiona ENTER cuando hayas finalizado.
```

Este script es esencial, ya que pyradiomics necesita trabajar con archivos `NRRD` para poder extraer características radiómicas.  
Gracias a este proceso, es posible convertir de forma rápida y sencilla todos los archivos DICOM de los distintos pacientes.

---

## Consideraciones adicionales

- El script usa `plastimatch` para convertir los CT a NRRD.
- La segmentación es binarizada automáticamente (`1` para región segmentada, `0` para fondo).
- El resampleo garantiza que la segmentación final esté alineada con la imagen CT.

---

## Recursos relacionados

- [Documentación oficial de SimpleITK](https://simpleitk.readthedocs.io/en/master/)
- [Documentación oficial de NumPy](https://numpy.org/doc/)
- [Documentación oficial de pydicom](https://pydicom.github.io/pydicom/stable/)
- [Documentación oficial de Plastimatch](https://plastimatch.org/plastimatch.html)
