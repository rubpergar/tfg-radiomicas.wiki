# Guía para ejecutar el código

## ✅ Preparación del entorno

Antes de ejecutar cualquier script de este repositorio, asegúrate de haber cumplido todos los pasos de la preparación del entorno descrita en el [README](https://github.com/rubpergar/radiomic_tfg/blob/main/README.md):

- Instalar Python 3.10.9.
- Instalar Microsoft C++ Build Tools.
- Clonar el repositorio.
- Crear un entorno virtual e instalar las dependencias.
- Instalar Plastimatch.

---

## 🚀 Cómo ejecutar los scripts

Una vez tengas todo instalado y configurado, puedes ejecutar los scripts de dos formas distintas:


### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

Se abrirá un menú interactivo que te permitirá, ver de forma ordenada, el flujo de trabajo principal del proyecto. Esta opción es recomendada si prefieres una interfaz más visual.

<div align="center">
 <a> 
   <img width="700px" src="https://github.com/user-attachments/assets/183e662a-ef60-4380-9f0d-9389f23dcfbe" alt="Captura menú aplicación" />
 </a>
</div>

> **Nota:** Usando las flechas de dirección (↑↓) podrás moverte entre las opciones y, con Intro (↵), seleccionar la que desees ejecutar. Dentro de cada script, si haces Ctrl+C, regresarás al menú inicial.

---

### ⚙️ Opción 2: Ejecución directa mediante argumentos

También puedes ejecutar cualquier script directamente añadiendo un argumento específico al comando `python main.py`, evitando así tener que recorrer todo el flujo principal ni usar la interfaz. A continuación se listan todos los argumentos disponibles:

<div align="center">

| Argumento                | Descripción                                | Enlace a la explicación |
|:--------------------------:|:--------------------------------------------:|:--------------------------:|
| `--convert`              | Convertir DICOM a NRRD                     | [Ver más 🧾](./Conversión-DICOM-NRRD) |
| `--extract`              | Extraer características radiómicas         | [Ver más 📊](./Extracción-radiómicas) |
| `--merge-csv`            | Unificar y normalizar CSVs                 | [Ver más 📂](./Preparación-datos) |
| `--stats`                | Calcular ICC y test de Wilcoxon            | [Ver más 📈](./Estudio-estadístico) |
| `--read-dicom`           | Leer imágenes DICOM                        | [Ver más 🖼️](./Lectura-DICOM) |
| `--compare-csv`          | Comparar archivos CSV                      | [Ver más 📑](./Comparación-CSVs) |
| `--compare-nrrd`         | Comparar archivos NRRD                     | [Ver más 📦](./Comparación-NRRDs) |

</div>

**Ejemplo de uso:**

```bash
python main.py --extract
```
De esta forma, se ejecutará solamente el código relacionado con la extracción de las características radiómicas.

---

## 🔍 Datos de los Pacientes  

En la carpeta [`data/0.- Archivos originales`](https://github.com/rubpergar/tfg-radiomicas/tree/main/data/0.-%20Archivos%20originales) de este repositorio, encontrarás imágenes correspondientes a **tres pacientes** de la base de datos pública **RIDER-LungCT-Seg**, disponible en [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/analysis-result/rider-lungct-seg/).

Estas imágenes han sido extraídas del siguiente estudio:  

> Wee, L., Aerts, H., Kalendralis, P., & Dekker, A. (2020). RIDER Lung CT Segmentation Labels from: Decoding tumour phenotype by noninvasive imaging using a quantitative radiomics approach [Data set]. The Cancer Imaging Archive.  
> 📎 [https://doi.org/10.7937/tcia.2020.jit9grk8](https://doi.org/10.7937/tcia.2020.jit9grk8) 


Esta base de datos contiene imágenes de **31 pacientes** con **NSCLC**, donde se incluyen **escaneos CT (tomografía computarizada) previos al tratamiento**, junto con su respectiva **segmentaciones** del volumen tumoral. Cada paciente ha sido escaneado dos veces con un lapso de 15 minutos. 

En este repositorio, solo dispondremos de tres pacientes con sus dos respectivos escáneres, siendo el `PRE` corespondiente al caso inicial y el `POST` al realizado tras 15 minutos de espera.

> ### ⚠️ Uso de los Datos  
> 
> El conjunto de datos **RIDER-LungCT-Seg** se encuentra bajo la licencia **Creative Commons Attribution-NonCommercial 3.0 (CC BY-NC 3.0)**. Esto significa que:  
> 
> ✔️ **Se permite el uso, distribución y modificación** del contenido, siempre que se otorgue el crédito adecuado a los autores originales.  
> ❌ **No se permite el uso comercial** del contenido sin permiso explícito de los propietarios de los datos.  
> 
> Este material se ha utilizado **exclusivamente con fines educativos y de investigación** en el contexto de esta guía.  
> 
> 📜 Más información sobre la licencia:  
> 🔗 [Creative Commons BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/)  

Debido al formato en el que se proporciona esta base de datos (similar a la presente en [`data/0.- Archivos originales`](https://github.com/rubpergar/tfg-radiomicas/tree/main/data/0.-%20Archivos%20originales)), se ha hecho una corrección de la estructura [`data/1.- Correccion de estructura`](https://github.com/rubpergar/tfg-radiomicas/tree/main/data/1.-%20Correccion%20de%20estructura) para facilitar el uso de estos datos y simplificar el proceso de ejemplo en la guía de uso.
