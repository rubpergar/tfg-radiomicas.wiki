# 📂 Preparación datos (combinación, normalización y comparación)

## ¿Qué hace este script?

Este módulo permite procesar los archivos `.csv` generados durante la extracción de características radiómicas.  

Realiza las siguientes tareas, de forma interactiva:
1. **Combinar archivos CSV individuales** en un solo archivo.
2. **Normalizar características** (rango [-1, 1]).
3. **Comparar diferencias entre pruebas PRE y POST**.
4. **Ordenar características por estabilidad** (usando la desviación estándar).

> Este script representa el **tercer paso** del flujo de trabajo, tras la extracción de las características individuales.

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

Selecciona la opción `Unificar y normalizar CSVs` en el menú principal.

<a> 
   <img width="600px" src="https://github.com/user-attachments/assets/dbb6bdf1-5743-4b4f-a449-5ccee4a40342" alt="Captura menú aplicación opción unificar y normalizar CSVs" />
</a>

### ⚙️ Opción 2: Ejecución directa

También puedes llamar esta funcionalidad directamente con:

```bash
python main.py --merge-csv
```

---

## Ejemplo práctico

Una vez iniciado el script, simplemente sigue el flujo que se propone a través de la consola.

> Se usará como ejemplo la carpeta `data\3.- Radiomicas` obtenida en el paso anterior:

> **Nota:**
> - Todas las subcarpetas deben contener un único archivo `.csv` generado con las características radiómicas (no importa si hay otros archivos, mientras haya un único `.csv`).
> - Los nombres de las carpetas deben seguir el formato: `ID_PACIENTE-PRE` y `ID_PACIENTE-POST` para poder emparejarlas correctamente.
> 
> Ejemplo:
> 
> ```
> data\3.- Radiomicas\
> ├── PACIENTE_1-POST\
> │   └── PACIENTE_1-POST_radiomics.csv
> ├── PACIENTE_1-PRE\
> │   └── PACIENTE_1-PRE_radiomics.csv
> ...
> ```

```plaintext
    (Recordatorio del formato de las carpetas)

Introduce la ruta de la carpeta raíz con las carpetas de pacientes: C:\Users\rupg2\Downloads\tfg-radiomicas\data\3.- Radiomicas

    [√] Archivo combinado guardado en: 'C:\Users\user\Downloads\tfg-radiomicas\data\3.- Radiomicas\radiomicas_combinadas.csv'

¿Deseas normalizar los datos combinados? (si/no): si

    [√] Datos normalizados guardados en: 'C:\Users\user\Downloads\tfg-radiomicas\data\3.- Radiomicas\radiomicas_combinadas_normalizado.csv'

¿Deseas calcular la diferencia entre tests PRE y POST? (si/no): si

    [√] Diferencia PRE vs POST calculada y guardada en: 'C:\Users\user\Downloads\tfg-radiomicas\data\3.- Radiomicas\radiomicas_combinadas_normalizado_diferencia.csv'

¿Deseas listar las características ordenadas por estabilidad? (si/no): si

Características ordenadas por desviación estándar (de más estables a más variables):
  1. original_glszm_LargeAreaLowGrayLevelEmphasis       → Desviación: 0.0144845388
  2. original_shape_LeastAxisLength                     → Desviación: 0.0193973916
  3. original_shape_SurfaceVolumeRatio                  → Desviación: 0.0228224095
  
  (Listado del resto de características ordenadas por estabilidad...)

    [√] Proceso completado.

Presiona ENTER cuando hayas finalizado.
```

Gracias a este paso habremos generado los siguientes archivos:
- `radiomicas_combinadas.csv`: combinación de todas las características de los distintos pacientes.
- `radiomicas_combinadas_normalizado.csv`: características reescaladas/normalizadas.
- `radiomicas_combinadas_normalizado_diferencia.csv`: diferencia absoluta entre PRE y POST por paciente.

---

## Consideraciones adicionales

- Las diferencias se calculan como el valor absoluto entre PRE y POST: `| PRE - POST |`, emparejando por ID de paciente.
- Las características con desviación estándar cercana a cero son las **más estables** entre ambos estudios
- Si no hay coincidencia PRE-POST, el paciente se ignora del cálculo de diferencias.

---

## Recursos relacionados

- [Documentación oficial de pandas](https://pandas.pydata.org/docs/)
- [Scikit-learn: MinMaxScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html)
