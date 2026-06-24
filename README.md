# Segmentación de Clientes mediante Aprendizaje No Supervisado

Actividad 1 — Inteligencia Artificial

Aplicación de técnicas de clustering para segmentar clientes de un centro comercial en función de sus características demográficas y de consumo, identificando patrones ocultos que orienten decisiones de marketing.

---

## Dataset

**Mall Customers Dataset** — Kaggle ([enlace](https://www.kaggle.com/datasets/shwetabh123/mall-customers))

| Variable | Tipo | Rango | Descripción |
|---|---|---|---|
| Genre | Categórica | Male / Female | Género del cliente |
| Age | Numérica | 18 – 70 | Edad en años |
| AnnualIncome | Numérica | 15 – 137 k$ | Ingreso anual |
| SpendingScore | Numérica | 1 – 100 | Puntuación de gasto asignada por el mall |

200 registros · Sin valores nulos · CustomerID eliminado por ser identificador sin valor analítico

---

## Estructura del proyecto

```
Actividad1_IA/
├── data/
│   └── Mall_Customers.csv          # Dataset (descargado automáticamente)
├── figuras/                        # Gráficos exportados
│   ├── 01_distribuciones.png
│   ├── 02_boxplots_outliers.png
│   ├── 03_correlacion.png
│   ├── 04_scatter_eda.png
│   ├── 05_elbow.png
│   ├── 06_silhouette_score.png
│   ├── 07_kmeans_clusters.png
│   ├── 08_kmeans_3d.png
│   ├── 09_dendrograma.png
│   ├── 10_agglo_clusters.png
│   ├── 11_comparacion_visual.png
│   └── 12_segmentos_finales.png
├── segmentacion_clientes.ipynb     # Notebook principal
├── informe.pdf                     # Informe final
├── requirements.txt                # Dependencias
└── segmentacion_clientes.zip       # Entregable comprimido
```

---

## Instalación

```bash
pip install -r requirements.txt
```

---

## Ejecución

Abre y ejecuta `segmentacion_clientes.ipynb` de arriba a abajo con kernel limpio. La celda de descarga obtiene el dataset automáticamente desde Kaggle mediante `kagglehub`.

---

## Contenido del notebook

| Sección | Descripción |
|---|---|
| 1. Importación de librerías | Configuración del entorno y estilos |
| 2. Descarga del dataset | Descarga automática desde Kaggle |
| 3. Carga del dataset | Lectura del CSV y limpieza inicial |
| 4. Análisis Exploratorio (EDA) | Estadísticas descriptivas, distribuciones, outliers, correlaciones y scatter plots |
| 5. Preprocesamiento | Codificación de Genre, selección de variables y escalado con StandardScaler |
| 6. Número óptimo de clusters | Método del Codo y Silhouette Score → k=5 |
| 7. K-Means | Entrenamiento, visualización 2D y 3D, perfil medio por cluster |
| 8. Agglomerative Clustering | Dendrograma, entrenamiento y visualización |
| 9. Comparación de algoritmos | Visual lado a lado, métricas y Adjusted Rand Index |
| 10. Conclusiones | Segmentos nombrados, aplicaciones de negocio y limitaciones |

---

## Algoritmos aplicados

**K-Means** — Clustering basado en centroides. Asigna cada punto al centroide más cercano e itera hasta convergencia. Configurado con `k=5`, `n_init=10`, `random_state=42`.

**Agglomerative Clustering** — Clustering jerárquico aglomerativo con criterio de enlace Ward. Parte de cada punto como su propio cluster y fusiona iterativamente los dos más cercanos. El dendrograma permite determinar k visualmente.

---

## Resultados

| Algoritmo | k | Silhouette Score | Inercia |
|---|---|---|---|
| K-Means | 5 | 0.5547 | 65.57 |
| Agglomerative | 5 | 0.5538 | — |

**Adjusted Rand Index entre ambos métodos: 0.9420** — alta concordancia, confirma la solidez de los 5 clusters.

### Segmentos identificados

| Segmento | N | Ingreso medio | Gasto medio |
|---|---|---|---|
| Clientes estándar | 81 | 55.3 k$ | 49.5 |
| Clientes premium | 39 | 86.5 k$ | 82.1 |
| Gastadores impulsivos | 22 | 25.7 k$ | 79.4 |
| Ahorradores adinerados | 35 | 88.2 k$ | 17.1 |
| Ahorradores modestos | 23 | 26.3 k$ | 20.9 |
