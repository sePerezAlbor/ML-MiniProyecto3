# Contextualización

## Clasificación de enfermedades cardíacas con modelos bayesianos (GaussianNB)

Este proyecto pertenece al curso de **Machine Learning** de la Universidad del Norte (Proyecto Integrador) y se centra en construir un clasificador **supervisado** para predecir la **presencia o ausencia de enfermedad cardíaca** a partir de indicadores clínicos, priorizando **rapidez, simplicidad e interpretabilidad** propias de los modelos bayesianos.

### Objetivo general

1. **Entrenar un modelo Naive Bayes Gaussiano (GaussianNB)** para clasificar la presencia de enfermedad cardíaca.
2. **Implementar un pipeline reproducible** de preprocesamiento y modelado con *scikit-learn*.
3. **Evaluar e interpretar** el desempeño mediante métricas estándar y análisis probabilístico del aporte de cada variable.

### Contexto aplicado

En entornos clínicos se requieren modelos **transparentes** que apoyen el **diagnóstico temprano**. Los clasificadores bayesianos resultan adecuados por su **interpretabilidad** (probabilidades y verosimilitudes por variable), su **bajo costo computacional** y su **robustez** en escenarios con múltiples mediciones clínicas (signos vitales, síntomas, antecedentes).

### Enfoque metodológico

* **Datos y variables**

  * Dataset sugerido: **UCI Heart Disease** (303 registros).
  * Variables típicas: edad, sexo, presión arterial, colesterol, frecuencia cardiaca máxima, dolor torácico, angina inducida por ejercicio, glucosa elevada, entre otras.
  * Variable objetivo: **target** (1 = enfermedad presente, 0 = ausencia).

* **Preprocesamiento**

  * Limpieza de valores faltantes y/o códigos especiales.
  * **Codificación de variables categóricas** (p. ej., *ChestPain*, *Thal*).
  * Escalado solo si se combina con comparativos que lo requieran (no es obligatorio para GaussianNB).
  * División de datos con `train_test_split`.

* **Modelado**

  * **Pipeline**: transformaciones + `GaussianNB`.
  * (Opcional) Comparar con `BernoulliNB`/`MultinomialNB` si se **discretizan** variables.
  * **Validación cruzada** para estimar la **robustez** del clasificador.

* **Evaluación e interpretación**

  * Métricas: **accuracy, precision, recall, F1-score**, **matriz de confusión**.
  * **Curva ROC** y **AUC**.
  * Visualizaciones de **distribuciones condicionales** $p(x_j | y)$, **densidades gaussianas** por clase y **probabilidades predichas**.
  * (Opcional) Comparativo con **Regresión Logística** para contrastar interpretabilidad y desempeño.

### Resultado esperado

Un **notebook modular y documentado** que incluya:

* Exploración y **preprocesamiento** del dataset.
* **Pipeline** con `GaussianNB` y (opcional) modelos comparativos.
* **Métricas y visualizaciones** claras (ROC/AUC, confusión, densidades por clase).
* **Análisis crítico**: variables más influyentes desde la perspectiva probabilística, **fortalezas y limitaciones** (independencia condicional), y **aplicabilidad clínica**.

### Restricciones didácticas

* Uso **obligatorio** de `Pipeline` de *scikit-learn*.
* **No** usar `GridSearchCV` (GaussianNB carece de hiperparámetros principales).
* Trabajo **reproducible**, **bien documentado** y con **justificación** del enfoque bayesiano en el contexto médico.

### Herramientas sugeridas

`pandas`, `numpy`, `scikit-learn`; `matplotlib`, `seaborn`; **Jupyter Notebook** o **Google Colab**.

### Diseño sugerido del notebook

1. **Carga y análisis exploratorio** (EDA) del UCI Heart Disease.
2. **Preprocesamiento y codificación** de variables.
3. **Definición del Pipeline** con `GaussianNB` (y comparativos opcionales).
4. **Evaluación y visualizaciones** (métricas, ROC/AUC, matriz de confusión, densidades).
5. **Reflexión crítica y conclusiones** (interpretabilidad, independencia, utilidad clínica).

### Resumen

* **Dataset:** UCI Heart Disease (303 registros, datos clínicos reales).
* **Tarea:** Clasificación binaria (enfermedad presente vs. ausencia).
* **Modelo núcleo:** **GaussianNB** en `Pipeline`.
* **Ventajas clave:** Velocidad, interpretabilidad probabilística, simplicidad y adecuación al ámbito clínico.
