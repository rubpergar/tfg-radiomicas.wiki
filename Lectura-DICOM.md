# 🖼️ Lectura de archivos DICOM

## ¿Qué hace este script?

Este módulo permite leer archivos DICOM (`.dcm`), visualizar su contenido por consola y exportarlo como texto plano si se desea.

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

A continuación, selecciona la opción `Leer DICOM` en el menú principal:

<a> 
   <img width="600px" src="https://github.com/user-attachments/assets/4a1f93c9-3f03-4f7d-a85b-81daeff149d9" alt="Captura menú aplicación opción Leer Dicom" />
</a>

### ⚙️ Opción 2: Ejecución directa mediante argumentos

Si prefieres lanzar directamente el script correspondiente sin pasar por el menú, puedes ejecutar:

```sh
python main.py --read-dicom
```

---

## Ejemplo práctico

Una vez iniciado el script, simplemente sigue el flujo que se propone a través de la consola.
> Usaremos el archivo de ejemplo `1-001.dcm` del caso `RIDER-1129164940-POST`, incluido en la carpeta `data/` del repositorio:

```plaintext
Introduce la ruta del archivo DICOM: C:\Users\user\Downloads\tfg-radiomicas\data\1.- Correccion de estructura\RIDER-1129164940-POST\CT\1-001.dcm

¿Deseas exportarlo a un archivo de texto? (si/no): si

Introduce la ruta donde deseas guardar el archivo: C:\Users\user\Downloads

    [√] Archivo exportado correctamente en: C:\Users\user\Downloads\1-001.txt

¿Deseas mostrar el contenido por consola? (si/no): si

    (Contenido del DICOM...)

Presiona ENTER cuando hayas finalizado la lectura.
```

> **Nota:** El archivo exportado contendrá toda la información del DICOM, lo cual es útil para trazabilidad, documentación o estudio.

De esta forma, se puede leer fácilmente el contenido de un archivo DICOM y guardarlo en un documento de texto `.txt` si fuera necesario.

---

## Recursos relacionados

- [Documentación oficial de pydicom](https://pydicom.github.io/)
