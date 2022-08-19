# Preguntas a contestar

## ¿En qué consiste el método que utilizará? (Descripción de la Técnica a Implementar)

1 Recopilación de los datos

2.1 Embedding tradicional

2.1.1 Preprocesamiento de texto para métodos de embedding tradicional

2.1.2 Aplicación de embedding

2.2 BERT

2.2.1 Preprocesamiento de texto para BERT

2.2.2 Aplicación de BERT

3 Ajuste y entrenamiento de modelos de clasificación de Machine Learning y Deep Learning

4 Comparación de resultados entre métodos embeding y modelos de clasificación

## ¿En qué otras aplicaciones similares se ha aplicado? (Estado del Arte)

La idea de comparar modelos de _embedding_ y de clasificación de SPAM para evaluar sus rendimientos no es nueva, hay abundante literatura en que los investigadores, principalmente en el mundo del _Machine Learning_, comparan los resultados entre sus modelos y los resultados de otro autores, para obtener así rendimiento más elevados, acercándose muchas veces a un 100% de exactitud según la métrica elegida. 

Los modelos tradicionales de _embedding_ tal como **TF-IDF**, **Bag of Words** o **Count Vectorizer** suelen ser los mas abordados en la literatura, variando principalmente en el modelo seleccionado o los pasos de preprocesamiento del texto (_Stop Word, LowerCase, Stemming, Lemmatización_), y comparando sus resultados con diferentes modelos de _Machine Learning_ [1] [2] [3] [4] y _Deep Learning_ [5]. Sin embargo, los recientes avances en _Deep Learning_ y métodos de _Natural Language Processing_ han incorporado nuevas formas de representación del texto como el famoso modelo **BERT**, permitiendo a los investigadores entrenar y comparar modelos más potentes [6] [7] [8] [9].


[1] Rodrigues, A. P., Fernandes, R., Aakash, A., Abhishek, B., Shetty, A., Atul, K., Lakshmanna, K., Shafi, R. M. "Real-Time Twitter Spam Detection and Sentiment Analysis using Machine Learning and Deep Learning Techniques". Computational Intelligence and Neuroscience, 2022. 


[2] Kontsewaya, Y., Antonov, E., Artamonov, A. (2021). "Evaluating the Effectiveness of Machine Learning Methods for Spam Detection." Procedia Computer Science, 190, 479–486. 


[3] Wang, G., Lu, T., Yin, H., Liu, B., Zeng, X., Dong, P., Li, W., Zhang, C., Zhou, J. (2021). "SMS Spam Detection Using Machine Learning." Journal of Physics: Conference Series, 1797(1), 012017.


[4] J’anez-Martino, F., FIDALGO, E., Gonz’alez-Mart’inez, S.,Velasco-Mata, J. (2020). "Classification of Spam Emails through Hierarchical Clustering and Supervised Learning."


[5] Gadde, S., Lakshmanarao, A., Satyanarayana, S. (2021). "SMS Spam Detection using Machine Learning and Deep Learning Techniques." 2021 7th International Conference on Advanced Computing and Communication Systems, ICACCS 2021, 358–362. 


[6] Tida, V. S., Hsu, S. H. (2022). "Universal Spam Detection using Transfer Learning of BERT Model." Proceedings of the 55th Hawaii International Conference on System Sciences.


[7] Sahmoud, T., Mikki, Dr. M. (2022). "Spam Detection Using BERT."


[8] AbdulNabi, I., Yaseen, Q. (2021). "Spam Email Detection Using Deep Learning Techniques." Procedia Computer Science, 184, 853–858.


[9] Rojas-Galeano, S. (2021). "Using BERT Encoding to Tackle the Mad-lib Attack in SMS Spam Detection." 


## ¿Cuáles son sus supuestos y Alcances? (Supuestos y Alcances)

- El preprocesamiento del texto en los métodos de embedding tradicional deben ser más intensivos que los basados en BERT, debido que este último toma "atención" en todas las palabras y considera el contexto de la palabra utilizada.


## ¿Qué espera obtener como resultado al aplicarlo? (Resultados Esperados)

# Implementaciones

- LSTM : [link](https://www.analyticsvidhya.com/blog/2021/05/sms-spam-detection-using-lstm-a-hands-on-guide/)
- Machine Learning : [link](https://keras.io/examples/nlp/fnet_classification_with_keras_nlp/)
- FNet : [link](https://www.analyticsvidhya.com/blog/2021/05/sms-spam-detection-using-lstm-a-hands-on-guide/)

# Hallazgos

- PNL : Procesamiento del Lenguaje Natural
- _Epoch_ en Redes Neuronales : Las épocas o _epoch_ se refiere a un ciclo a través del conjunto de datos de entrenamiento completo. Por lo general, el entrenamiento de la RN toma más de una épocas, así la RN puede generalizar mucho mejor.

## Preprocesamiento de los datos 

- Detener palabras : Es una técnica de preprocesamiento para PNL que identifica las palabras de detención que ocurren con mayor frecuencia y que no dan ningún valor adicional al contexto.
- _Stemming_ : Es un método para reducir la palabra, eliminando sufijos o prefijos para reducirla hastasu raíz (o en inglés a un _steam_).   
- _Lemmatización_ : Es una forma de reducir la palabra al sinónimo raíz de una palabra, a diferencia del _Steaming_, reduce las palabras sinónimos a una única palabra de diccionario.
- Números a palabras : 100 dolares o cien dólares es lo mismo, pero para una máquina no lo es. Por lo tanto, para este trabajo se utiliza la librería num2word [link](https://num2word.com)

- WorldCloud : Utilizado para representar las palabras mas frecuentes, interesante para en AED. [link](https://github.com/amueller/word_cloud)


## SESGOS!

- Sesgos en BERT [link](https://huggingface.co/bert-base-cased)

## Embeding

Word embedding es el nombre de un conjunto de modelos de lenguaje y técnicas de aprendizaje en procesamiento del lenguaje natural (PLN) en donde las palabras o frases del lenguaje natural son representadas como vectores de números reales. [link](https://es.wikipedia.org/wiki/Word_embedding)

- CountVectorizer : Es una técnica para convertir texto en números

- TF-IDF : Es una técnica utilizada en PNL, y consiste en evaluar la relevancia de una palabra para un documento en una colección de documentos y luego presenta la información en un vector unitario. 

- Word2Vec

- GloVe : Es un método de aprendizaje no supervisado para obtener representación de palabras a vectores. [link docu](https://nlp.stanford.edu/projects/glove/)

- ELMo

- BERT

* La principal diferencia anterior es una consecuencia del hecho de que Word2vec y Glove no tienen en cuenta el orden de las palabras en su entrenamiento: ELMo y BERT tienen en cuenta el orden de las palabras (ELMo usa LSTMS; BERT utiliza Transformer, un modelo basado en la atención con codificaciones posicionales para representar las posiciones de las palabras).
# Lecturas y referencias

## (Video) Redes Transformer [link](https://www.youtube.com/watch?v=Wp8NocXW_C4)

Redes transformer nacen con el desarrollo del Procesamiento del Lenguaje Natural (NLP).

NLP busca que los computadores logren entender, interpretar y manipular el lenguaje humano.

Hasta hace poco las Redes Recurrentes (RNN) dominaban esta área, debido a que se trataba el lenguaje como una secuencia y estas redes se especializan en trabajar con secuencias, sin embargo, el inconveniente es que las RNN tienen memoria a corto plazo, hasta LSTM. Por lo tanto, para textos pequeños podría ser bastante bueno, sin embargo, para textos más largos, estas redes pierden el contexto inicial.

Las redes transformer tienen memoria a largo plazo, a diferencia de las RNN que procesan en serie, las transformen procesan en paralelo.

Para procesar un texto, dicho texto se convierte en una representación numérica utilizando un EMBEDDING y luego una codificación de posición. Luego, los vectores resultantes pasan por un proceso de codificación, y se encarga de extraer la información más relevante de la secuencia. 

- Embeding : Es un algoritmo que convierte un texto en una serie de vectores o tokens, es decir, una representación numérica que puede ser comprendida por la red. 
- Codificador de Posición : Debido a que la red lee el texto en paralelo, es necesario aportarle la posición de cada vector. Cada posición se suma a cada token, por lo que cada vector tendrá un patrón numérico único con su posición.
- Codificador 1 : Rede neuronal que codifica el texto para obtener su información más relevante, dentro de ella poseemos bloquies:
> Bloque Atencional : Procesa la totalidad de los token ingresado para encontrar relaciones entre ellas. Expresa las relaciones de manera numérica.

## (Video) Las REDES NEURONALES ahora prestan ATENCIÓN! - TRANSFORMERS ¿Cómo funcionan? [link](https://www.youtube.com/watch?v=aL-EmKuB078)

Las Redes Transformer orientadas a NLP buscan relacionar todas las palabras de un texto con todas, por lo tanto, se generan **vectores Querys** y **vectores Keys** de cada palabra, donde cada vector es una representación de cada palabra. Un vector Query busca la relación (vectorial) con todos los vectores Keys (todas las palabras de una oración), y aquellas palabras (vectores Keys) con mayor relación vectorial con la palabra analizada (uno de los vectores Query) son las que serán más importante en su contexto, generando así un **vector de Atención**. El resultado final se obtiene una matriz de atención de cada palabra con el resto de la oración. Por lo tanto, no importa lo lejos que este una palabra de otra, esta red logra a través de la matriz de atención resultante, encontrar la relación entre las palabras sin importar su distancia.


## (Video) INTRO al Natural Language Processing (NLP) #1 - ¡De PALABRAS a VECTORES! [link](https://www.youtube.com/watch?v=Tg1MjMIVArc) ¿Qué es un EMBEDDING? [link](https://www.youtube.com/watch?v=RkYuH_K7Fx4)

Dado que los computadores y las redes neuronales solo trabajan con representaciones numéricas, una forma de transformar una palabra es asignándole un valor numérico aleatorio a cada palabra, si embargo, el primer inconveniente es que al asignarle un valor numérico aleatorio las palabras poseerán distancia entre ellas.

Otra solución es transformar en cada palabra en una representación vectorial de dimensión igual al tamaño del vocabulario. Por lo tanto, cada palabra se representa en su propia dimensión, por lo que cada palabra estará geométricamente en la misma distancia que cualquier otra, esta solución es conocida como **One-Hot Encoding**. Sin embargo, este método se vuelve ineficiente cuando tenemos vocabularios demasiados extensos, además, sabemos que existen relaciones entre palabras que perfectamente están más cercanas que otras.

Necesitamos una red aprenda a comprimir al texto a partir de las relaciones entre ellas, creando una representación vectorial más compacta según la representación, sin embargo, cada representación se especializará según el contexto por cual se entrena la red. Por lo tanto, la codificación desde una representación **One-Hot Encoding** a una más densa y con relaciones, se llama **Embedding** y se realiza a través de una red neuronal. Esto se logra a través de una red neuronal pre entrenada que cuenta ya con los mecanismo de obtención de relaciones para transferirlos a una proceso especializado, de aquí nace la idea de **Redes Transformer**.

## (Lectura) Real-Time Twitter Spam Detection and Sentiment Analysis using Machine Learning and Deep Learning Techniques [link](https://www.hindawi.com/journals/cin/2022/5211949/)

El objetivo del paper es determinar si un tweet es "spam" o "ham" y evaluar la emoción del tweet. 

Para la detección de Spam, luego de utilizar el preprocesamiento, se utilizaron las técnicas de Machine Learning: Arboles de Decisión, Regresión Logística, Bayes Ingenuo Multinomial y Bernulli, SVM y Bosques Aleatorios, y de Deep Learning, se utilizaron: RNN, LSTM, BiLSTM y CNN. Luego se analiza en rendimiento de cada clasificador.

### Metodología

El paso inicial es la recopilación de los datos, luego se realiza una exploración de los datos. Posteriormente se realizó en preprocesamiento de los datos, que incluye: (1) filtrado, (2) tokenización, (3) eliminación de palabras de detención y (4) stemming/lemmatización. Posteriormente se realiza una representación vectorial utilizando TF-IDF y Bag of Words

![img](https://static-02.hindawi.com/articles/cin/volume-2022/5211949/figures/5211949.fig.001.svgz)

### Resultados

Los resultados para las técnicas de Machine Learning se muestras a continuación.

![ML Results](https://static-02.hindawi.com/articles/cin/volume-2022/5211949/figures/5211949.fig.003.svgz)

Los resultados para Deep Learning fueron los siguientes.

![dl_result](https://static-02.hindawi.com/articles/cin/volume-2022/5211949/figures/5211949.fig.004.svgz)

## Analysis of Optimized Machine Learning and Deep Learning Techniques for Spam Detection [link](https://ieeexplore.ieee.org/abstract/document/9422508)

La identificación de correo electrónico no deseado y no spam es una de las tareas más desafiantes tanto para los proveedores de servicios de correo electrónico como para los consumidores. Los spammers intentan difundir hechos engañosos a través de mensajes irritantes atrayendo la atención del usuario.

## SMS Spam Detection using Machine Learning and Deep Learning Techniques [link](https://ieeexplore.ieee.org/abstract/document/9441783)

Los investigadores obtienen los datos del repositorio UCI, luego aplicar diferentes técnicas de preprocesamiento de texto para limpiar el dataset, para luego aplicar técnicas de Embedding (Count Vectorizer, TF-IDF y Hashing Vectorizer), luego se aplican las técnicas de ML: Naive Bayes, RL, kNN, Arboles, Bosques, SVM, y se utiliza el método de Deep Learning LSTM.

![method2](https://prnt.sc/EUF6fRv19vb_)

Por último se comparan los resultados de los algoritmos por cada técnica de Embeddingm utilizando las métricas Precision, Recall y Accuracy. Obteniendo como resultado la LSTM con mejor precisión: 0.985.

## Evaluating the Effectiveness of Machine Learning Methods for Spam Detection [link](https://www.sciencedirect.com/science/article/pii/S1877050921013016)

Los autores evalúan diferentes técnicas de ML para clasificar Spam, como NB, SVM, KNN, Arboles. Para ello realizan un preprocesamiento removiendo valores indefinidos, gaps, numeros, puntuaciones y stop words, aplican Lower Case, tokenizan con CountVectorizer y luego de entrenar los modelos, comparan con accuracy, precision, recall, F-Score y ROC.


## SMS Spam Detection Using Machine Learning [link](https://iopscience.iop.org/article/10.1088/1742-6596/1797/1/012017/meta)

La metodología propuesta es (1) una recolección de datos de Kaggle, (2) limpieza de los datos: remoción de espacios blancos, aplicar lowercase, remover las puntuaciones, tokenizar el mensaje, aplicar steamming, etc. (3) generar un conjunto de entrenamiento y testing, (4) vectorizar (embedding) utilizando TF-IDF, (5) predecir y evaluar.

## Opinion spam detection using Deep Learning [link](https://ieeexplore.ieee.org/abstract/document/9566048)

Los autores comparan las técnicas tradicionales de ML como SVM, RL, Bayes contra Redes Neuronales Convolucionales (CNN), además aplican embedding con uso de GloVe. Muestran una mejora sustancial del modelo en comparación de las tradicionales. 

## Classification of Spam Emails through Hierarchical Clustering and Supervised Learning [link](https://www.researchgate.net/publication/341478405_Classification_of_Spam_Emails_through_Hierarchical_Clustering_and_Supervised_Learning)

Los autores comparan los modelos LR, SVM, NB con los métodos de embedding TFIDF y Bag of Words.

## Spam Email Detection Using Deep Learning Techniques [link](https://www.sciencedirect.com/science/article/pii/S1877050921007493)

### Metodología

Los investigadores obtuvieron los datos de dos diferentes fuentes.

Realizaron una exploración de los datos.

Limpiaron los datos eliminando las palabras vacías utilizndo la biblioteca Sklearn, se extrajeron los signos de puntuación, se mantuvo el texto en Mayuscula dado que podría ser indicio de SPAM.

Se utilizó herramientas de tokenización de Keras y luego se vectorizó con las misma libreria utilizando TFIDF, y se codificó SPAM = 1 y HAM = 0.

Se utilizó el modelo BiLSTM para ser comparado con los modelos kNN y Naivy Bayes.

### BERT

El transformador BERT es un modelo preentrenado publicado por Google AI language. Utiliza modelos de atención para aprender la relación contextual entre las palabras en una oración. Consta principalmente de dos partes: un codificador que codifica el texto de entrada y un decodificador para el resultado de salida basado en la tarea

Se utiliza BERT Based Model para la comparación respecto a los otros. [link](https://huggingface.co/models?filter=bert)

## Using BERT Encoding to Tackle the Mad-lib Attack in SMS Spam Detection [link](https://arxiv.org/abs/2107.06400)

El autor utiliza una línea comparativa de los modelos de representación de documentos ampliamente conocidos (BoW y TFIDF) y los compara BERT, utilizando varios algoritmos de clasificación (Arboles de Decisión, kNN, SVM, RL, Naive Bayes, Multilayer Perceptron). Así evaluan los tres modelos de representación del texto junto con el mejor clasificador en base a los experimentos (SVM). Con los modelos clásicos obtuvieron un 94% Balanced Accuracy, mientras que con BERT se obtuvo un 96%.

## Universal Spam Detection using Transfer Learning of BERT Model [link](https://arxiv.org/abs/2202.03480)

El correo no deseado es un gran problema para casi todos los usuarios de Internet, ya que según las estadísticas, el 52 % de los participantes encuestados afirmaron que el correo no deseado era un problema importante [(Svadasu, et al.)](https://ieeexplore.ieee.org/document/8275931).

Según Kaspersky Labs En promedio, el 45,56% del tráfico de correo global fue spam en 2021. [link](https://securelist.com/spam-and-phishing-in-2021/105713/)

Hay principalmente dos tipos de BERT que son BERT base y BERT grande, el BERT base consta de una pila de 12 codificadores del modelo Transformer uno encima del otro y un tamaño oculto de 768, mientras que el BERT grande consta de una pila de 24 codificadores.

Para construir un detector de spam efectivo, ajustamos la base de BERT agregando una capa de clasificación completamente conectada sobre el modelo preentrenado de BERT como se muestra en la figura 3, luego tomamos la salida del codificador final y la alimentamos a una sola capa completamente conectada. para realizar una tarea de clasificación binaria, este proceso se denomina ajuste fino del modelo BERT, la entrada de nuestra capa de clasificación es el estado oculto y la salida es el resultado de la clasificación, ya sea spam o jamón. 

Utilizan BERT-base-NER [link](https://huggingface.co/dslim/bert-base-NER)

