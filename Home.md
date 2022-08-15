# Lecturas y referencias

### (Video) Redes Transformer [link](https://www.youtube.com/watch?v=Wp8NocXW_C4)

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

