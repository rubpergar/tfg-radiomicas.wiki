# 📈 Estudio estadístico (ICC y Wilcoxon)

## ¿Qué hace este script?

Este módulo permite filtrar características radiómicas basándose en su robustez y estabilidad estadística.  
Para ello, aplica dos pruebas sobre los datos normalizados PRE y POST:

1. **Coeficiente de correlación intraclase (ICC)**: mide la fiabilidad entre mediciones.
2. **Test de Wilcoxon**: detecta diferencias estadísticas entre pares (PRE vs POST).

Solo se seleccionan las características que cumplen los umbrales definidos por el usuario para ambas métricas.

> Este script representa el **cuarto paso** del flujo de trabajo, tras haber combinado y normalizado las características.

---

## Cómo se usa

### 🖥️ Opción 1: Menú interactivo

Ejecuta el siguiente comando desde la raíz del repositorio:

```bash
python main.py
```

Selecciona la opción `Calcular estadísticas (ICC, Wilcoxon)` en el menú principal.

<a> 
   <img width="600px" src="https://github.com/user-attachments/assets/7ed63644-c134-4b9d-b22d-9890a1bb0079" alt="Captura menú aplicación opción Calcular estadísticas" />
</a>

### ⚙️ Opción 2: Ejecución directa

También puedes llamar esta funcionalidad directamente con:

```bash
python main.py --stats
```

---

## Ejemplo práctico

Una vez iniciado el script, simplemente sigue el flujo que se propone a través de la consola.

> Se usará como ejemplo el archivo `radiomicas_combinadas_normalizado.csv` de la carpeta `data\3.- Radiomicas` obtenido en el paso anterior. Además usaremos los umbrales `0.8` para el ICC y `0.05` para el p-valor de Wilcoxon:

```plaintext
Introduce la ruta del .csv normalizado con los casos PRE y POST (radiomicas_combinadas_normalizado.csv): C:\Users\user\Downloads\tfg-radiomicas\data\3.- Radiomicas\radiomicas_combinadas_normalizado.csv

Introduce los umbrales deseados para el filtrado:
     - Umbral ICC (entre 0 y 1): 0.8
     - Umbral p-valor (entre 0 y 1): 0.05

    [~] Calculando estadísticas de características...

    [√] Se encontraron 80 características robustas (ICC > 0.8 y p > 0.05):
                                             icc  pval
original_firstorder_10Percentile        0.863882  1.00
original_firstorder_Energy              0.997116  0.25
...                                          ...   ...
original_shape_SurfaceVolumeRatio       0.998236  0.25
original_shape_VoxelVolume              0.998308  0.25

[80 rows x 2 columns]

    [√] Resultados guardados en: 'C:\Users\user\Downloads\tfg-radiomicas\data\3.- Radiomicas\mejores_radiomicas.csv'

Presiona ENTER cuando hayas finalizado la lectura.
```

Gracias a este paso, habremos generado un archivo `mejores_radiomicas.csv` que contiene solo las características que superan los filtros introducidos. De esta forma, podremos estudiar estas características obtenidas e ir ajustando los umbrales para obtener aquello que nos interese.

---

## Consideraciones adicionales

- El ICC se calcula usando el método `ICC2` de [Pingouin](https://pingouin-stats.org/), que asume evaluadores aleatorios y efectos mixtos.
- El test de Wilcoxon compara valores PRE vs POST por paciente (emparejados).
- Un p-valor **alto** indica que **no hay diferencias significativas**, lo cual es deseable si buscamos características estables.
- Se incluye una fila final con los umbrales aplicados bajo la clave `__umbrales__`.

---

## Recursos relacionados

- [Documentación oficial de pandas](https://pandas.pydata.org/docs/)
- [Documentación oficial de Pingouin: ICC](https://pingouin-stats.org/generated/pingouin.intraclass_corr.html)
- [Documentación oficial de Scipy: Test de Wilcoxon](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.wilcoxon.html)
