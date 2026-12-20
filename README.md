# 📊 Plantilla Base: Flujo de Análisis de Datos y Machine Learning

Plantilla modular y reutilizable en **Google Colab** diseñada para estandarizar proyectos de Ciencia de Datos de principio a fin, desde la carga del dataset hasta el entrenamiento, evaluación y exportación del modelo.

---

### ✨ Características principales
* **Estructura colapsable:** Organizada con encabezados Markdown (`#`, `##`) para ocultar fácilmente las secciones que no se utilicen en un proyecto puntual.
* **Carga flexible de datos:** Menú desplegable (`@param`) para importar archivos CSV o Excel desde subida local, Google Drive montado, enlaces compartidos públicamente (`gdown`) o URLs directas.
* **Pipeline reutilizable:** Preprocesamiento unificado con `ColumnTransformer` (imputación, escalado estándar y *One-Hot Encoding*) para evitar fuga de datos (*data leakage*).
* **Multi-enfoque:** Incluye bloques base listos para adaptar a problemas de:
  * **Clasificación** (`RandomForestClassifier` + reporte de métricas y matriz de confusión)
  * **Regresión** (`RandomForestRegressor` + MAE, RMSE, R²)
  * **Clustering** (`K-Means` + método del codo)

---

### 🗂️ Estructura del notebook
0. Importación de librerías y conexión opcional a Google Drive
1. Carga de datos
2. Exploración inicial (EDA) y gráficos rápidos
3. Limpieza y preprocesamiento
4. Preparación para el modelo (`train_test_split` + `ColumnTransformer`)
5. Modelado y evaluación (Clasificación / Regresión / Clustering)
6. Guardado del modelo (`joblib`) y resultados

---

### 🚀 Cómo usarla
1. Abrí `plantilla_analisis_datos.ipynb` en Google Colab.
2. Configurá el método de carga y el separador en la sección **1. Carga de datos**.
3. Ejecutá el análisis exploratorio y descomentá únicamente las limpiezas que necesite tu dataset.
4. Seleccioná el tipo de problema (`clasificacion`, `regresion` o `clustering`) y corré la subsección correspondiente en **5. Modelado y evaluación**.
