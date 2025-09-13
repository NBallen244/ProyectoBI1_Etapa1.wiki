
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

Para reducir el número posible de palabras a incluir en el diccionario de la matriz TF-IDF, así como asegurar precisión bajo el contexto de cada opinión, nos decidimos por recurrir a la lematización. Esto no solo asegura una reducción de palabras a una misma raíz semántica, sino que también permite (si bien no se solicitó), identificar y comprender los palabras que se atribuyen a cada categoría en algunos modelos (algo dificil de hacer con stemming, siendo que las raizes morfológicas que ofrece aveces ni siquiera son palabras).

A falta de un lematizador en idioma español en la librería nltk, recurrimos a otra librería: [Stanza](https://stanfordnlp.github.io/stanza/lemma.html), desarrollada por la Universidad de StandFord
