El objetivo principal de este proyecto fue construir un modelo de machine learning capaz de predecir si un cliente de una empresa de telecomunicaciones cancelará o no su servicio. Para ello, utilizamos un conjunto de datos que contenía información sobre el perfil de los clientes, sus servicios contratados y su historial de pagos.

El problema se abordó como un problema de clasificación binaria, donde la variable objetivo Churn tenía dos valores: "Sí" y "No".

Pasos Clave del Análisis
Exploración y Pre-procesamiento de Datos:

Identificamos las variables más importantes para la predicción.

Manejamos valores faltantes en la columna account.Charges.Total, rellenándolos con 0, ya que representaban a clientes nuevos.

Codificamos las variables categóricas a un formato numérico utilizando pd.get_dummies para que los modelos pudieran interpretarlas.

Identificamos un desbalance de clases, con un 73.5% de clientes que no cancelaron y un 26.5% que sí lo hicieron.

Análisis de Correlación y Visualización:

Realizamos un análisis de correlación y visualización para entender la relación entre las variables. Los gráficos de boxplots y scatter plots confirmaron que el Tiempo de Contrato (customer.tenure) y el Gasto Total (account.Charges.Total) estaban fuertemente correlacionados con la cancelación.

Un mapa de calor nos permitió identificar que la mayoría de las variables categóricas, como el tipo de contrato y el servicio de internet, también tenían una influencia importante.

Modelado y Evaluación:

Probamos dos modelos de clasificación: Regresión Logística y Random Forest. Para ambos, utilizamos una estrategia para mitigar el desbalance de clases (class_weight='balanced'), lo que garantizó un mejor rendimiento en la clase minoritaria (Churn = 1).

El modelo de Regresión Logística fue el que mostró el mejor rendimiento, con un recall y f1-score superiores. Esto sugiere que, para este conjunto de datos, un modelo más simple que se enfoca en las relaciones lineales fue más efectivo que el modelo más complejo de Random Forest.

El Random Forest, aunque fue ajustado con GridSearchCV, no logró superar a la Regresión Logística, lo que nos enseña que un modelo más complejo no siempre es la mejor opción.

Análisis de Importancia de Variables:

Para la Regresión Logística, analizamos los coeficientes para entender la influencia de cada variable. Los factores con mayor impacto fueron el customer.tenure, el account.Contract y el account.Charges.Total.

Para el Random Forest, usamos la métrica de importancia de características del modelo, la cual confirmó que las mismas variables eran las más relevantes para la predicción.

Conclusión y Estrategias
El modelo campeón del proyecto es la Regresión Logística balanceada, ya que ofrece el mejor equilibrio entre rendimiento e interpretabilidad.

El análisis de variables nos proporcionó información valiosa para el negocio, destacando que los clientes con poco tiempo en la empresa y contratos de mes a mes son los más propensos a la cancelación. Con base en esto, se propusieron estrategias de retención enfocadas en estos segmentos de alto riesgo, como programas de bienvenida, encuestas de satisfacción temprana e incentivos para cambiar a contratos a largo plazo.
