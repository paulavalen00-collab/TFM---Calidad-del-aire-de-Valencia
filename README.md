# Valencia Verde 2030
## Análisis y predicción de indicadores ambientales urbanos con tecnologías Big Data

Trabajo Fin de Máster del Máster Universitario en Análisis y Visualización de Datos Masivos de la Universidad Internacional de La Rioja (UNIR).

Autoras: Paula Valencia y Rosanna Fabris.


## Objetivo del proyecto

Analizar la situación ambiental de Valencia respecto a los objetivos fijados para 2030 mediante tecnologías Big Data, a partir de tres indicadores:

- **Calidad del aire**, eje principal del estudio: evolución de cuatro contaminantes (NO₂, PM₁₀, PM₂,₅ y O₃), su relación con el tráfico, la meteorología y el ruido, y modelos predictivos hasta 2030 y a 24 horas.
- **Ruido urbano**: comparación con los objetivos de calidad acústica y análisis de sus patrones temporales y espaciales.
- **Zonas verdes**: distribución de la superficie verde por distrito.

## Fuentes de datos

| Fuente | Datos | Formato |
|---|---|---|
| Agencia Europea de Medio Ambiente (EEA) | Calidad del aire | Parquet |
| Generalitat Valenciana (GVA) | Meteorología | Parquet |
| Hugging Face | Tráfico (espiras) | Parquet |
| Ayuntamiento de Valencia | Sonómetros (redes DipuVal, HOPU, Ruzafa y ZAS) | CSV |
| Portal de datos abiertos de Valencia | Distritos y espacios verdes | GeoJSON |
| Ayuntamiento de Valencia | Población por distrito | CSV |
| Librería `holidays` | Calendario de festivos (completado con las Fallas) | CSV |

## Tecnologías utilizadas
- Python y PySpark
- Google Cloud Storage
- Google Cloud Dataproc
- SQL
- Power BI

## Arquitectura

Los datos se organizan en una arquitectura Medallion sobre Google Cloud:

- **Bronze**: archivos originales en Cloud Storage.
- **Silver**: datos limpios y estandarizados en formato Parquet.
- **Gold**: modelo dimensional (7 tablas de hechos y 6 dimensiones), cargado en BigQuery para su consulta desde Power BI.


## Organización del repositorio

Los notebooks están organizados siguiendo los apartados del capítulo 6 de la memoria del TFM.

- **01_comprension_datos:** exploración y caracterización inicial de los conjuntos de datos, incluyendo su estructura, cobertura y calidad.

- **02_preparacion_datos:** limpieza, transformación y estandarización de los datos para su posterior análisis e integración.

- **03_integracion_gold:** construcción y carga de las tablas de hechos y dimensiones de la capa Gold mediante PySpark en Google Cloud.

- **04_analisis_calidad_aire**: distancia a los objetivos de 2030, relación con el tráfico, la meteorología y el ruido, y patrones temporales y espaciales de la calidad del aire.
  
- **04_analisis_ruido**: distancia a los objetivos de calidad acústica y patrones temporales y espaciales del ruido.
  
- **05_modelos**: modelos predictivos de calidad del aire, tráfico y ruido, hasta 2030 y a 24 horas.
  
- **06_visualizacion_powerbi**: informe interactivo de Power BI. Por su tamaño, el archivo `.pbix` se publica en el [release de la entrega](https://github.com/paulavalen00-collab/TFM---Calidad-del-aire-de-Valencia/releases/tag/v1.0).

    
