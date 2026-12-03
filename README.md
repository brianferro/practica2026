# ANÁLISIS INTELIGENTE DE PELÍCULAS: predicción de valoraciones, recomendación y descubrimiento de perfiles

## DESCRIPCIÓN

Este proyecto realiza un análisis de un conjunto de datos de películas mediante técnicas de análisis exploratorio, preprocesamiento y aprendizaje automático. El trabajo incluye la exploración y limpieza de los datos, la predicción del IMDb Rating mediante modelos de regresión, un sistema de recomendación de películas basado en similitud de contenido y un análisis de clustering económico utilizando el presupuesto y la recaudación mundial.

## PREGUNTA PRINCIPAL

**¿En qué medida las características narrativas, técnicas y productivas de las películas permiten predecir su valoración en IMDb, identificar perfiles económicos mediante técnicas de agrupamiento y generar recomendaciones basadas en similitud de contenido?**

## OBJETIVOS DEL PROYECTO 

**1. Predecir la puntuación IMDb** de las películas a partir de sus características mediante modelos de regresión.

**2. Construir un sistema de recomendación** de películas basado en similitud de contenido utilizando TF-IDF y similitud coseno.

**3. Descubrir perfiles económicos de películas** mediante técnicas de clustering, considerando variables como el presupuesto estimado y la recaudación mundial.


## DATASET

El proyecto utiliza un conjunto de datos de películas almacenado en el archivo Movies_data.csv. Cada registro representa una película y contiene información relacionada con sus características narrativas, técnicas, productivas y económicas.

### Entre las variables utilizadas en los distintos análisis se encuentran:

**Título de la película (title):** permite identificar cada película.

**IMDb Rating (imdb_rating):** valoración de la película utilizada como variable objetivo en los modelos de predicción.

**Presupuesto estimado (budget(estimated)):** inversión estimada de la película.

**Recaudación mundial (revenue(gross worldwide)):** ingresos obtenidos mundialmente.

**Sinopsis y características de contenido(storyline):** utilizadas para analizar la similitud entre películas y construir el sistema de recomendación.

**Géneros (genres_list):** indica los géneros asociados a cada película.

**Año de estreno (release_years):** indica el año en el que se estrenó la película.

**País de origen (country of origins):** identifica el país o los países de origen de cada película.

**Duración (runtime(minutes)):** representa la duración de la película expresada en minutos.

**Clasificación (certificate):** indica la clasificación o certificación asignada a la película según su contenido.


Las variables se seleccionaron de acuerdo con el objetivo de cada análisis. Para la predicción de IMDb Rating se utilizaron características descriptivas y productivas de las películas, mientras que el sistema de recomendación se basó en información de contenido y el clustering económico se realizó a partir del presupuesto estimado y la recaudación mundial.

El dataset utilizado cuenta con 55 películas.
El archivo Movies_data.csv utilizado para el desarrollo del proyecto fue obtenido de un dataset externo. Por motivos relacionados con la redistribución de datos de terceros, el archivo no se incluye en este repositorio.
Para ejecutar el proyecto, el dataset debe ubicarse dentro de la carpeta data/ con el siguiente nombre:
data/Movies_data.csv
El notebook utiliza esta ruta relativa para cargar los datos.

## METODOLOGÍA 
La metodología del proyecto se dividió en cuatro etapas principales: 

**1. Preparación y limpieza de los datos**
**2. Predicción de IMDb Rating**
**3. Sistema de recomendación**
**4. Clustering económico**

**1. Preparación y limpieza de los datos**
Antes de realizar los diferentes análisis se llevó a cabo una etapa de exploración, limpieza y preparación del dataset.
Se revisaron los tipos de datos, los valores faltantes y la consistencia de las variables utilizadas. También se realizaron transformaciones específicas según las necesidades de cada análisis.
Para los modelos de predicción, el tratamiento de los valores faltantes se incorporó dentro de un Pipeline, permitiendo que las transformaciones se aprendieran a partir del conjunto de entrenamiento y posteriormente se aplicaran al conjunto de prueba.
Para el clustering económico se utilizó un DataFrame específico que contiene únicamente las películas con información disponible de presupuesto y recaudación, evitando generar agrupamientos artificiales mediante la imputación de estas variables.

**2. Predicción de IMDb Rating**
Para predecir la puntuación IMDb de las películas se desarrollaron y compararon dos modelos de regresión: Linear Regression y Ridge Regression.
El dataset se dividió en conjuntos de entrenamiento y prueba mediante train_test_split. El preprocesamiento de las variables se realizó utilizando ColumnTransformer y Pipeline, permitiendo aplicar diferentes transformaciones según el tipo de variable.
Durante el preprocesamiento se trataron los valores faltantes y se transformaron las variables numéricas y categóricas según las necesidades del modelo.
Finalmente, los modelos Linear Regression y Ridge Regression se evaluaron mediante métricas de regresión como MAE, RMSE y R², con el objetivo de comparar su rendimiento en la predicción del IMDb Rating.

**3. Sistema de recomendación**
Se desarrolló un sistema de recomendación de películas basado en la similitud de contenido.
Para representar la información textual de las películas se utilizó TF-IDF (Term Frequency-Inverse Document Frequency), técnica que permite transformar el texto en una representación numérica teniendo en cuenta la relevancia de las palabras.
A partir de esta representación se calculó la similitud coseno entre las películas. Esta medida permite determinar qué películas presentan mayor similitud en función de su contenido.
Finalmente, se implementó una función de recomendación que, a partir del título de una película, identifica y devuelve las películas con mayor grado de similitud.

**4. Clustering económico**
Se realizó un análisis de clustering económico con el objetivo de identificar distintos perfiles de películas según su comportamiento financiero.

Para este análisis se utilizaron las variables presupuesto estimado y recaudación mundial. Las películas que presentaban valores faltantes en alguna de estas variables fueron excluidas específicamente del clustering, evitando imputar valores que pudieran generar agrupamientos artificiales.

Posteriormente, las variables económicas fueron estandarizadas mediante StandardScaler y se aplicó el algoritmo K-Means. La cantidad de grupos se seleccionó utilizando el método del codo, analizando la variación de la inercia para diferentes valores de K.

Finalmente, las películas fueron asignadas a sus respectivos clústeres y se analizaron las características económicas de cada grupo mediante sus valores de presupuesto y recaudación.

## RESULTADOS PRINCIPALES
Los análisis realizados permitieron evaluar la capacidad predictiva de los modelos de regresión, comprobar el funcionamiento del sistema de recomendación e identificar diferentes perfiles económicos dentro del conjunto de películas.

**1. Predicción de IMDb Rating**
La comparación entre los modelos mostró mejores resultados para Ridge Regression frente a Linear Regression.

Los resultados obtenidos fueron:

**Linear Regression**

MAE: 0.533
RMSE: 0.746

**Ridge Regression**

MAE: 0.473
RMSE: 0.586
Ridge Regression presentó menores valores de MAE y RMSE, lo que indica un menor error de predicción en este conjunto de datos.

Debido al tamaño reducido del dataset y a la cantidad de variables predictoras utilizadas, la regularización incorporada por Ridge permitió obtener un modelo más estable que la regresión lineal tradicional.

**2. Sistema de recomendación**
El sistema de recomendación permitió identificar películas similares a partir del contenido de sus sinopsis utilizando TF-IDF y similitud coseno.

Como prueba del funcionamiento del sistema, al utilizar **Gladiator** como película de referencia, el recomendador devolvió:

Gladiator 2
Sisu: Road to Revenge
Final Destination Bloodlines
Conclave
Matrys

El resultado demuestra el funcionamiento del sistema para comparar la información textual de las películas y ordenar aquellas que presentan mayor similitud de contenido.

**3. Clustering económico**
El análisis mediante K-Means permitió identificar tres perfiles económicos a partir del presupuesto estimado y la recaudación mundial.

Para este análisis se utilizaron únicamente las películas que contaban con información disponible en ambas variables económicas, evitando la imputación de valores faltantes y la generación de agrupamientos artificiales.

El clustering se realizó sobre un total de 42 películas, distribuidas de la siguiente manera:

**Cluster 0: 17 películas**, con un presupuesto promedio aproximado de 202 millones de dólares y una recaudación promedio de 627 millones de dólares.

**Cluster 1: 23 películas**, con un presupuesto promedio aproximado de 67,4 millones de dólares y una recaudación promedio de 186 millones de dólares.

**Cluster 2: 2 películas**, con un presupuesto promedio aproximado de 338,5 millones de dólares y una recaudación promedio de 2.426 millones de dólares.

Los resultados permiten distinguir diferentes perfiles económicos dentro del conjunto analizado. El Cluster 1 concentra las películas con menores valores promedio de presupuesto y recaudación, el Cluster 0 representa producciones con niveles económicos superiores y el Cluster 2 agrupa las películas con los valores más elevados de inversión y recaudación.
El Cluster 2 debe interpretarse con precaución, ya que está compuesto únicamente por dos películas y, por lo tanto, no representa un grupo tan numeroso como los otros dos clusters.

En conjunto, los tres análisis muestran diferentes perspectivas sobre las películas: la predicción permite estimar su valoración en IMDb, el recomendador identifica similitudes en su contenido narrativo y el clustering permite reconocer distintos perfiles según su comportamiento económico.

## TECNOLOGÍAS UTILIZADAS

El proyecto fue desarrollado en Python utilizando un Jupyter Notebook en Visual Studio Code.

Las principales librerías utilizadas fueron:
pandas: manipulación, limpieza y análisis de datos.
NumPy: operaciones numéricas.
Matplotlib: creación de visualizaciones.
Seaborn: visualización y exploración de datos.
scikit-learn: preprocesamiento, modelos de regresión, evaluación, TF-IDF, similitud coseno y clustering.
spaCy: procesamiento y lematización del texto utilizado en el sistema de recomendación.
IPython: visualización de resultados dentro del notebook.

## ESTRUCTURA DEL PROYECTO
El proyecto está organizado de forma sencilla para facilitar su comprensión y reproducción.
```
 teclabpracticasDS/
│
├── data/
│   └── Movies_data.csv  # No incluido en el repositorio
│
├── practica1.ipynb
├── README.md
├── requirements.txt
└── .gitignore  
```
Descripción de los archivos:

**data/:** carpeta destinada a contener localmente el dataset utilizado en el proyecto.

**Movies_data.csv:** dataset utilizado para realizar los análisis. Se utiliza localmente, pero no se incluye en el repositorio por tratarse de datos obtenidos de una fuente externa.

**practica1.ipynb:** notebook principal que contiene la limpieza y exploración de los datos, los modelos de predicción, el sistema de recomendación y el clustering económico.

**README.md:** documentación general del proyecto, incluyendo sus objetivos, metodología, resultados e instrucciones para reproducir el análisis.

**requirements.txt:** contiene las librerías de Python necesarias para ejecutar el proyecto.

**.gitignore:** especifica los archivos y carpetas que Git no debe incluir en el repositorio.


## INSTALACIÓN Y REPRODUCCIÓN
Para reproducir el proyecto en otro equipo, se recomienda seguir los siguientes pasos.

**1. Descargar o clonar el repositorio**

Clonar el repositorio de GitHub y acceder a la carpeta del proyecto:
```
git clone https://github.com/brianferro/practica2026.git

cd teclabpracticasDS
```
La URL definitiva del repositorio se añadirá una vez que el proyecto sea publicado en GitHub.

**2. Crear un entorno virtual**

Crear un entorno virtual de Python dentro de la carpeta del proyecto:
```
python -m venv .venv
```
En Windows, activar el entorno con:
```
.venv\Scripts\activate
```
**3. Instalar las dependencias**

Instalar las librerías necesarias utilizando el archivo requirements.txt:
```
pip install -r requirements.txt
```
**4. Descargar el modelo de spaCy**

El sistema de recomendación utiliza el modelo de lenguaje en_core_web_sm. Para instalarlo, ejecutar:
```
python -m spacy download en_core_web_sm
```
**5.Preparar el dataset y ejecutar el proyecto**

El archivo Movies_data.csv no se incluye en este repositorio por tratarse de datos obtenidos de una fuente externa.

Para ejecutar el proyecto, el archivo debe colocarse dentro de la carpeta data/ respetando la siguiente estructura:
```
teclabpracticasDS/
│
├── data/
│   └── Movies_data.csv
│
└── practica1.ipynb
```
Una vez ubicado el dataset en la carpeta correspondiente, abrir practica1.ipynb y ejecutar las celdas del notebook en orden.
El notebook utiliza la siguiente ruta relativa para cargar los datos:

data/Movies_data.csv

Por lo tanto, no es necesario modificar manualmente la ruta mientras se mantenga esta estructura.

## CONCLUSIONES

El proyecto permitió abordar el análisis de las películas desde tres perspectivas complementarias: la predicción de valoraciones, la recomendación basada en contenido y la identificación de perfiles económicos.

En la predicción del IMDb Rating, la comparación entre Linear Regression y Ridge Regression mostró que la regularización de Ridge permitió obtener un modelo más estable y con menores errores de predicción para este conjunto de datos.

Por otro lado, el sistema de recomendación demostró que es posible utilizar la información narrativa de las películas para identificar similitudes entre sus contenidos. Mediante TF-IDF y similitud coseno se pudieron generar recomendaciones a partir de las características textuales de las sinopsis.

El clustering económico permitió complementar estos análisis desde una perspectiva diferente, identificando grupos de películas según sus niveles de presupuesto y recaudación. De esta manera, fue posible observar distintos perfiles económicos dentro del conjunto de datos sin necesidad de utilizar categorías previamente definidas.

En conjunto, los resultados muestran que las características narrativas, técnicas y productivas de las películas pueden ser analizadas mediante diferentes técnicas de Data Science para obtener información tanto predictiva como descriptiva. La combinación de aprendizaje supervisado, procesamiento de texto y aprendizaje no supervisado permitió construir una visión más amplia del dataset y responder a los distintos objetivos planteados en el proyecto.

## LIMITACIONES
El proyecto presenta algunas limitaciones que deben tenerse en cuenta al interpretar los resultados:

**Tamaño del dataset:** el conjunto de datos contiene 55 películas, por lo que los resultados obtenidos no deben considerarse representativos de toda la industria cinematográfica. Un dataset más amplio y diverso permitiría realizar evaluaciones más robustas.

**Valores faltantes:** algunas variables, especialmente las relacionadas con presupuesto y recaudación, presentan datos faltantes. Esto redujo la cantidad de películas disponibles para determinados análisis. En el clustering económico se utilizaron 42 películas que contaban con información disponible en ambas variables.

**Predicción de IMDb Rating:** debido al reducido número de observaciones y a la cantidad de características utilizadas, las métricas obtenidas deben interpretarse dentro del contexto de este dataset y no como una medida del rendimiento del modelo sobre cualquier película.

**Sistema de recomendación:** las recomendaciones se generan a partir de la similitud del contenido textual de las películas disponibles en el dataset. Por lo tanto, el sistema solo puede recomendar títulos que formen parte del conjunto analizado.

**Clustering económico:** los grupos obtenidos dependen de las películas disponibles y de las variables utilizadas, presupuesto y recaudación. Además, uno de los clusters está compuesto únicamente por dos películas, por lo que su interpretación debe realizarse con precaución.

Estas limitaciones representan posibles líneas de mejora para futuras versiones del proyecto, especialmente mediante la incorporación de un conjunto de datos más amplio y diverso.

## AUTOR
Brian Nicolás Ferro

Estudiante de la Tecnicatura en Data Science en Teclab.

Proyecto desarrollado como parte de mi formación académica, con el objetivo de aplicar conocimientos de análisis de datos, Machine Learning y procesamiento de lenguaje natural en un caso práctico.