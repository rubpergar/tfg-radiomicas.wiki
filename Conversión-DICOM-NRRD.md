# 🧾 Conversión de imágenes DICOM (CT y SEG) a NRRD 

## ¿Qué hace este script?

Este módulo permite convertir imágenes médicas en formato DICOM a formato NRRD.  
Convierte tanto volúmenes CT como máscaras de segmentación (SEG), preservando su geometría (espaciado, dirección y origen).  

Funciona tanto para un solo paciente como de forma automática para múltiples casos en una estructura de carpetas.

> Este es el primer paso del flujo principal para poder extraer y estudiar características radiómicas

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta desde la raíz del repositorio:

```bash
python main.py
```

Selecciona la opción `Convertir DICOM a NRRD`.

---

### ⚙️ Opción 2: Ejecución directa

También puedes llamar esta funcionalidad directamente con:

```bash
python main.py --convert-dicom
```

---

## 🧪 Ejemplo práctico

### 1️⃣ Conversión de un solo caso

```plaintext
Introduce la ruta de la carpeta con imágenes CT (dicom): C:\...\CT
Introduce la ruta de la carpeta con la segmentación (dicom): C:\...\SEG
Introduce la ruta donde guardar los archivos convertidos: C:\...\salida
Introduce el nombre de la carpeta de salida: PACIENTE_001

    [~] Procesando imágenes CT...
    [√] CT convertida → C:/.../salida/PACIENTE_001/PACIENTE_001_CT.nrrd

    [~] Procesando segmentación...
    [√] SEG convertida y reescalada → C:/.../salida/PACIENTE_001/PACIENTE_001_SEG_MASK.nrrd

    [√] Proceso completado.
```

### ♻️ Conversión masiva de múltiples casos

```plaintext
Introduce la ruta a la carpeta raíz con los casos de los pacientes a convertir: C:\...\PACIENTES
Introduce la ruta de salida de la conversión: C:\...\CONVERTIDOS

Procesando paciente: PACIENTE_001
    CT detectado en: C:\...\PACIENTES\PACIENTE_001\CT
    SEG detectado en: C:\...\PACIENTES\PACIENTE_001\SEG
    [√] CT convertida → ...
    [√] SEG convertida y reescalada → ...

Procesando paciente: PACIENTE_002
...

    [√] Proceso completado.
```

> 📁 Se espera que la estructura de carpetas sea la siguiente:

```
PACIENTES/
│── PACIENTE_1/
│   │── CT/
│   │   └── *.dcm
│   └── SEG/
│       └── *.dcm
│── PACIENTE_2/
│   └── ...
```

---

## Consideraciones adicionales

- El script usa `plastimatch` para convertir los CT a NRRD.
- Solo se procesa el primer archivo `.dcm` válido de segmentación encontrado.
- La segmentación es binarizada automáticamente (`1` para región segmentada, `0` para fondo).
- El resampleo garantiza que la segmentación final esté alineada con la imagen CT.

---

## Requisitos

- [`plastimatch`](https://plastimatch.org/) instalado y accesible desde la línea de comandos.
- Python packages: `SimpleITK`, `pydicom`, `numpy`, etc.

---

## Recursos relacionados

- [Documentación oficial de SimpleITK](https://simpleitk.readthedocs.io/en/master/)
- [Documentación oficial de Plastimatch](https://plastimatch.org/plastimatch.html)
- [Documentación oficial de NumPy](https://numpy.org/doc/)
- [Documentación oficial de pydicom](https://pydicom.github.io/pydicom/stable/)
