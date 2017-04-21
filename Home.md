Bienvenidos a la Wiki de PLNLangDetection!

Este proyecto ha sido desarrollado para ser evaluado en la asignatura de Procesamiento del Lenguaje Natural del Máster Universitario en Lógica, Computación e Inteligencia Artificial de la Universidad de Sevilla.

Los requisitos quedan explicados (en inglés) en el siguiente [link](https://github.com/MULCIA/PLNLangDetection). El objetivo aquí es explicar la solución.

Este sistema tiene dos partes principales:
* Script de entrenamiento de la red bayesiana.
* Script de evaluación de ficheros.

Pero para poder ejecutar ambos script se necesita tener determinados ficheros.

En primer lugar, es necesario contar con un buen corpus de palabras para poder entrenar el sistema. Para ello, se ha utilizado Europarl, que consiste en una serie de ficheros organizados por idiomas, que contienen los mismos textos traducidos a todos los idiomas soportados a partir del diario de sesiones del parlamento europeo.

Su obtención se ve facilitada por el uso de la librería NLTK.

Una vez obtenido el corpus desde Europarl, se puede ejecutar el script de entrenamiento. Este script contiene por un lado un análisis del corpus indicado en la llamada al sistema. En siguiente lugar, realiza un procesado de estos ficheros, de forma que se queden limpios de todo texto que no contenga palabras, es decir, las frases que dicen los eurodiputados durante las sesiones en el parlamento. Los ficheros son separados en un conjunto de entrenamiento, que contiene frases, y se asocia a cada frase una etiqueta, para su clasificación posterior por idiomas.

Para realizar la clasificación se ha utilizado una red Bayesiana, con clasificador Naive Baiyes MultinomialNB el cual es adecuado para problemas de clasificación como en este caso.

Al finalizar la ejecución del script de entrenamiento, se obtiene un fichero cuyo contenido son los parámetros internos de la red Bayesiana que permitirá no tener que entrenar una y otra vez la red Bayesiana de cara a realizar una clasificación.

En la siguiente imagen, se observa el esquema general, siendo la pista superior lo explicado hasta aquí.

![principal](http://www.nltk.org/images/supervised-classification.png)

Para la ejecución del segundo script, el que realiza la clasificación, necesitamos dados los requisitos del trabajo obtener otro corpus para evaluarlo. En este caso, se ha realizado un pequeño desarrollo que obtiene un corpus por temas y lenguajes a partir de Wikipedia.

Una vez realizado esto, se puede proceder a lanzar este script indicando el fichero de configuración con los parámetros obtenidos anteriormente en el entrenamiento y el directorio con el corpus obtenido de Wikipedia.

Tras realizar la evaluación, el sistema realiza un conteo de los aciertos y errores, para construir una matriz que enfrenta cada idioma con todos los demás y calcular las colisiones entre ellos.
