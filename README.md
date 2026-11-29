# examen-final-clusterizacion-g2

Examen final Minería de Datos 1 – Grupo 2: clusterización de jefaturas CCSS (CRISP-DM)

Curso Minería de Datos 1 (Big Data BD-152), Colegio Universitario de Cartago. Profesor Ronald Córdoba Vega.

## Integrantes

| Cédula | Nombre |
|---|---|
| 305640170 | Derek Barrantes Torres |
| 207260607 | Claret Charlotte Rodríguez Jiménez |
| 305630770 | Stephanie Cristina Rodríguez Cortés |
| 303590844 | Mauricio Ortiz Coronado |
| 304920721 | Byron Andrés Pérez Aguilar |

## Objetivo

Aplicar la metodología CRISP-DM al registro de jefaturas de la CCSS
(`MD1_CL_jefaturas_export_19112026.csv`, 1,949 registros, fecha de corte 12/10/2026) para:

1. Identificar perfiles de unidades organizacionales según el tamaño, la diversidad y la concentración de sus jefaturas.
2. Detectar unidades con estructuras atípicas.
3. Comparar los perfiles con los tipos de unidad conocidos (hospitales, áreas de salud, sucursales, oficinas).
4. Predecir el perfil de una unidad nueva o reorganizada.

## Estructura del repositorio

```
data/
  raw/          Datos originales
  processed/    Datos generados por los notebooks
models/         Modelo entrenado (estandarizador + K-Means)
notebooks/      Análisis por fase de CRISP-DM
```

| Notebook | Fase CRISP-DM | Contenido |
|---|---|---|
| `01_exploracion.ipynb` | 1. Comprensión del negocio y 2. Comprensión de los datos | Contexto, objetivos, criterios de éxito, exploración, calidad de los datos e hipótesis H1–H4 |
| `02_limpieza.ipynb` | 3. Preparación de los datos (parte 1) | Selección, formateo y limpieza (espacios sobrantes, registro con puesto `#N/D`) |
| `03_preprocesamiento.ipynb` | 3. Preparación de los datos (parte 2) | Indicadores por unidad, transformación `log1p`, selección de variables y estandarización |
| `04_modelado.ipynb` | 4. Modelado | K-Means con K de 2 a 10, selección de K = 6, perfiles, centros en unidades originales, silueta por grupo, PCA y estabilidad del modelo |
| `05_evaluacion_e_implementacion.ipynb` | 5. Evaluación y 6. Implementación | Criterios de éxito, perfiles frente a tipos de unidad, unidades atípicas, hipótesis, predicción y monitoreo |

### Archivos generados

| Archivo | Generado en | Contenido |
|---|---|---|
| `data/processed/jefaturas_limpio.csv` | 02 | 1,948 jefaturas limpias |
| `data/processed/perfil_unidades.csv` | 03 | Indicadores de las 284 unidades |
| `data/processed/modelo_X_estandarizado.csv` | 03 | Variables del modelo estandarizadas |
| `data/processed/perfil_unidades_clusters.csv` | 04 | Unidades con su perfil asignado |
| `data/processed/perfil_unidades_evaluacion.csv` | 05 | Unidades con perfil, tipo de unidad, distancia al centro y marca de atípica |
| `data/processed/unidades_atipicas.csv` | 05 | Las 19 unidades atípicas |
| `data/processed/linea_base_monitoreo.csv` | 05 | Distribución por perfil para el monitoreo |
| `models/modelo_kmeans_k6.joblib` | 04 (05 agrega los umbrales) | Estandarizador, modelo K-Means, variables, nombres de perfiles y umbrales de distancia |

## Lo que se hizo

### Comprensión del negocio y de los datos (01)

- Se definieron las preguntas de negocio y criterios de éxito medibles: Silhouette > 0.5, Davies-Bouldin < 1 y capacidad de predecir unidades nuevas.
- Exploración de 1,949 registros: 284 unidades y 159 puestos distintos, sin nulos ni duplicados.
- Problemas detectados: espacios irregulares, un puesto `#N/D` y una distribución de jefaturas por unidad muy asimétrica (de 1 a 62).
- Como los datos son categóricos y de alta cardinalidad, se decidió trabajar **por unidad** con indicadores numéricos.

### Preparación de los datos (02 y 03)

- Limpieza de textos y eliminación del registro inválido, con lo que quedan 1,948 jefaturas.
- Construcción de indicadores por unidad: total de jefaturas, puestos distintos, entropía de puestos y proporción del puesto principal.
- Variables del modelo: `log_total_jefaturas` (tamaño), `entropia_puestos` (diversidad) y `proporcion_puesto_principal` (concentración), estandarizadas con `StandardScaler`.

### Modelado (04)

- K-Means con K de 2 a 10, evaluado con el método del codo, Silhouette, Calinski-Harabasz y Davies-Bouldin.
- Se eligió **K = 6**: Silhouette 0.759 (el máximo), Davies-Bouldin 0.519 y perfiles interpretables.

| Perfil | Unidades | Unidad típica |
|---|---|---|
| Unipersonales | 89 | 1 jefatura (82 % son sucursales) |
| Pequeñas con diversidad moderada | 29 | ~3 jefaturas, oficinas pequeñas |
| Medianas diversificadas | 98 | ~6 jefaturas de puestos distintos (90 % son áreas de salud) |
| Medianas con estructura concentrada | 29 | ~8 jefaturas, más de la mitad en un mismo puesto |
| Grandes y altamente diversificadas | 35 | ~18 jefaturas (24 hospitales y 10 áreas de salud grandes) |
| Hospitales de escala excepcional | 4 | ~59 jefaturas (San Juan de Dios, México, Calderón Guardia y Hospital de Niños) |

- **Centros de los grupos** expresados en unidades originales (jefaturas, entropía y proporción), para describir la unidad típica de cada perfil.
- **Estabilidad:**
  - Con 30 semillas distintas se obtienen exactamente los mismos grupos.
  - Con 200 submuestras del 80 % de las unidades, el ARI promedio es 0.989.
  - El agrupamiento jerárquico de Ward llega a casi la misma solución (ARI 0.951).
- El estandarizador y el modelo se guardan en `models/modelo_kmeans_k6.joblib`.

### Evaluación (05)

- **Criterios de éxito:** se cumplen Silhouette (0.759; 0.649 sin las unipersonales) y Davies-Bouldin (0.519). El criterio del codo y Calinski-Harabasz se cumple solo de forma parcial, porque ese índice crece con casi cualquier K; la elección de K se apoya en el Silhouette.
- **Perfiles frente a tipos de unidad:** coinciden en su mayoría. Además se encontraron dos agrupaciones nuevas: 10 áreas de salud con estructura de hospital pequeño y las oficinas centrales divididas en dos estructuras distintas.
- **Unidades atípicas:** 19, sobre todo direcciones centrales grandes con jefaturas concentradas en un puesto y áreas de salud en la frontera entre perfiles.
- **Hipótesis:** H1 a H4 se confirman.

### Implementación (05)

- Se carga el modelo guardado en el notebook 04 y se le agrega una distancia máxima por perfil.
- `predecir_perfil()` recibe la lista de puestos de jefatura de una o varias unidades y devuelve el perfil, la distancia al centro y si la unidad encaja en el perfil.
- Validación: al predecir de nuevo las 284 unidades a partir de sus jefaturas, el 100 % coincide con el perfil del entrenamiento.
- Se probaron 6 escenarios hipotéticos (sucursal, área de salud, dirección de sede, hospitales y una oficina con estructura inusual, que el modelo marca como "no encaja").
- Se incluyen recomendaciones para la institución y un plan de monitoreo con línea base y criterios de reentrenamiento.

### Mejoras y optimizaciones aplicadas

Después de la primera versión de las fases 1 a 4 se revisó el proyecto contra el enunciado del examen y se aplicaron estas mejoras:

| Área | Antes | Después |
|---|---|---|
| Predicción (requisito del examen) | No existía y el modelo no se guardaba | Modelo y estandarizador guardados en `models/`, función `predecir_perfil()` validada al 100 % y 6 escenarios de ejemplo |
| Fases 5 y 6 | El notebook 05 solo tenía los títulos | Evaluación e implementación completas, con código, gráficos e interpretación |
| Evaluación de la calidad | Solo métricas internas para un entrenamiento | Pruebas de estabilidad con semillas, submuestras y agrupamiento jerárquico de Ward |
| Interpretación de los perfiles | Promedios por grupo | Centros del modelo devueltos a unidades originales |
| Criterio de Calinski-Harabasz | Se presentaba como respaldo de K = 6 | Se reporta como cumplido solo en parte, porque el índice crece con casi cualquier K |
| Imports del notebook 04 | Repetidos en varias celdas | Todos en la primera celda |
| Entrenamientos del notebook 04 | Los 9 modelos de K = 2 a 10 se entrenaban dos veces (métricas y tamaños) | Un solo ciclo calcula ambas cosas |
| Resumen de grupos | Dos bloques casi idénticos para K = 6 y K = 5 | Una sola función, `resumir_grupos()` |
| Advertencia de PCA | `UserWarning` por nombres de columnas, que además mostraba una ruta local de otra computadora | Se pasan los nombres de las columnas y la advertencia desaparece |
| Valores en gráficos | La etiqueta del promedio de silueta (0.759) estaba escrita a mano | Se calcula a partir de los datos |
| Documentación | README de dos líneas | README con estructura, resultados, ejemplo de uso e instrucciones de ejecución |

### Ejemplo de predicción

```python
import joblib

artefacto = joblib.load("../models/modelo_kmeans_k6.joblib")

nuevas = {
    "Área de salud nueva": [
        "Director Médico Área de Salud", "Jefe Administrativo", "Jefe Enfermería",
        "Jefe Farmacia", "Jefe Laboratorio Clínico", "Jefe Registros Médicos"
    ],
}

predecir_perfil(nuevas, artefacto)   # función definida en la sección 6.1 del notebook 05
# -> perfil_predicho: "Medianas diversificadas", encaja_en_perfil: True
```

## Cómo ejecutar

Requisitos: Python 3.11 o superior con `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`, `joblib` y Jupyter.

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install pandas numpy scipy scikit-learn matplotlib seaborn joblib notebook nbconvert
```

Ejecutar los notebooks en orden, del `01` al `05`, desde la carpeta `notebooks/`. Cada uno lee los archivos que genera el anterior.

El archivo `.joblib` depende de la versión de scikit-learn con la que se creó (1.8). Si se usa otra versión, se vuelve a generar al ejecutar el notebook 05.

Para exportar un notebook a HTML (entregable del examen):

```powershell
jupyter nbconvert --to html notebooks/05_evaluacion_e_implementacion.ipynb
```

## Entregables

- [ ] Informe técnico en HTML generado desde Jupyter
- [ ] Informe técnico en Word (CRISP-DM)
- [ ] Presentación en PowerPoint

Fecha de entrega: 9 de diciembre de 2026, antes de las 6:00 p. m., en el CUCVirtual. La defensa es el mismo día.
