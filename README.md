# TelecomX LATAM Parte2
## 📊 Predicción de Abandono de Clientes (Telecom Churn Analysis)

Este proyecto final aplica técnicas de **Machine Learning** para identificar patrones de comportamiento en clientes de una empresa de telecomunicaciones y predecir quiénes tienen una alta probabilidad de cancelar su servicio (**Churn**).

## 🎯 Objetivo del Proyecto
Desarrollar un modelo predictivo que permita a la empresa tomar decisiones proactivas de retención, minimizando la pérdida de ingresos mediante la identificación temprana de clientes en riesgo.

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python 3.x
* **Librerías Principales:** * `Pandas` & `NumPy`: Manipulación y limpieza de datos.
    * `Seaborn` & `Matplotlib`: Visualización de datos y matrices de correlación.
    * `Scikit-Learn`: Preprocesamiento (StandardScaler, OneHotEncoding) y Modelado.

---

## 📉 Análisis de Datos (EDA)
Durante la fase de exploración, se identificaron los siguientes hallazgos clave:
* **Desbalance de Clases:** El dataset presenta un ~26% de churn, lo que requirió técnicas de balanceo de pesos en los modelos.
* **Correlaciones Críticas:** * El tipo de contrato (**Month-to-month**) y los cargos mensuales altos son los principales impulsores del abandono.
    * La **antigüedad (tenure)** y los contratos a largo plazo actúan como fuertes retenedores.



---

## ⚙️ Preprocesamiento
1. **Limpieza:** Tratamiento de valores nulos y eliminación de redundancia en variables de cargos totales.
2. **Encoding:** Aplicación de *One-Hot Encoding* para variables categóricas (Contratos, Métodos de Pago, Servicios).
3. **Escalado:** Estandarización de variables numéricas (`StandardScaler`) para optimizar modelos basados en distancias.
4. **División de Datos:** Split 80/20 con **estratificación** para mantener la proporción de la variable objetivo.

---

## 🤖 Modelos Evaluados

Se compararon dos aproximaciones distintas para entender el compromiso entre precisión y sensibilidad:

| Modelo | Accuracy | Precision | Recall (Clase 1) | F1-Score |
| **Regresión Logística** | 74.8% | 0.52 | **0.79** | 0.63 |
| **Random Forest** | **78.6%** | **0.63** | 0.47 | 0.54 |

### Conclusión del Modelo
Se seleccionó la **Regresión Logística** como el modelo óptimo para el negocio. Aunque el Random Forest es más preciso, la Regresión Logística logra capturar al **79.4% de los desertores reales**, cumpliendo con el objetivo preventivo de la estrategia de retención.



---

## 💡 Estrategias de Retención Sugeridas
1. **Plan de Migración:** Incentivar a clientes con contratos mensuales a planes anuales mediante descuentos exclusivos.
2. **Digitalización de Pagos:** Promover el cambio de cheque electrónico a pagos automáticos para reducir el churn impulsivo.
3. **Servicios de Valor:** Ofrecer soporte técnico gratuito temporal a clientes con facturación alta para aumentar las barreras de salida.

---

## 🚀 Cómo ejecutar el Notebook
1. Clonar el repositorio.
2. Instalar dependencias: `pip install -r requirements.txt`.
3. Ejecutar `churn_prediction.ipynb` en Jupyter o Google Colab.

---
**Autor:** Oliver C.
**Proyecto Final - Curso de Data Science 2026**
