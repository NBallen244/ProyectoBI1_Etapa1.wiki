
# Proyecto 1-Etapa 1-Clasificacion
**Integrantes del grupo:**

*   Nicolás Ballén Barajas-202310273
*   Carlos Alberto Poveda Riaño-202315546
*   Edward Camilo Sánchez Novoa-202113020

El siguiente notebook servirá como informe preliminar de la primera etapa de nuestro proyecto 1, dentro del cual, mediante el preprocesamiento de texto, clasificaremos opiniones en tres diferentes categorías. Este se dividirá de la siguiente forma:

- Seccion 1: Documentación de Aprendizaje Automático
- Seccion 2: Entendimiento y Preparación de Datos
- Seccion 3: Construcción y evaluacion de modelos
- Seccion 4: Revisión de Resultados

** NOTA: Informe con codigo y despligue cargado en el repositorio como cuaderno de python (sin seccion 5) .ipynb: [Proyecto-Cuaderno de Python](https://github.com/NBallen244/ProyectoBI1_Etapa1/blob/main/Proyecto_Etapa1.ipynb) **
## Caso
Uno de los mayores desafíos en este proceso es el análisis de información textual  proveniente de distintas fuentes vinculadas a la planificación participativa territorial. Esta  tarea demanda recursos significativos y expertos capaces de relacionar los contenidos con  los ODS. Contar con este conocimiento permitiría tomar decisiones más informadas basadas  en la opinión ciudadana, orientando las políticas públicas hacia el cumplimiento de la Agenda 2030

El UNFPA busca desarrollar un proyecto conjunto con ustedes, cuyo objetivo principal es  vincular de forma automática las opiniones de la ciudadanía con los Objetivos de Desarrollo Sostenible (ODS) 1, 3 y 4 (Fin de la Pobreza, Salud y Bienestar, y Educacion de Calidad). Para ello, se deberá aplicar una metodología de desarrollo de aplicaciones analíticas que permita crear un modelo capaz de analizar y clasificar dichas  opiniones. Este modelo deberá integrarse en una aplicación web o móvil, desde la cual  podrá ser utilizado y reentrenado continuamente a partir de textos en lenguaje natural.

## Seccion 1: Documentacion de Aprendizaje Automático

<img width="1120" height="626" alt="image" src="https://github.com/user-attachments/assets/6d9c8f1a-8797-446f-b9b6-821de9cd0e0a" />

## Seccion 2: Entendimiento y Preparación de Datos

### Carga de Datos

<img width="508" height="453" alt="image" src="https://github.com/user-attachments/assets/6750c7c3-a357-470e-ba89-56d65c167764" />

<img width="448" height="446" alt="image" src="https://github.com/user-attachments/assets/4e321015-078b-4a86-9ca2-560258a3b7b5" />

En un principio, vemos que tenemos 2424 registros completos de texto y labels/etiquetas en entrenamiento, al mismo tiempo que textos en español en los datos de prueba. Para facilitar el manejo mas adelante, cambiamos el tipo de datos de los textos de objeto a texto.

<img width="416" height="492" alt="image" src="https://github.com/user-attachments/assets/53c69959-7e46-40c1-8ebc-fae1ae5722e6" />

Adicionalmente sabemos que las transformaciones y modelos mas adelante se guíaran por un mismo tipo de variables. Para evitar confusiones, homologamos la columna de Textos_español de prueba por textos como en los de entrenamiento.

### Entendimiento

#### Perfilamiento
Dado que contamos en un principio con una unica variable explicativa, decidimos revisar las características de esta, siendo de un texto la longitud del mismo en caracteres y su número de palabras.

<img width="241" height="688" alt="image" src="https://github.com/user-attachments/assets/dd9a0c2e-dbeb-406b-9a97-670d3cd6a4f1" />

En primer lugar, notamos que, ignorando los labels (que sabemos son 1, 3 o 4, siendo esta la variable objetivo), ambos sets de datos tienen textos que por el enunciado sabemos representan opiniones sobre objetivos de desarrollo sostenibles, variando entre 303 y 1492 caracteres de longitud, así como de 41 a 260 palabras.

A continuación, veremos a mas detalles las distribuciones de estas últimas dos medidas, vistas desde cada categoría en los datos de entrenamiento. Esto con la intencion de identificar posibles sesgos o desbalances en los textos mismos entre las diferentes clases.

<img width="668" height="650" alt="image" src="https://github.com/user-attachments/assets/eaa52d71-3920-4ee2-a250-25d8c69492c4" />
<img width="668" height="701" alt="image" src="https://github.com/user-attachments/assets/7d5cfcb3-ccac-483d-a766-90d65d3aac07" />

Como pudimos ver en las gráficas anteriores, si bien no son exactas, todas las estadísticas de longitud y número de palabras son extremadamente similares entre las tres categorías. No habremos de temer un exceso o falta de palabras que pudiera favorecer o desfavorecer a una categoría en específic.

Ahora bien, algo que si nos preocupa es un posible desbalance en los datos, siendo que no sabemos si hay una categoría con mas o menos registros que las demás, resultando en un sesgo hacia la categoría con más registros. Para ello hicimos un conteo con el que corroborar los registros por categoría en los datos de entrenamiento.

<img width="680" height="687" alt="image" src="https://github.com/user-attachments/assets/edceefee-a623-4353-b450-11ceb6da32e3" />

#### Análisis de Calidad

##### Completitud

<img width="347" height="308" alt="image" src="https://github.com/user-attachments/assets/744e84ab-136c-4193-8c68-93485c17082e" />

No se presentaron vacíos en los datos de entrenamiento, ni en los de prueba. 
Vemos entonces que en ambos casos hay un cumplimiento total de la completitud.

##### Unicidad

<img width="391" height="79" alt="image" src="https://github.com/user-attachments/assets/f69df660-dad3-47cb-887f-3ec98cd31b12" />

Nuevamente, no se identificaron duplicados en ningun set de datos de ningun tipo, por lo que ya hay un cumplimiento total de la unicidad

##### Validez
La única invalidez que podemos identificar dadas las llaves que hay dentro de los sets de datos sería la presencia de una categoría diferente a 1, 3 o 4, siendo esta la única aclaración por parte del enunciado en cuanto a los valores ha tener en una variable (lo cual corroboramos con los conteos por categoría anteriormente, con este identificando unicamente estas 3 categorías al momento de agrupar y contar los registros).

Es decir, no hay restricciones o delimitaciones en el texto más alla de ser un texto, por lo que no tenemos razón alguna para identificar invalideces.

##### Consistencia
Nuevamente, la unica inconsistencia que podríamos ver dadas las dos variables que tenemos sería tener registros duplicados con valores diferentes de categoría. Sin embargo, como se vio en la verificación de unicidad, no existen duplicados, por lo que no identificamos inconsistencias en este punto.

### Preparación de Datos

Con tal de convertir los datos de texto a una representación numérica, tal que estos puedan ser procesados por los algoritmos de clasificación que usaremos más adelante, usaremos el modelo **Bag of Words** o bolsa de palabras visto en claso, partiendo de la variación con la Matriz TF-IDF (ajustandonos a la tendencia en lo que preración de textos refieron).

Para seguir con esta estrategía, primero identificaremos las palabras más importantes o relevantes dentro de la totalidad de los textos, lo que implicará una identificación y limpieza de las palabras menos relevantes con tal de terminar unicamente con las más relevantes.

#### Tokenización de los textos
Para empezar, tokenizaremos los textos de cada registro en listas de palabras minúsculas, descartando las denominadas "stopwords", es decir, palabras como artículos, preposiciones, entre otras elementos gramaticales que no contienen valor semántico alguno. Esto significa que no tendrían significado alguno que relacionar con la categoría, y, por el contrario, afectaría negativamente a los modelos desarrollados.

<img width="452" height="401" alt="image" src="https://github.com/user-attachments/assets/298fbb1f-c9cf-4bb5-b4a3-f305b72a83ce" />
<img width="609" height="100" alt="image" src="https://github.com/user-attachments/assets/ac08287b-5533-4bfb-914a-ce7dcd57b5ed" />

Vease que, tras la eliminación de las stopwords y posibles signos de puntuación, reducimos en casi la mitad la cantidad de palabras totales entre todos los textos.

Aun así, seguimos teniendo muchas palabras que, si bien sabemos son repeticiones, no dejan de ser un grán cantidad que muy seguramente entre variaciones de género y cantidad extenderá nuestra matriz TF-IDF horizontalmente. Con tal de reducir aun más nuestra bolsa de palabras y obtener modelos más concisos, decidimos hacer una lematización de todos los tokens obtenidos, reduciendo la variedad de palabras a un misma raiz morfológica común, siendo esta la palabra que al final se usara en el vocabulario de nuestros modelos y en la matriz TF-IDF.

#### Lematizar/Stemming

Para reducir el número posible de palabras a incluir en el diccionario de la matriz TF-IDF, así como asegurar precisión bajo el contexto de cada opinión, nos decidimos por recurrir a la lematización. Esto no solo asegura una reducción de palabras a una misma raíz semántica, sino que también permite (si bien no se solicitó), identificar y comprender los palabras que se atribuyen a cada categoría en algunos modelos (algo dificil de hacer con stemming, siendo que las raizes morfológicas que ofrece aveces ni siquiera son palabras). A falta de un lematizador en idioma español en la librería nltk, recurrimos a otra librería: [Stanza](https://stanfordnlp.github.io/stanza/lemma.html), desarrollada por la Universidad de StandFord. 

Sin embargo, notamos al momento de intentar lematizar los tokens de todos los textos, notamos la alta complejidad de los algoritmos de lematización, resultando altamente lento al momento de lematizar en promedio de 100 palabros por cada uno de los 2424 registros. Esto debido al análisis extra que comprende el análisis morfológico y semántico en la lematización, que no se encuentra en el stemming. Por ende, para propositos de este proyecto, recurriremos a stemming de nltk, aunque consideramos que con lematización se obtendrían variables explicativas más lógicas e informativas al final del día.

* SAMPLE:

<img width="766" height="364" alt="image" src="https://github.com/user-attachments/assets/7f7bc3de-1818-4cde-8ef3-b8527ea6a79f" />
<img width="541" height="95" alt="image" src="https://github.com/user-attachments/assets/144b6658-4b27-4dcc-a310-9f5642e83b70" />

Como podemos ver, gracias al uso del stemming reducimos nuestro vocabulario por casi la mitad.

#### Relevancia por Categoría:

Una de las cuestiones que nos preocupa más adelante (si bien no se nos solicitó dentro de los alcances del modelo a desarrollar) es la identificación de palabras discriminatorias por cada categoría. Esto, por un lado, dado que nos vimos obligados a usar stemming, y, por el otro, que algunos de los modelos que utilizaremos como KNN no discriminan el valor de las variables decisivas por categoría, puesto que ignora la relevancia de las palabras una vez clasificado el texto. Por ende, con tal de tener cierto análisis preliminar al respecto, así como para reducir la complejidad de los modelos descartando varias palabras,queremos la relevancia de los stems o raizes encontradas dentro de los datos de entrenamiento. Esto mediante su frecuencia tanto en la totalidad de los datos como por sus categorías. 


<img width="184" height="712" alt="image" src="https://github.com/user-attachments/assets/5718054a-b5cc-40dc-a76b-d847ecc90c95" />
<img width="567" height="512" alt="image" src="https://github.com/user-attachments/assets/a1c0e5a9-a05b-4575-81ea-b719f12580e0" />

Como podemos ver, entre las 20 raizes mas comunes, se encuentran en el top 5 "educ", "salud" y "pobrez", que, precisamente, podemos asociar a la educación, salud, y pobreza, es decir, ODS 4, 3, y 1 respectivamente. Esto concuerda con el desbalance que vimos previamente en el perfilamiento de datos, habiendo mayor frecuencia en temas de educación (ODS 4).

<img width="586" height="505" alt="image" src="https://github.com/user-attachments/assets/9e23ae4f-630e-4d44-a618-a84442897990" />
<img width="567" height="504" alt="image" src="https://github.com/user-attachments/assets/34d0dbb4-85d7-4ae4-b366-f040d136418f" />
<img width="566" height="523" alt="image" src="https://github.com/user-attachments/assets/deed80e9-6e40-41ab-b284-906ba68a242e" />

Ahora bien, reconocemos que mas de 8000 raices de palabras diferentes son demasiadas variables explicativas para un solo modelo, sin decir que muchas de estas palabras seguro se repetiran veces entre las categorías. Con tal de simplificar nuevamente el modelo, a la vez que tomando la significancia de cada clase, armaremos un vocabulario a base de las palabras mas frecuentes de cada categoría, asegurando de evitar palabras repetidas. De manera arbitraria, y en función a otras cantidades probadas durante el proyecto, reduciremos entonces las palabras a alrededor de 100 palabras (50 por categoría que sin repeticiones se redujeron a 105).

#### Construcción Matriz TF_IDF:

Para terminar, construiremos la matriz TF-IDF que servira como el set de variables explicativas para nuestros modelos.
 * SAMPLE:
<img width="1444" height="363" alt="image" src="https://github.com/user-attachments/assets/1f348ad2-da72-4718-8b75-1e69319e39c2" />

Adicionalmente, recordemos que existía un desbalance de registros por categoría. Para evitar sesgos por ello en nuestro modelos, aplicaremos el método de oversampling SMOTE mas adelante para evitar sesgos durante los entrenamientos de cada modelo.

## Seccion 3: Construcción y evaluacion de modelos

### Division de entrenamiento y Validacion

Con tal de tener datos de entrenamiento y validación previo al uso de las pruebas, dividiremos nuestros datos de entrenamiento en subconjuntos de entrenamiento y validación para verificar el rendimiento del modelo de arboles a continuación. Adicionalmente, para evitar sesgo en modelo alguno, aplicaremos el método SMOTE sobre los datos de entrenamiento, tal que tengamos igual número de registros de cada categoría mediante registros sintéticos

Por su parte, los datos no etiquetados de los datos de prueba serviran como el test final, con el cual se obtendran las predicciones finales.

Las salidas de este paso son:
- `X_train_bal`, `y_train_bal`: entrenamiento balanceado.  
- `X_val`, `y_val`: validación sin balancear.  
- `X_test`: conjunto sin etiquetas.

Adicionalmente, para mayor seguridad en nuestros resultados, haremos uso del GridSearchCv para probar diferentes hiperparámetros, con tal de encontrar aquel que priorize un mejor F1-Score, que es el objetivo que tenemos para los modelos. Haremos esta búsqueda con hasta 20 particiones, siendo que numeros mayores representaron demoras considerables en la extracción de los hiperparámetros.

### Modelo con Arboles de Decisión (Nicolas Ballen)

Un algoritmo de clasificación con árbol de decisión divide recursivamente los datos haciendo en base a comparaciones de sus variables de decisión para formar subgrupos cada vez más homogéneos (cada vez siendo mas de la misma categoría) y terminar en hojas que asignan una clase. En cada paso elige la mejor partición según una métrica de impureza (por ejemplo, Gini o entropía). Para implementarlo, usaremos la implementacion DecisionTreeClassifier de sklearn.

#### Paso 1-Construcción inicial del modelo
Mediante la librería de sklearn.tree, nos servimos para construir lo que la librería define como un DecisionTreetClassifier(), una clase equivalente al arbol de decisiones que constituye a este algoritmo.

#### Paso 2-Definicion de Hiperparametros

Para el caso de los arboles de decisión, tenemos 3 hiperparametros para considerar:

* **Criterio**: Bajo que criterio se valorarán los datos de una variable (entropía o coeficiente de gini)
* **Profundidad maxima**: Que tan bajo se dividirá el árbol. Dado que decidimos tratar con un vocabulario tan grande que dividiría el arbol indefinidamente, haciendolo absurdamente pesado, asumiremos una profundidad maxima de hasta 20 niveles, es decir, 2 a la 20 (es decir casí una MB asumiendo que cada nodo fuera de 1 byte). Esto de igual forma probando profundidades menores con tal de evitar el overfitting.
* **Muestra mínima para separación**: Mínimo de una muestra necesario para poder dividir el nodo padre a otros dos hijos. Por defecto asumimos 2 como suficiente. Sin embargo, como ello resultaría en divisiones constantes hasta hojas de 1 registro (overfit), probaremos también con valores mayores que no dividan tanto los 2436 registros (balanceados).

<img width="684" height="136" alt="image" src="https://github.com/user-attachments/assets/07655b36-0b7b-41b5-8a09-a7fbcd794068" />

#### Paso 3- Validación cruzada para el mejor modelo:

Para terminar, haremos una validación cruzada para probar todos los hiperparametros, y con ello definir el mejor modelo a nuestro alcance. Usando la herramienta GridSearchCV de sklearn, se encontraron los siguientes hiperparámetros:

<img width="526" height="39" alt="image" src="https://github.com/user-attachments/assets/ce521716-3acc-4b23-b463-df19704cca6c" />

#### Paso 4 Revision de Resultados

Ya con un modelo optimizado para el f1-score, todo lo que hicimos fue generar un reporte tras entrenar el modelo correspondiente, haciendo la validación comparando los datos reales de nuestra matriz TF-IDF (val) con las predicciones obtenidas por el mejor modelo de arbol de decisión obtenido. Tanto con los datos de validación como con los de entrenamiento, estos fueron los resultados mediante el classification_report (reporte de classificacion) de sklearn:

<img width="432" height="205" alt="image" src="https://github.com/user-attachments/assets/b512b6a9-5f5d-4df0-85fb-3a50d738093d" />
<img width="513" height="427" alt="image" src="https://github.com/user-attachments/assets/1cbad017-1177-4359-943a-440eb4746bdb" />
<img width="423" height="188" alt="image" src="https://github.com/user-attachments/assets/50bd2eb2-d44f-419e-a013-70c7e01c564a" />
<img width="513" height="436" alt="image" src="https://github.com/user-attachments/assets/32849c11-7fcd-4cf5-a2eb-4e115bba2511" />


Como podemos ver, para un primer modelo, el algoritmo de árboles de decisión arrojo buenos resultados, obteniendo un f1_score promedio de 98% en los datos de entrenamiento, y 91% en los datos de validación.

### Modelo con KNN (Vecinos cercanos) (Carlos Poveda)
La función evaluar_knn entrena un modelo KNN y evalúa su rendimiento con métricas como accuracy, AUC y el reporte de clasificación.
Genera además la matriz de confusión para identificar aciertos y errores por la clase.

Se construye un pipeline que primero normaliza los datos con la norma L2 y luego aplica el clasificador KNN con parámetros por defecto (k=5 y distancia euclídea).
Posteriormente, se evalúa con la función evaluar_knn, obteniendo métricas de desempeño, la matriz de confusión y gráficas de validación.
<img width="932" height="498" alt="image" src="https://github.com/user-attachments/assets/f2022842-f562-4b05-bf29-12eba5862419" />

<img width="444" height="393" alt="image" src="https://github.com/user-attachments/assets/f24a927b-4f6a-4771-81bb-8ba6c7255c40" />

El modelo KNN default con normalización L2 funciona muy bien en este problema, con una precisión global superior al 92% y excelente capacidad de discriminación entre clases.
<img width="946" height="500" alt="image" src="https://github.com/user-attachments/assets/26b49572-ac97-4ac4-be2b-3056fbba24f7" />
<img width="456" height="394" alt="image" src="https://github.com/user-attachments/assets/7b74961a-29e6-4306-9201-87938484e649" />
Este KNN con p=2 logra un rendimiento aceptable (86% accuracy) y buena discriminación (AUC 0.96), pero es menos balanceado que el modelo default. Su principal debilidad es la confusión entre clases 1 y 3, lo que baja la precisión de clase 1 y el recall de clase 3.
<img width="1420" height="82" alt="image" src="https://github.com/user-attachments/assets/a69566d4-56dc-4ba0-b216-da01e64b5372" />
<img width="1026" height="502" alt="image" src="https://github.com/user-attachments/assets/ee5d00af-1d90-4fc1-b586-bdb4d5fa8980" />
<img width="532" height="394" alt="image" src="https://github.com/user-attachments/assets/88c30f43-20b5-4c69-b771-b852197c7c4c" />
Con k=31, el KNN pierde precisión global (85%) frente a valores menores de k, aunque mantiene buen AUC

<img width="2016" height="600" alt="image" src="https://github.com/user-attachments/assets/e3b1a615-6939-4fc3-bf29-a5c73a93d867" />
<img width="433" height="394" alt="image" src="https://github.com/user-attachments/assets/62130ec4-4572-4ab5-97a8-c64d2797f0a6" />
El modelo ajustado con GridSearch (k=15, distancia Manhattan, pesos por distancia) ofrece un equilibrio óptimo entre precisión y recall, logrando alrededor del 90% de exactitud.







### Modelo con Bayes Ingenuos (Camilo Sanchez)

#### Paso 1 — División de train/validation y preparación de conjuntos

En este paso se crea un conjunto de validación a partir de la matriz TF-IDF de entrenamiento (`tfidf_df_entren`) y de las etiquetas correspondientes (`train_bd['labels']`).  
El objetivo es contar con datos independientes para comparar modelos y calcular el **F1-score**, evitando usar el archivo de prueba que no incluye etiquetas.

Se realiza un split estratificado (80/20) para mantener la proporción de clases.  
Posteriormente, se aplica **SMOTE** únicamente sobre el subconjunto de entrenamiento, con el fin de balancear las clases minoritarias.  
El archivo `tfidf_df_prueba` se conserva como `X_test`, ya que será utilizado únicamente al final para generar las predicciones definitivas.

Las salidas de este paso son:
- `X_train_bal`, `y_train_bal`: entrenamiento balanceado.  
- `X_val`, `y_val`: validación sin balancear.  
- `X_test`: conjunto sin etiquetas.

<img width="631" height="200" alt="image" src="https://github.com/user-attachments/assets/4cd666e7-4c45-48b0-8a62-70b51abf88f6" />


#### Paso 2 — Naive Bayes Multinomial: entrenamiento y evaluación en *validation*

Se entrena **MultinomialNB** con `X_train_bal` y `y_train_bal`.  
La evaluación se realiza sobre `X_val` y `y_val` usando **F1-macro** y **F1-weighted**, junto con la matriz de confusión y el *classification report*.  

<img width="438" height="477" alt="image" src="https://github.com/user-attachments/assets/2a66ade3-36de-4e08-bc98-e626e70296aa" />

#### Paso 3 — Naive Bayes Complement: entrenamiento y evaluación en *validation*

En este paso se entrena **ComplementNB**, una variante de Naive Bayes diseñada para mejorar el desempeño en escenarios con clases desbalanceadas.  
El entrenamiento se realiza con `X_train_bal` y `y_train_bal`, y la evaluación con `X_val` y `y_val`.  

Se calculan las métricas **F1-macro** y **F1-weighted**, además de la matriz de confusión y el *classification report*, con el fin de compararlo contra los resultados obtenidos en el Paso 2 con MultinomialNB.

<img width="453" height="480" alt="image" src="https://github.com/user-attachments/assets/27526995-0ac6-4281-a793-c7e44f237cc7" />


Paso 4 — Comparación de variantes de Naive Bayes
Se comparan las métricas obtenidas en validación para las dos variantes de Naive Bayes probadas:

MultinomialNB
ComplementNB
Esto permite observar cuál de los dos enfoques resulta más adecuado en el contexto del proyecto.

<img width="322" height="111" alt="image" src="https://github.com/user-attachments/assets/d73f5502-60fd-44de-8547-9fd7c678d716" />



### Seccion 4: Revision de Resultados


#### Análisis de resultados/Respuestas a Enunciado

a. Descripción de los resultados y aporte a los objetivos del negocio

Los modelos implementados (Arboles de decisión, KNN y Naive Bayes) mostraron un desempeño elevado en la clasificación de opiniones ciudadanas asociadas a las ODS 1,3,4, alcanzando métricas de accuracy cercanas al 90% y F1-SCORE de hasta 93%. los siguientes son los resultados del los modelos

<img width="816" height="258" alt="image" src="https://github.com/user-attachments/assets/0c0e2fa6-52eb-4ae0-8ebe-d027e4f07ee2" />

Estos resultados evidencian que el sistema es capaz de clasificar automáticamente opiniones con un alto grado de confiabilidad, lo que representa una herramienta clave para la organización la posibilidad de analizar grandes volúmenes de información ciudadanas de manera ágil.

b.Palabras identificadas, relacion con ODS y estrategias
El análisis de frecuencia de términos/Raices permitió extraer raíces léxicas fuertemente ligadas a cada ODS. Para el ODS 1 (Fin de la pobreza) destacaron pobrez, ingres, social y niñ; en el ODS 3 (Salud y Bienestar) surgieron salud, atencion, servici, pacient; mientras que en el ODS 4 (Educación de calidad) se repitieron educ, estudi, escuel, docent. Estos patrones confirman que los textos reflejan preocupaciones ciudadanas en torno a ingresos y protección social, acceso y calidad de la atención médica, y formación educativa inclusiva y equitativa.

A partir de esta información, la organización puede plantear estrategias focalizadas: por ejemplo, diseñar programas que fortalezcan la protección social para hogares vulnerables (ODS 1), mejorar la cobertura de servicios de salud mental (ODS 3), e implementar planes de capacitación docente y acceso a infraestructura educativa (ODS 4). La utilidad de este análisis radica en que permite priorizar acciones basadas en evidencia ciudadana.

c) Exportacion de las predicciones ubicadas en: [Predicciones en Pruebas](https://github.com/NBallen244/ProyectoBI1_Etapa1/blob/main/predicciones_multinomialNB.xlsx)

d) [Video Explicativo](https://drive.google.com/file/d/18TeKSGdXvLLD1tLS_9lGipyD7H9ZF3Ed/view?usp=sharing)

## Seccion 5: Aportes de Miembros del Equipo

Para finalizar, y en reconocimiento de los aportes que cada miembro tuvo en el proyecto, a continuación identificaremos que partes y roles tuvieron cada uno en la elaboración del mismo, así como el puntaje asociado a dicho aporte:

### Puntuaciones

* Nicolas Ballen (202310273): Sirvió como guía del proyecto, coordinando reuniones entre los miembros con tal de delegar trabajos y asegurar su unión. La totalidad de la seccion 2 (entendimiento y preparación de textos) y el modelado con el algoritmo de árboles fueron sus principales responsabilidades. También se encargó del registro de este informe en la wiki actual, así como de su publicación. Diremos por ello que fue lider de proyecto, así como de datos dada la preparación que hubo de los mismos. Ante las circunstancias estuvo al tanto de los avances de cada miembro, así como de la calidad de los mismo dentro de lo posible para todos.
-->45 puntos
* Carlos Poveda (202315546): Responsable de la seccion 4 (análisis de resultados), y el modelado mediante KNN, diremos que asumió la posición como lider de analítica. Como parte de la sección 4, se hizo responsable de la presentación de nuestros hallazgos mediante la elaboración del video explicativo. Se presentaron ciertas dificultades de comunicación, las cuales derivaron en ciertas complicaciones al momento de implementar su algoritmo. Aun así, mantuvo dentro de los tiempo compromiso que permitieron eventualmente dar con modelo presentable, así como el video para presentarlo,
--> 20 puntos
* Camilo Sanchez(202113020): Responsable de la seccion 1 (documentacion de aprendizaje automático), así como del modelo orientado a Bayes, diremos que asumio el rol de lider de negocio parcialmente, en tanto la sección 1 comprendio una explicación o reconocimiento de valor para el negocio mediante la aplicación de nuestros modelos de aprendizaje supervisado, así como los aportes que el negocio tuvo para hacer dichos modelos posibles. Se cumplió con la totalidad de sus deberes, aceptando cambios propuestos.
-->35 puntos

### Cosas por mejorar

Debemos reconocer que, bien por saturación de trabajo mal organizado ajeno al proyecto, como por dificultades en la realización de reuniones constantes y estructuradas, el desarrollo del proyecto sufrio varias complicaciones y deficiencias. Reconocemos como se ve en los puntos que no se pudo asegurar una repartición completamente equitativa de los trabajos a realizar, especialmente por avances independientes acelerados por las fechas de entrega. También reconocemos cierta arbitrariedad en la selección de algunas opciones de hiperparámetros, siendo que buscabamos variedad de opciones que, al final del día, nos ofrecieran mejores métricas. Adicionalmente, ciertos errores de comunicación dificultaron la implementación de KNN, dando métricas dudosas posiblemente diferente al F1_score (de ahí que prefirieramos Bayes). En pocas palabras, reconocemos las falencias que el proyecto pudo tener de nuestra parte por la falta de comunicación, por lo cual, a futuro y deseablemente con mas tiempo, recomendaríamos tener mas espacios de intercambio de ideas, evitando malentendidos y superposición de deberes de otras áreas.
