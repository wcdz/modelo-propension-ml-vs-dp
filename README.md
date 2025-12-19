# 🏥 Predicción de Propensión de Renovación de Pólizas de Seguros

## 📋 Descripción del Proyecto

Proyecto de Machine Learning y Deep Learning para predecir la propensión de renovación de pólizas de seguros de una compañía aseguradora. El objetivo es identificar clientes con alta probabilidad de no renovar sus pólizas y crear estrategias de retención personalizadas.

**Contexto de negocio:** Una compañía de seguros necesita maximizar la retención de clientes mediante la identificación temprana de clientes en riesgo de no renovación, permitiendo intervenciones proactivas y optimización de recursos.

---

## 🎯 Objetivos

1. Realizar análisis exploratorio de datos (EDA) completo
2. Crear variables predictivas mediante ingeniería de características
3. Seleccionar las variables más relevantes
4. Implementar y comparar 4 modelos predictivos:
   - Random Forest
   - XGBoost
   - LightGBM
   - Red Neuronal Artificial (ANN)
5. Seleccionar el mejor modelo (Best Champion Model)
6. Generar predicciones y recomendaciones estratégicas
7. Crear plan de incentivos para agentes de ventas

---

## 📁 Estructura del Proyecto

```
Trabajo-final-ML-parte-2/
│
├── assets/                          # Datos originales
│   ├── C04_InsuranceCompany.csv    # Dataset principal
│   └── C04_InsuranceCompany_New.csv # Datos nuevos para predicciones
│
├── notebooks/                       # Notebooks Jupyter
│   ├── P3_Analisis_Exploratorio_Datos.ipynb
│   ├── P4_Ingenieria_Seleccion_Variables.ipynb
│   ├── P5_1_Solucion_Analitica_ML.ipynb
│   ├── P5_2_Solucion_Analitica_DL.ipynb
│   ├── P5_3_Best_Champion_Model.ipynb
│   ├── P5_4_Indicadores_Validacion.ipynb
│   └── P6_Predicciones_Recomendaciones.ipynb
│
├── resultados/
│   ├── modelos/                     # Modelos entrenados (.pkl)
│   ├── graficos/                    # Visualizaciones generadas
│   └── tablas/                      # Datasets y resultados (.csv)
│
└── README.md
```

---

## 🔧 Requisitos

### Librerías Python necesarias:

```bash
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
lightgbm
tensorflow / keras
joblib
```

### Instalación:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm tensorflow joblib
```

---

## 📊 Notebooks del Proyecto

### **P3: Análisis Exploratorio de Datos (EDA)**

**Estado:** ✅ Completado

- Análisis de valores nulos y duplicados
- Estadísticas descriptivas univariadas
- Detección y tratamiento de outliers
- Análisis de correlaciones
- Visualizaciones completas

**Archivos generados:**

- `analisis_valores_nulos.csv`
- `estadisticas_univariadas.csv`
- `reporte_outliers.csv`
- `matriz_correlacion.csv`
- Gráficos: 01-10

---

### **P4: Ingeniería y Selección de Variables**

**Estado:** ✅ Completado

**Ingeniería de Variables:**

1. `payment_discipline_score` - Score de disciplina de pagos
2. `premium_to_income_ratio` - Ratio prima/ingreso
3. `customer_age_years` - Edad del cliente en años
4. `payment_consistency` - Consistencia de pagos
5. `total_late_payments` - Total de pagos tardíos
6. `high_risk_flag` - Bandera de alto riesgo
7. `underwriting_category` - Categoría de suscripción

**Selección de Variables:**

- Análisis de correlación
- Random Forest Feature Importance
- Recursive Feature Elimination (RFE)
- Selección final: Top 15 variables

**Archivos generados:**

- `dataset_con_nuevas_variables.csv`
- `nuevas_variables_creadas.csv`
- `dataset_top15_variables.csv`
- `importancia_consolidada.csv`
- Gráficos: 11-21

---

### **P5.1: Solución Analítica - Machine Learning**

**Estado:** ✅ Completado

**Modelos implementados:**

1. **Random Forest** - Ensemble de árboles de decisión
2. **XGBoost** - Gradient Boosting optimizado

**Proceso:**

- División train/test (80/20)
- Entrenamiento y optimización
- Generación de predicciones
- Cálculo de métricas

**Archivos generados:**

- `random_forest_model.pkl`
- `xgboost_model.pkl`
- `predictions_ml.pkl`
- `train_test_split.pkl`

---

### **P5.2: Solución Analítica - Deep Learning**

**Estado:** ✅ Completado

**Modelos implementados:**

1. **LightGBM** - Gradient Boosting eficiente
2. **Red Neuronal Artificial (ANN)** - Deep Learning

**Arquitectura ANN:**

- Capa de entrada normalizada
- 3 capas ocultas densas (128, 64, 32 neuronas)
- Dropout para regularización
- Función de activación: ReLU
- Salida: Sigmoid (clasificación binaria)

**Archivos generados:**

- `lightgbm_model.pkl`
- `mlp_model.pkl`
- `predictions_dl.pkl`
- `scaler.pkl`
- Gráfico: 23 (curvas de aprendizaje)

---

### **P5.3: Best Champion Model**

**Estado:** ⏳ Pendiente (para compañeros)

**Tareas a realizar:**

- Comparar los 4 modelos (RF, XGB, LGBM, ANN)
- Definir criterios de selección (60% desempeño, 20% interpretabilidad, 10% eficiencia, 10% robustez)
- Calcular métricas completas (Accuracy, Precision, Recall, F1-Score, ROC-AUC)
- Seleccionar el Best Champion Model
- Documentar justificación

**Archivos a generar:**

- `comparacion_modelos.csv`
- `champion_model_info.pkl`

**📝 Nota:** El notebook tiene instrucciones detalladas en comentarios.

---

### **P5.4: Indicadores de Validación**

**Estado:** ⏳ Pendiente (para compañeros)

**Tareas a realizar:**

- Matrices de confusión (4 modelos)
- Classification reports detallados
- Curvas ROC comparativas
- Gráficos comparativos de métricas
- Análisis de errores (FP vs FN)

**Archivos a generar:**

- Gráficos: 24-28
  - 24: Comparación de métricas
  - 25: Curvas ROC
  - 26: Matrices de confusión
  - 27: Comparación integrada
  - 28: Análisis de errores

**📝 Nota:** El notebook tiene instrucciones detalladas en comentarios.

---

### **P6: Predicciones y Recomendaciones**

**Estado:** ⏳ Pendiente (para compañeros)

**Tareas a realizar:**

1. **Cargar el Best Champion Model**
2. **Preparar datos nuevos** (aplicar todas las transformaciones de P4)
3. **Generar predicciones** en datos nuevos
4. **Segmentar clientes** en 5 niveles de propensión:
   - MUY ALTA (≥90%)
   - ALTA (80-90%)
   - MEDIA (60-80%)
   - BAJA (40-60%)
   - MUY BAJA (<40%)
5. **Crear plan de incentivos** diferenciado por segmento
6. **Generar campañas priorizadas** (5 archivos CSV)
7. **Redactar 6 recomendaciones estratégicas**

**Archivos a generar:**

- `predicciones_completas.csv`
- `segmentacion_propension.csv`
- `plan_incentivos.csv`
- `campana_muy_baja.csv`, `campana_baja.csv`, `campana_media.csv`, `campana_alta.csv`, `campana_muy_alta.csv`
- `recomendaciones_estrategicas.txt`
- Gráfico: 29 (segmentación)

**📝 Nota:** El notebook tiene instrucciones detalladas en comentarios.

---

## 🚀 Cómo Ejecutar

### 1. Clonar el repositorio (si usa GitHub)

```bash
git clone <url-repositorio>
cd Trabajo-final-ML-parte-2
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Ejecutar notebooks en orden

```bash
jupyter notebook
```

**Orden de ejecución:**

1. P3_Analisis_Exploratorio_Datos.ipynb
2. P4_Ingenieria_Seleccion_Variables.ipynb
3. P5_1_Solucion_Analitica_ML.ipynb
4. P5_2_Solucion_Analitica_DL.ipynb
5. P5_3_Best_Champion_Model.ipynb ⏳
6. P5_4_Indicadores_Validacion.ipynb ⏳
7. P6_Predicciones_Recomendaciones.ipynb ⏳

---

## 📈 Resultados Principales

### Variables más importantes (Top 5):

1. `perc_premium_paid_by_cash_credit`
2. `age_in_days`
3. `Income`
4. `premium`
5. `Count_more_than_12_months_late`

### Nuevas variables creadas:

- `payment_discipline_score`: Métrica de disciplina de pagos
- `premium_to_income_ratio`: Carga financiera relativa
- `high_risk_flag`: Identificación de clientes de alto riesgo

### Modelos entrenados:

- ✅ Random Forest
- ✅ XGBoost
- ✅ LightGBM
- ✅ Red Neuronal (ANN)

---

## 💡 Recomendaciones de Negocio

El proyecto generará recomendaciones en 6 áreas clave:

1. **Priorización** de clientes en riesgo alto
2. **Automatización** para clientes de alta propensión
3. **Personalización** de incentivos por segmento
4. **Monitoreo** continuo con KPIs
5. **Análisis predictivo** de factores de riesgo
6. **Capacitación** de agentes de ventas

---

## 👥 Equipo

- **Integrante 1**: Análisis Exploratorio (P3)
- **Integrante 2**: Ingeniería de Variables, ML y DL (P4, P5.1, P5.2)
- **Integrantes 3-4**: Selección de modelo, validación y predicciones (P5.3, P5.4, P6)

---

## 📞 Contacto

Para preguntas o colaboraciones, contactar a [correo/usuario].

---

## 📄 Licencia

Este proyecto es parte de un trabajo académico de Machine Learning.

---
