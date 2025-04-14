# Guía para ejecutar el código

## ✅ Requisitos previos

Antes de ejecutar cualquier script de este repositorio, asegúrate de cumplir con los siguientes pasos:

1. **Instalar Python**  
   Descarga e instala la última versión de Python desde [python.org](https://www.python.org/downloads/).  
   Verifica que esté correctamente instalado ejecutando en terminal o CMD:

   ```bash
   python --version
   ```

2. **Preparar el entorno**  
   Sigue las instrucciones del archivo [README](https://github.com/rubpergar/radiomic_tfg/blob/main/README.md) para:
   - Clonar el repositorio.
   - Crear y activar un entorno virtual.
   - Instalar todas las dependencias necesarias.
   - Instalar `Plastimatch`.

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
| `--convert`              | Convertir DICOM a NRRD                     | [Ver más 🧾](./Conversión-imágenes-a-NRRD) |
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
