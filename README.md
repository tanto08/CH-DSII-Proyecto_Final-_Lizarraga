# Rendimiento Académico: Un enfoque predictivo sobre los factores que influyen en la performance de estudiantes

## Abstract:

Este proyecto busca desarrollar un modelo predictivo sobre el desempeño estudiantil en las calificaciones finales de un examen. Para ello, se analizan factores personales, familiares, institucionales y conductuales que inciden en la calificación final. El proyecto está dirigido a políticas públicas, equipos interdisciplinarios de ciencia de datos y tomadores de decisiones en el ámbito educativo.

En Argentina, la problemática del bajo rendimiento académico es significativa, con solo el 13% de estudiantes terminando la escuela a tiempo con los aprendizajes esperados. Este análisis se basa en un dataset de 6,607 registros y 20 variables (7 numéricas, 13 categóricas) que incluyen horas de estudio, asistencia, nivel educativo de los padres, tipo de escuela, acceso a internet y discapacidades de aprendizaje.

## Objetivos

### Objetivo General:

*   Desarrollar un modelo de machine learning capaz de predecir el rendimiento académico de estudiantes a partir de factores individuales, familiares e institucionales, con el fin de identificar los principales determinantes del desempeño escolar y apoyar la toma de decisiones educativas basadas en datos.

### Objetivos Específicos:

*   Realizar un análisis exploratorio de datos (EDA) para identificar patrones, tendencias y relaciones entre las variables.
*   Evaluar la calidad de los datos, incluyendo valores faltantes, codificación y distribución.
*   Seleccionar y transformar variables mediante ingeniería de características y codificación.
*   Entrenar y comparar modelos de regresión supervisada (Lineal, Random Forest, XGBoost) para predecir `Exam_Score`.
*   Interpretar la importancia de las variables predictoras.

## Dataset

El dataset utilizado puede encontrarse en: [StudentPerformanceFactors.csv](https://drive.google.com/file/d/1JLXgvrRXSQHK0CzYw8f9Dk2zzrHqi51F/view?usp=sharing)

### Descripción de Columnas Clave:

*   **Hours_Studied**: Horas dedicadas al estudio.
*   **Attendance**: Porcentaje de asistencia a clases.
*   **Parental_Involvement**: Nivel de involucramiento familiar (Low, Medium, High).
*   **Access_to_Resources**: Acceso a recursos educativos (Low, Medium, High).
*   **Sleep_Hours**: Horas de sueño.
*   **Previous_Scores**: Calificaciones previas.
*   **Motivation_Level**: Nivel de motivación (Low, Medium, High).
*   **Internet_Access**: Acceso a internet (Yes, No).
*   **Tutoring_Sessions**: Número de sesiones de apoyo escolar.
*   **Family_Income**: Ingreso familiar (Low, Medium, High).
*   **Teacher_Quality**: Calidad docente (Low, Medium, High).
*   **School_Type**: Tipo de escuela (Public, Private).
*   **Peer_Influence**: Influencia de los pares (Positive, Negative, Neutral).
*   **Physical_Activity**: Nivel de actividad física.
*   **Learning_Disabilities**: Presencia de discapacidades de aprendizaje (Yes, No).
*   **Parental_Education_Level**: Nivel educativo de los padres (High School, College, Postgraduate).
*   **Distance_from_Home**: Distancia desde casa a la escuela (Near, Moderate, Far).
*   **Gender**: Género (Male, Female).
*   **Exam_Score**: **Variable Objetivo** - Calificación final del examen.

## Metodología

1.  **Lectura de Datos**: Carga inicial del dataset y revisión de dimensiones (`df.shape`) e información general (`df.info()`).
2.  **Limpieza y Transformación de Datos**:
    *   **Duplicados**: Verificación y eliminación (si hubiera).
    *   **Valores Nulos**: Imputación de nulos en variables categóricas (`Teacher_Quality`, `Parental_Education_Level`, `Distance_from_Home`) con la moda, dado su bajo porcentaje (menos del 1.5%).
3.  **Estadísticas Descriptivas y EDA**:
    *   **Variables Categóricas**: Análisis de distribución mediante gráficos de conteo.
    *   **Outliers**: Identificación de outliers en variables numéricas mediante boxplots e IQR. Se decidió inicialmente mantenerlos, pero se realizó una prueba posterior sin ellos para comparación.
    *   **Análisis de la Variable Objetivo (`Exam_Score`)**: Rango, media, desviación estándar, y análisis de distribución por género y horas de estudio.
    *   **Correlaciones**: Matriz de correlación para variables numéricas y análisis de relaciones con `Exam_Score` para variables categóricas (boxplots, kde plots, barras apiladas).
4.  **Procesamiento de Datos para Modelado**:
    *   **Eliminación de Columnas Innecesarias**: Se eliminó la columna `Score_Range` (creada para visualización).
    *   **Encoding y Normalización**: Aplicación de One-Hot Encoding para categóricas binarias y Label Encoding para categóricas con más de dos categorías. Normalización de variables numéricas utilizando `MinMaxScaler` o `StandardScaler` según la asimetría (`skewness`).
5.  **Construcción y Evaluación de Modelos de Regresión**:
    *   **División de Datos**: `train_test_split` (70/30) para entrenamiento y prueba.
    *   **Modelos Evaluados**: Regresión Lineal, Árbol de Decisión (DecisionTreeRegressor), Random Forest (RandomForestRegressor) y Gradient Boosting (GradientBoostingRegressor).
    *   **Métricas**: R^2, MAE, MSE, RMSE.
    *   **Comparación con y sin Outliers**: Se reentrenaron los modelos después de eliminar los outliers de `Exam_Score`, observando una mejora significativa en el rendimiento predictivo.
6.  **Optimización del Modelo Gradient Boosting**:
    *   **GridSearchCV**: Búsqueda de hiperparámetros óptimos (`n_estimators`, `learning_rate`, `max_depth`) con validación cruzada (5 folds) y métrica `neg_mean_squared_error`.
    *   **Entrenamiento Final**: Se entrenó el modelo Gradient Boosting con los hiperparámetros óptimos.

## Hallazgos Clave y Rendimiento del Modelo

*   La eliminación de outliers en la variable `Exam_Score` mejoró consistentemente el rendimiento de todos los modelos.
*   El modelo **Gradient Boosting Optimizado** fue el de mejor desempeño, con los siguientes resultados en el conjunto de prueba (sin outliers):
    *   **R² = 0.97731** (explicando el 97.7% de la varianza en las calificaciones).
    *   **MAE = 0.008177**
    *   **MSE = 0.000104**
    *   **RMSE = 0.010189**
*   Este rendimiento supera significativamente al modelo Gradient Boosting no optimizado (R² = 0.731658).

### Importancia de las Variables (Modelo Gradient Boosting Optimizado):

Los factores más influyentes en el `Exam_Score` fueron:
1.  **Attendance (Asistencia)**: El predictor más dominante.
2.  **Hours_Studied (Horas de Estudio)**: Impacto positivo significativo.
3.  **Previous_Scores (Notas Anteriores)**: Fuerte indicador del desempeño futuro.
4.  **Access_to_Resources (Acceso a Recursos)**: Impacto considerable en el rendimiento.
5.  **Parental_Involvement (Involucramiento Parental)**: Rol importante en el éxito académico.
6.  **Tutoring_Sessions (Sesiones de Tutoría)**: Contribución positiva al puntaje.

## Conclusiones

El modelo Gradient Boosting optimizado proporciona una herramienta robusta y altamente confiable para predecir las calificaciones estudiantiles, con una precisión muy alta. Los hallazgos subrayan la importancia fundamental de la asistencia y las horas de estudio, junto con el acceso a recursos y el apoyo familiar y académico, como determinantes clave del rendimiento académico.

## Próximos Pasos

*   **Ajuste Fino y Validación Cruzada**: Explorar otros modelos (e.g., LightGBM) y técnicas de validación cruzada más avanzadas.
*   **Ingeniería y Selección de Características**: Crear nuevas variables o aplicar técnicas avanzadas para mejorar la precisión.
*   **Análisis de Errores**: Investigar los casos con mayores errores del modelo.
*   **Despliegue del Modelo**: Planificar cómo integrar el modelo para predicciones en tiempo real.
*   **Clustering o Clasificación**: Explorar la transformación del problema a uno de clasificación (ej. Aprobado/Reprobado).
*   **Recolección de Más Datos**: Incorporar nuevas variables relevantes para mejorar la capacidad predictiva.
