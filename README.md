# Telecon_2_challenger
📋 Descripción del Proyecto
Este proyecto, contenido en el notebook TelecomX_LATAM_2.ipynb, aborda el problema de la evasión de clientes (churn) desde dos frentes:

Análisis Exploratorio de Datos (EDA): Se realiza un análisis detallado de datos de clientes para extraer insights sobre el perfil demográfico y de consumo de los clientes que cancelan el servicio, la influencia del tipo de contrato, los métodos de pago y el impacto de los servicios adicionales.
Modelado Predictivo (Machine Learning): Se entrenan, evalúan y comparan cuatro modelos de clasificación (Regresión Logística, Random Forest, SVM y Red Neuronal) para predecir con precisión qué clientes tienen una alta probabilidad de abandonar la empresa.
El objetivo final es proporcionar a la empresa una herramienta de análisis y un modelo predictivo que permitan diseñar estrategias de retención efectivas y basadas en datos.

⚙️ Análisis y Modelado Realizado
Carga y Limpieza: Extracción de datos desde una API en formato JSON, manejo de inconsistencias y valores nulos.
Ingeniería de Características: Creación de nuevas variables (Costo_Diario), estandarización de variables categóricas (Churn a formato binario).
Análisis Exploratorio (EDA):
Análisis descriptivo y de distribución de variables.
Visualización de la tasa de evasión por grupos (género, tipo de contrato, método de pago).
Análisis de correlación entre variables numéricas.
Preprocesamiento para ML:
Codificación de variables categóricas mediante One-Hot Encoding.
División de datos en conjuntos de entrenamiento y prueba.
Entrenamiento y Evaluación de Modelos:
Implementación de Regresión Logística, Random Forest, SVM y Red Neuronal (MLP).
Evaluación de rendimiento con métricas como Accuracy, Precision, Recall y F1-Score.
Generación y análisis de Matrices de Confusión.
Análisis de Importancia de Variables: Identificación de los factores más influyentes en la predicción de cada modelo.
🛠️ Tecnologías Utilizadas
Lenguaje: Python 3
Bibliotecas Principales:
Pandas: Manipulación y análisis de datos.
Matplotlib & Seaborn: Visualización de datos.
Scikit-learn: Implementación de modelos de Machine Learning y preprocesamiento.
Entorno: Google Colab / Jupyter Notebook
📦 Guía de Ejecución
Entorno: Este notebook está diseñado para ejecutarse preferiblemente en Google Colab.
Librerías: Todas las librerías necesarias (pandas, matplotlib, seaborn, sklearn) suelen estar preinstaladas en Google Colab.
Abrir Notebook: Sube o abre el archivo TelecomX_LATAM_2.ipynb en tu entorno de Google Colab.
Ejecutar Celdas: Ejecuta todas las celdas en orden secuencial (de arriba hacia abajo). Es crucial ejecutar las secciones de Extracción, Limpieza y Preprocesamiento antes de las secciones de Análisis y Modelado para asegurar que los DataFrames estén correctamente definidos.
💻 Cómo Utilizar
Ejecuta el notebook celda por celda para replicar el análisis y el entrenamiento de los modelos.
Observa los gráficos y las tablas de métricas para comprender los factores que impulsan la evasión y el rendimiento de cada modelo.
Presta especial atención a las secciones de Análisis de Importancia de Variables y al Informe Final para entender las conclusiones y recomendaciones estratégicas.
¡Siéntete libre de experimentar! Puedes modificar los hiperparámetros de los modelos o probar diferentes visualizaciones para profundizar aún más en el análisis.
🎨 Vista Previa
Breve resumen de los hallazgos de la evaluación y Código para el Análisis de Importancia de Variables
Basado en las métricas de la etapa anterior, el modelo Random Forest demostró el mejor rendimiento predictivo en los datos de prueba (mayor F1-Score y Recall), a pesar de mostrar signos de overfitting. La Regresión Logística y el SVM mostraron un rendimiento sólido y buena generalización. La Red Neuronal tuvo un desempeño intermedio.
