# 🛡️ Detección de Anomalías y Ciberataques en Redes IoT (Machine Learning)

## 📌 Resumen del Proyecto
En un mundo hiperconectado, los dispositivos IoT (Internet de las Cosas) representan el eslabón más débil de la ciberseguridad. Este proyecto utiliza un enfoque de **Data Science y Machine Learning** para analizar un dataset masivo (IoT-23) de tráfico de red, con el objetivo de identificar patrones de ataques y comportamiento automatizado de Botnets. 

El análisis está diseñado para proveer insights accionables a Directores de Seguridad de la Información (CISO) y Administradores de Redes.

## ⚙️ Tecnologías Utilizadas
* **Lenguaje:** Python
* **Manipulación de Datos:** Pandas, NumPy
* **Visualización:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, XGBoost

## 📊 Metodología Aplicada
1. **Análisis Exploratorio de Datos (EDA):** Limpieza de un dataset de más de 6 millones de conexiones, transformación de variables y visualización de la distribución del tráfico (Benigno vs. Malicioso).
2. **Ingeniería de Atributos:** Escalado de variables numéricas (`StandardScaler`) para preparar los datos para los modelos matemáticos.
3. **Aprendizaje No Supervisado:** Aplicación de Reducción de Dimensionalidad (**PCA**) y Clustering (**K-Means**) para la detección de patrones ocultos y *outliers* extremos.
4. **Aprendizaje Supervisado (Clasificación):** Entrenamiento y validación de modelos de Ensamble y Boosting:
   * **Random Forest** (Bagging)
   * **XGBoost** (Boosting)
5. **Optimización de Hiperparámetros:** Búsqueda de la mejor configuración mediante `RandomizedSearchCV` aplicando validación cruzada estratificada.

## 🏆 Resultados y Conclusión de Negocio
Se evaluaron los modelos basándonos en la métrica **Recall** (crítica en ciberseguridad para evitar Falsos Negativos) y **ROC-AUC**.

* Se comprobó el fenómeno del **"Data Ceiling"** (techo de la información), donde algoritmos de arquitecturas opuestas (Bagging vs. Boosting) convergieron exactamente en el mismo margen de error (Recall del 76% para la clase Normal y 100% para Ataques). 
* **Dictamen:** Se seleccionó el modelo **Random Forest Base** para pasar a producción. Al no existir diferencias predictivas que justifiquen el mayor consumo de recursos de XGBoost, Random Forest ofrece una solución hermética contra ataques, bloqueando el 100% de la actividad maliciosa con una arquitectura más estable.

---
*Proyecto final desarrollado para la carrera de Data Science - Coderhouse.*
