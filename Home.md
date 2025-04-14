# Guía para ejecutar el código

## ✅ Preparación del entorno

Antes de ejecutar cualquier script de este repositorio, asegúrate de haber cumplido todos los pasos de la preparación del entorno descrita en el [README](https://github.com/rubpergar/radiomic_tfg/blob/main/README.md):

- Instalar Python 3.10.9.
- Instalar Microsoft C++ Build Tools.
- Clonar el repositorio.
- Crear entorno virtual e instalar las dependecias.
- Instalar Plastimatch.

---

## 🚀 Cómo ejecutar los scripts

Una vez tengas todo instalado y configurado, puedes ejecutar los scripts de dos formas distintas:

---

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

> Usando las flechas de dirección (↑ ↓) te podrás mover entre las opciones y con Intro (↵), seleccionar la que desee ejecutar. 
>
> Dentro de cada script, si haces Ctrl+C, te devolverá al menú inicial.

---

### ⚙️ Opción 2: Ejecución directa mediante argumentos

También puedes ejecutar cualquier script directamente añadiendo un argumento específico al comando `python main.py`, evitando así tener que ejecutar todo el código de main y teniendo que usar la interfaz. A continuación se listan todos los argumentos disponibles:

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
> De esta forma se ejecutará solamente el código relacionado con la extracción de las características radiómicas.
