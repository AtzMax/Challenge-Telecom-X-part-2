# Challenge-Telecom-X-part-2
Este repositorio contiene un proyecto de Machine Learning aplicado a datos de clientes de Telecom X, cuyo objetivo principal es predecir la cancelación de clientes (Churn).
Se crearon modelos predictivos capaces de prever qué clientes tienen mayor probabilidad de cancelar sus servicios.

## Objetivos del Desafío

* Preparar los datos para el modelado (tratamiento, codificación, normalización).

* Realizar análisis de correlación y selección de variables.

* Entrenar dos o más modelos de clasificación.

* Evaluar el rendimiento de los modelos con métricas.

* Interpretar los resultados, incluyendo la importancia de las variables.

* Crear una conclusión estratégica señalando los principales factores que influyen en la cancelación.

  
A continuación se muestra lo que se realizó:

### Extracción

Carga del dataset inicial.
*  Preparación de los datos
*Codificación de variables categóricas (Encoding).
*Cálculo de la proporción de clientes que cancelaron.
*Análisis de correlación y multicolinealidad.
*Estandarización de características numéricas.
*Análisis de la relación entre variables y Churn.
### Modelado Predictivo
* Regresión Logística.
* Random Forest.
* XGBoost.

### Evaluación de los Modelos

* Evaluación en el conjunto de entrenamiento.
* Validación cruzada.

### Interpretación y Conclusiones

* Importancia de las variables en Regresión Logística.
* Importancia de las variables en Random Forest.
* Importancia de las variables en XGBoost.

##  Herramientas Utilizadas

- **Python**
- **Pandas** (Procesamiento y limpieza de datos)
- **Matplotlib** (Visualización de datos)

  ## Conclusión
  Los resultados muestran que los factores más influyentes en la cancelación de clientes son la duración del contrato, la antigüedad del cliente, el tipo de servicio de internet y el método de pago. Entre los modelos evaluados, la Regresión Logística presentó el mejor desempeño para identificar clientes en riesgo de churn, lo que la convierte en una herramienta útil para implementar estrategias de retención proactivas y reducir la pérdida de clientes.
