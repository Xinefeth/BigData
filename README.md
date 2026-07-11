# Sistema de Recomendación y Análisis de Audiencia — Plataformas de Streaming

**Grupo N.º 6 · Big Data y Analítica de Datos · UPAO 2026**

Pipeline de Big Data de extremo a extremo sobre el dataset **MovieLens 20M**, construido en
**Databricks (PySpark + Spark MLlib)** con arquitectura **Delta Lake (Bronze → Silver → Gold)**.
El proyecto cubre ingesta gobernada, calidad y anonimización del dato, segmentación de audiencia,
recomendación por filtrado colaborativo, procesamiento en streaming y conclusiones de negocio
accionables, todo con controles normativos (GDPR, ISO/IEC 25012, NIST Privacy Framework, ISO/IEC 27001).

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Codigo_proyecto_Grupo6.ipynb` | Notebook principal (Databricks). Contiene todo el pipeline, análisis, modelos y evidencias. |

---

## Arquitectura

El pipeline sigue el patrón **Medallion (Bronze / Silver / Gold)** sobre tablas Delta gestionadas
en Unity Catalog:

```
Kaggle (MovieLens 20M)
        │  descarga (kagglehub) → Volumen UC
        ▼
   BRONZE  (Delta, ACID, particionado por año)
        │  validación calidad ISO/IEC 25012 → dq_audit
        │  anonimización SHA-256 + SALT (GDPR)
        ▼
   SILVER  (perfiles de usuario + input para ALS)
        │  K-Means distribuido · ALS · streaming CDN
        ▼
   GOLD    (clusters, recomendaciones, métricas, KPIs)
```

---

## Secciones del notebook

1. **Ingesta y pipeline ELT (Bronze → Silver)** con Delta Lake, validación de calidad
   ISO/IEC 25012 persistida como auditoría, y anonimización de `userId` con SHA-256 + salt.
2. **Segmentación de audiencia con K-Means distribuido** (Spark MLlib), con selección de *k*
   justificada por coeficiente de *silhouette* y método del codo.
3. **Modelo ALS (Filtrado Colaborativo)** entrenado sobre el volumen completo de valoraciones,
   evaluado por RMSE frente a un baseline, con Top-10 por usuario y recomendaciones de nicho.
4. **Spark Structured Streaming** con sink Delta durable (`checkpointLocation`) para monitoreo
   de errores de servidores CDN en tiempo real.
5. **Normas internacionales aplicadas** (GDPR, NIST Privacy Framework, ISO/IEC 25012 y 27001),
   distinguiendo controles en código de configuración de infraestructura.
6. **Conclusiones de negocio accionables**: KPIs de respaldo e insights de alto impacto
   (personalización, estrategia por segmento, cola larga y confiabilidad operativa).

---

## Stack tecnológico

- **Databricks** (Serverless / Unity Catalog)
- **Apache Spark** — PySpark, Spark SQL, Structured Streaming
- **Spark MLlib** — `KMeans`, `ALS`, `StringIndexer`, `VectorAssembler`, `StandardScaler`
- **Delta Lake** — tablas ACID, particionado, *time travel* / auditoría
- **kagglehub** — descarga del dataset
- **matplotlib** — visualización de la segmentación

## Dataset

[MovieLens 20M](https://www.kaggle.com/datasets/grouplens/movielens-20m-dataset) (GroupLens):
~20 millones de valoraciones, con `rating.csv`, `movie.csv` y `tag.csv`.

---

## Cómo ejecutar

> El notebook está diseñado para ejecutarse en **Databricks** (compatible con Serverless).

1. Importa `Codigo_proyecto_Grupo6.ipynb` a tu workspace de Databricks.
2. Ajusta el parámetro **`CATALOG`** (Celda 1.5) al catálogo disponible en tu *Catalog Explorer*
   (por defecto `workspace`; podría ser `main`).
3. Configura un **Secret Scope** con el valor `SALT` usado en la anonimización (Celda 1.8).
4. Ejecuta las celdas en orden. Parámetros centralizados en la Celda 1.2
   (`DB`, `SAMPLE_FRACTION`, `MIN_RATINGS_USER`).

Cada etapa imprime `[BENCHMARK]` con su tiempo de ejecución como evidencia de rendimiento.

---

## Resultados y evidencias

El pipeline genera las siguientes tablas Delta como evidencia:

| Tabla | Contenido |
|---|---|
| `bronze_rating` / `bronze_movie` / `bronze_tag` | Datos crudos gobernados (ACID). |
| `dq_audit` | Auditoría de calidad ISO/IEC 25012 (completitud, exactitud, consistencia, unicidad). |
| `silver_users` / `silver_als_input` | Perfiles de usuario e input para ALS. |
| `gold_user_clusters` | Segmentos de audiencia (K-Means). |
| `gold_recommendations` / `gold_niche_recs` | Top-10 por usuario y recomendaciones de cola larga. |
| `gold_model_metrics` | RMSE de ALS vs. baseline. |
| `cdn_error_counts` | Conteo de errores por servidor CDN (streaming durable). |

---

## Cumplimiento ético-legal

Todo el procesamiento opera sobre datos **seudonimizados** (SHA-256 + salt, GDPR) y con
**calidad auditada** (ISO/IEC 25012), de modo que el valor de negocio se obtiene sin comprometer
la privacidad de los usuarios.

---

*Proyecto académico — UPAO 2026.*
