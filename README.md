# Thyroid Cancer Classification

Classification of thyroid cancer risk from clinical features using multiple machine learning approaches. This project performs a comprehensive comparison between traditional ML models (SVM, MLP), GPU-accelerated ML (cuML), and deep learning (TensorFlow/Keras) to identify the most effective approach for thyroid cancer risk prediction from patient clinical data.

## Key Features

- **Exploratory Data Analysis (EDA)**: Detailed analysis with histograms, correlation heatmaps, and boxplots to understand feature distributions and relationships.
- **Data Preprocessing**: Feature scaling with StandardScaler for optimal model performance.
- **Multi-Model Comparison**: Side-by-side evaluation of SVM, MLP, and TensorFlow Sequential models.
- **GPU-Accelerated Training**: SVM implementation using cuML for RAPIDS GPU acceleration alongside standard scikit-learn.
- **Hyperparameter Tuning**: GridSearchCV for systematic hyperparameter optimization across models.
- **Deep Learning**: TensorFlow/Keras Sequential model with configurable architecture for classification.

## Model Comparison

| Model                | Accuracy | Precision | Recall | F1-Score | Training Time |
|----------------------|----------|-----------|--------|----------|---------------|
| SVM (sklearn)        | --       | --        | --     | --       | --            |
| SVM (cuML GPU)       | --       | --        | --     | --       | --            |
| MLP (sklearn)        | --       | --        | --     | --       | --            |
| TF/Keras Sequential  | --       | --        | --     | --       | --            |

*Results to be populated after training runs.*

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/thyroid-cancer-classification.git
   cd thyroid-cancer-classification
   ```

2. **Create a virtual environment and install dependencies**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **GPU support (optional)**: For cuML GPU acceleration, install RAPIDS following the [official guide](https://rapids.ai/start.html).

4. **Run the notebooks**:
   - `01_eda.ipynb` - Exploratory data analysis and visualization
   - `02_preprocessing.ipynb` - Data cleaning and feature engineering
   - `03_model_training.ipynb` - Model training, tuning, and comparison

## Project Structure

```
thyroid-cancer-classification/
├── notebooks/          # Jupyter notebooks for EDA, training, evaluation
├── src/                # Source code and utilities
├── models/             # Saved model files
├── requirements.txt
├── .gitignore
└── README.md
```

---

# Clasificacion de Cancer de Tiroides (ES)

Clasificacion del riesgo de cancer de tiroides a partir de caracteristicas clinicas utilizando multiples enfoques de aprendizaje automatico. Este proyecto realiza una comparacion integral entre modelos de ML tradicionales (SVM, MLP), ML acelerado por GPU (cuML) y deep learning (TensorFlow/Keras) para identificar el enfoque mas efectivo en la prediccion de riesgo de cancer de tiroides a partir de datos clinicos de pacientes.

## Caracteristicas Principales

- **Analisis Exploratorio de Datos (EDA)**: Analisis detallado con histogramas, mapas de calor de correlacion y diagramas de caja.
- **Preprocesamiento de Datos**: Escalado de caracteristicas con StandardScaler.
- **Comparacion Multi-Modelo**: Evaluacion lado a lado de SVM, MLP y modelos Sequential de TensorFlow.
- **Entrenamiento Acelerado por GPU**: Implementacion de SVM usando cuML de RAPIDS.
- **Ajuste de Hiperparametros**: GridSearchCV para optimizacion sistematica.
- **Deep Learning**: Modelo Sequential de TensorFlow/Keras con arquitectura configurable.

## Comparacion de Modelos

| Modelo               | Accuracy | Precision | Recall | F1-Score | Tiempo Entren. |
|----------------------|----------|-----------|--------|----------|----------------|
| SVM (sklearn)        | --       | --        | --     | --       | --             |
| SVM (cuML GPU)       | --       | --        | --     | --       | --             |
| MLP (sklearn)        | --       | --        | --     | --       | --             |
| TF/Keras Sequential  | --       | --        | --     | --       | --             |

*Resultados a completar tras las ejecuciones de entrenamiento.*

## Como Ejecutar

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/<tu-usuario>/thyroid-cancer-classification.git
   cd thyroid-cancer-classification
   ```

2. **Crear entorno virtual e instalar dependencias**
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Soporte GPU (opcional)**: Para aceleracion GPU con cuML, instalar RAPIDS siguiendo la [guia oficial](https://rapids.ai/start.html).

4. **Ejecutar los notebooks**:
   - `01_eda.ipynb` - Analisis exploratorio de datos y visualizacion
   - `02_preprocessing.ipynb` - Limpieza de datos e ingenieria de caracteristicas
   - `03_model_training.ipynb` - Entrenamiento, ajuste y comparacion de modelos
