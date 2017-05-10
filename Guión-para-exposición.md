# Vista general del sistema

El sistema se compone principalmente en dos módulos, como se puede ver a continuación.

![principal](http://www.nltk.org/images/supervised-classification.png)

Esta es una imagen obtenida de la documentación de NLTK, dónde se muestra un ejemplo parecido de clasificación. Parecido porque en este caso se busca poder clasificar un texto por el idioma en el que está escrito.

Se observan los siguiente módulos:
1. Módulo de entrenamiento: es el responsable de hacer que la red bayesiana aprenda. En este caso se ha optado por utilizar una Red Bayesiana. En la demo que se mostrará a continuación se utiliza como entrada ficheros provenientes de Europarl.
2. Módulo de clasificación: es el responsable de clasificar texto nuevo utilizando la red bayesiana que tenemos a partir del módulo de entrenamiento.

## Módulo de entrenamiento

En nuestro caso se tiene ficheros de Europarl clasificados por idiomas. Estos son procesados para eliminar de ellos todo lo que no nos interese, como por ejemplo, etiquetas XML entre otras. Además, ya que es requisito del sistema, se hace una división del texto en frases de entre 1 a 20 palabras de forma aleatoria, manteniendo el etiquetado según el idioma.

Una vez realizado esto, se necesita extraer características del texto que nos permitan identificar el idioma y posteriormente se necesita construir una entrada (vector) que entienda la red bayesiana. Para ello, utilizamos  _TfidfVectorizer_ de Scikit-Learn, el cual convierte una colección de elementos en una matriz de características en función de la frecuencia de terminos.

**Mostrar código aquí**.

## Módulo de aprendizaje

Este módulo es igual que el anterior, excepto que emplea el modelo obtenido previamente y se utiliza de la misma forma. La diferencia la encontramos cuando ya obtenemos la salida desde la red bayesiana, en este caso, el idioma en el qué está escrito según nuestro modelo.

Como partimos de fuentes diferentes, que en este caso es Wikipedia, conocemos el idioma en el que están escritos los textos. Esto nos permite evaluar cómo de buena es la red bayesiana para este tipo de problemas y/o si está bien entrenada.

La imagen no representa exactamente como funciona este módulo, ya que se tiene como entrada el etiquetado por idioma del texto junto al mismo, y se compara, utilizando una matriz de confusión, para obtener las colisiones, es decir, los errores que se cometen.

**Mostrar código aquí**.

# Demo

**Mostrar demo aquí**.