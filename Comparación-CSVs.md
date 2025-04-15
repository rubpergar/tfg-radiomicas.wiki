# 📊 Comparación de archivos CSV

## ¿Qué hace este script?

Este módulo permite comparar dos archivos CSV y detectar posibles diferencias entre ellos.  
Para cada fila con discrepancias, se calcula la variación porcentual entre los valores numéricos.  
Además, se muestra un resumen con el número total de diferencias detectadas y la variación promedio.

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

Selecciona posteriormente la opción `Comparar CSVs`:

<a> 
   <img width="600px" src="https://github.com/user-attachments/assets/0840d6a1-70d5-45ed-94da-79151aa2f696" alt="Captura menú aplicación opción Comparar CSVs" />
</a>

---

### ⚙️ Opción 2: Ejecución directa mediante argumentos

También puedes lanzar directamente esta funcionalidad mediante:

```bash
python main.py --compare-csv
```

---

## Ejemplo práctico

> Utilizaremos dos archivos de ejemplo que presentan diferencias:  
> `RIDER-1129164940-PRE_radiomics.csv` y `RIDER-1129164940-POST_radiomics.csv` ubicados en la carpeta `\data\3.- Radiomicas`.

```plaintext
Introduce la ruta del primer archivo CSV: C:\Users\user\Downloads\tfg-radiomicas\data\3.- Radiomicas\RIDER-1129164940-PRE\RIDER-1129164940-PRE_radiomics.csv

Introduce la ruta del segundo archivo CSV: C:\Users\user\Downloads\tfg-radiomicas\data\3.- Radiomicas\RIDER-1129164940-POST\RIDER-1129164940-POST_radiomics.csv

    [X] Se encontraron diferencias entre los archivos CSV:

    Línea 1:
        Archivo 1: ['original_shape_Elongation', '0.8377452417806569']
        Archivo 2: ['original_shape_Elongation', '0.8290495480117419']
        Variación: ['Texto o encabezado', '1.037987843468020%']

    Línea 2:
        Archivo 1: ['original_shape_Flatness', '0.674313907258672']
        Archivo 2: ['original_shape_Flatness', '0.6449279546405671']
        Variación: ['Texto o encabezado', '4.357903982370672%']

    (Resto de diferencias entre los archivos...)

    Total de diferencias detectadas: 106
    Variación promedio: 4.300987689143286%

    [X] Los archivos CSV son distintos.

Presiona ENTER cuando hayas finalizado la lectura.
```

> **Nota:** Las diferencias solo se muestran cuando hay una variación entre los valores de las filas.  
> Si los archivos son idénticos, también se notificará explícitamente.

Este script es especialmente útil para verificar la consistencia de resultados generados a lo largo del flujo de trabajo, asegurando que no haya cambios inesperados entre versiones de un mismo análisis.

---

## Consideraciones adicionales

- Se ignoran líneas con encabezados o claves como `diagnostics_Image-original_Hash`, ya que siempre son distintas incluso cuando el resto del contenido coincide.
- Si uno de los valores numéricos es `0`, se evita la división por cero y se marca como "Indefinido".
- Si un valor no puede convertirse a número, se considera "Texto o encabezado" y no se calcula variación.

---

## Recursos relacionados

- [Documentación oficial del módulo `csv`](https://docs.python.org/3/library/csv.html)
