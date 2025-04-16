# 📦 Comparación de archivos NRRD

## ¿Qué hace este script?

Este módulo permite comparar dos archivos NRRD (`.nrrd`) y verificar si son iguales tanto en contenido (datos) como en la cabecera (metadatos).  
Se muestra un resumen indicando si hay diferencias, y en caso de existir, se detallan los campos que no coinciden.

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

Selecciona posteriormente la opción `Comparar NRRDs`:

<a> 
   <img width="600px" src="https://github.com/user-attachments/assets/ab945062-3f3f-4a8a-935d-e829d957b60c" alt="Captura menú aplicación opción Comparar NRRDs" />
</a>

---

### ⚙️ Opción 2: Ejecución directa mediante argumentos

También puedes ejecutar esta funcionalidad directamente con:

```bash
python main.py --compare-nrrd
```

---

## 🧪 Ejemplo práctico

> En este ejemplo, vamos a comparar dos archivos NRRD distintos:  
> RIDER-1129164940-PRE_CT.nrrd y RIDER-1129164940-POST_CT.nrrd ubicados en la carpeta \data\2.- Conversion

```plaintext
Introduce la ruta del primer archivo NRRD: C:\Users\user\Downloads\tfg-radiomicas\data\2.- Conversion\RIDER-1129164940-PRE\RIDER-1129164940-PRE_CT.nrrd

Introduce la ruta del segundo archivo NRRD: C:\Users\user\Downloads\tfg-radiomicas\data\2.- Conversion\RIDER-1129164940-POST\RIDER-1129164940-POST_CT.nrrd

    [!] Diferencias en la cabecera:
        space origin: [-146.69999695 -155.30000305 -328.75      ] ≠ [-152.80000305 -150.5        -275.        ]
        space directions: [[0.57617199 0.         0.        ]
                          [0.         0.57617199 0.        ]
                          [0.         0.         1.25      ]] ≠ [[0.58789098 0.         0.        ]
                          [0.         0.58789098 0.        ]
                          [0.         0.         1.25      ]]
        sizes: [512 512 236] ≠ [512 512 213]

    [!] Diferencias en los datos.

    [X] Los archivos NRRD son diferentes.

Presiona ENTER cuando hayas finalizado la lectura.
```

> **Nota:**  
> La cabecera `modification_time` se ignora automáticamente al comparar cabeceras, ya que suele cambiar incluso cuando el contenido no lo hace debido a que es el momento en el que se creó o modificó el archivo.

Este script resulta útil para validar si dos imágenes NRRD son idénticas, o si existen diferencias relevantes en su estructura o metainformación.

---

## Consideraciones adicionales

- La comparación de cabeceras se realiza campo por campo, excluyendo `modification_time` para evitar falsos positivos.

---

## Recursos relacionados

- [Documentación oficial de PyNRRD](https://pynrrd.readthedocs.io/)
- [Documentación oficial de NumPy](https://numpy.org/doc/)
