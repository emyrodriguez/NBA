Trucking Litigation Risk & ROI Dashboard

## Contexto del Negocio
En la industria de financiamiento y gestión de litigios, evaluar el riesgo de una demanda requiere cruzar variables financieras, temporales y legales. Este proyecto transforma salidas complejas de Machine Learning en una **herramienta estratégica de toma de decisiones** para analistas no técnicos.

## Arquitectura de la Solución
El sistema utiliza un enfoque híbrido que combina inteligencia artificial con reglas duras de negocio:

*   **Motor de IA (XGBoost Regularizado):** Evalúa casos en disputa (`CONTESTED` o `DENIED`), analizando límites de póliza, días de litigio y montos exigidos para predecir la probabilidad de éxito y evitar falsos positivos.
*   **Reglas de Negocio (Fast-Track):** Si la contraparte admite culpabilidad (`ADMITTED`), el sistema omite el modelo predictivo, asigna una calificación perfecta y recomienda la negociación inmediata, ahorrando poder de cómputo y tiempo.
*   **Proyección Financiera (Expected ROI):** Cruza la probabilidad de éxito de la IA con la demanda financiera (o una estimación 3x basada en gastos médicos) para calcular el Valor Esperado real del caso frente a la "quema de caja" por días de litigio.

## Características del Dashboard
1.  **Visión Global:** KPIs de calidad predictiva (ROC-AUC) y alertas automáticas de calidad de datos (Missingness y Outliers).
2.  **Explicabilidad (SHAP):** Desglose visual de las 5 variables que más suman o restan puntos al caso, eliminando el efecto de "caja negra".
3.  **Next Best Action (NBA):** Sugerencias operativas en texto claro para el equipo legal basadas en el diagnóstico de cada demanda.

## Stack Tecnológico
*   **Lenguaje:** Python 
*   **Machine Learning:** Scikit-Learn, XGBoost, SHAP
*   **Manipulación de Datos:** Pandas, NumPy
*   **Interfaz Interactiva:** IPyWidgets, HTML/CSS
