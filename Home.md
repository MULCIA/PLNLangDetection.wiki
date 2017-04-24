# Bienvenidos a la Wiki de PLNLangDetection!

Este proyecto ha sido desarrollado para ser evaluado en la asignatura de Procesamiento del Lenguaje Natural del Máster Universitario en Lógica, Computación e Inteligencia Artificial de la Universidad de Sevilla.

Los requisitos quedan explicados (en inglés) en el siguiente [link](https://github.com/MULCIA/PLNLangDetection#requirements). El objetivo aquí es explicar la solución al problema.

Para la implementación de la solución se ha empleado Python3.6.

Las librerías utilizadas se encuentran en [requirements.txt](https://raw.githubusercontent.com/MULCIA/PLNLangDetection/master/requirements.txt). Su instalación se realiza mediante pip3, de la siguiente manera:

`pip3 install -r requirements.txt`

Previamente, se necesitan datos con los que entrenar al sistema y con los que realizar su evaluación. 

Para los datos de entrenamiento, se ha utilizado [Europarl](http://www.statmt.org/europarl/), concretamente los datos provenientes del siguiente [link](http://nltk.ldc.upenn.edu/packages/corpora/europarl_raw.zip).

Para los datos de evaluación, se ha realizado un desarrollo propio, el cual realiza una descarga de ficheros de texto procesados por idioma y tema. Más información en el siguiente [link](https://github.com/serrodcal/WikiCorpus). En el propio repositorio, se encuentra un ejemplo de fichero [topics.json](https://raw.githubusercontent.com/serrodcal/WikiCorpus/master/topics.json), mediante el cual se indica al script los idiomas que se desean contemplar, junto al nombre del directorio objetivo y los temas a descargar.

Para desarrollar el sistema, y cumplir con los requisitos, se ha optado por la creación de dos scripts:
* Script para entrenamiento, [train.py](https://raw.githubusercontent.com/MULCIA/PLNLangDetection/master/train.py).
* Script para evaluación, [classify.py](https://raw.githubusercontent.com/MULCIA/PLNLangDetection/master/classify.py).

Ambos scripts se explican a continuación, pasando a comentar también su código para facilitar su entendimiento.

Un esquema general se puede observar a continuación, donde (a) es una aproximación a train.py, y (b) una aproximación a classify.py.

![principal](http://www.nltk.org/images/supervised-classification.png)

## train.py

Este script es el responsable de realizar el entrenamiento y generar un modelo que se podrá utilizar posteriormente en classify.py para realizar evaluaciones, evitando la necesidad de entrenar el sistema una y otra vez.

Este script se ejecuta de la siguiente forma:

`~$ python3 train.py languages.txt europarl_raw`

En este caso, se utiliza europarl_raw/, como se indica anteriormente, el cual contiene varios directorios por idioma con los mismos textos traducidos a varios idiomas, obtenidos del diario de sesiones del parlamento Europeo. También se indica un fichero [languages.txt](https://raw.githubusercontent.com/MULCIA/PLNLangDetection/master/languages.txt), donde se indica que lenguajes se quiere tener en cuenta a la hora de realizar el entrenamiento. 

Es importante que para cada lenguaje indicado en languages.txt exista un directorio fuente dentro de europarl_raw/.

Una vez ejecutado, se obtiene un fichero llamado modle.pickle, que contiene el modelo necesario para realizar la evaluación en el otro script.

Antes de pasar a comentar el código, hay que tener en cuenta que el número de ficheros de europarl es elevado, como se indica en el siguiente [link](https://github.com/MULCIA/PLNLangDetection#europarl), por lo que la ejecución del sistema puede tomar varios minutos, dependiendo del rendimiento de la máquina donde se realiza la ejecución.

En cuanto a la implementación, en primer lugar se pretende obtener los parámetros introducidos en la llamada por consola:

    parser = argparse.ArgumentParser(description='Train model for document classification')
    parser.add_argument('languages', metavar='M', type=str, help='Languages for training')
    parser.add_argument('dataset', metavar='D', type=str, help='Folder containing the documents within the subfolders')
    args = parser.parse_args()

Para ello se hace uso de la librería [argparse](https://docs.python.org/3/library/argparse.html), la cual simplifica este problema, controlando errores en la llamada.

El siguiente paso consiste en obtener la lista de lenguajes que se desea utilizar:

`languages_for_training = list(open(args.languages,'r'))[0].rstrip().split(',') #Remove \n`

Y a coninuación, la obtención de los ficheros de europarl_raw/, así como, un filtrado de los idiomas que se desean emplear, como se puede observar a continuación:

`files = find_files(args.dataset, languages_for_training)`

    def get_directories(data_path, languages):
        directories = [d for d in listdir(data_path) if not d.startswith('.')]
        for language in languages:
            if language not in directories:
                print("Cannot find '" + language + "'' directory into filesystem.")
                print("Please, check if exists '" + language + "'' into europarl_raw directory or remove from languages.txt.")
                languages = list()
                break
        return languages
    
    def find_files(data_path, languages_for_training):
        files = dict()
        languages = get_directories(data_path, languages_for_training) 
        for lang in languages:
            files[lang] = [f for f in listdir('%s/%s/'%(data_path,lang)) if not f.startswith('.')]
            print("%s : %i ficheros" %(lang,len(files[lang])))
        return files

## classify.py

Este script es el responsable de realizar la evaluación. La salida del mismo es por consola, finalizando con una matriz de confusión, como se muestra a continuación:


               |                           p                                                  |
               |                           o                                                  |
               |                           r                                                  |
               |             s      e      t      i                    f      s               |
               |      f      p      n      u      t      g             i      w      d        |
               |      r      a      g      g      a      e      d      n      e      a      g |
               |      e      n      l      u      l      r      u      n      d      n      r |
               |      n      i      i      e      i      m      t      i      i      i      e |
               |      c      s      s      s      a      a      c      s      s      s      e |
               |      h      h      h      e      n      n      h      h      h      h      k |
    -----------+------------------------------------------------------------------------------+
        french | <14.7%>  0.5%   0.3%   0.5%   0.1%   0.2%   0.1%   0.3%   0.3%   0.1%  25.0% |
       spanish |   0.3% <12.0%>  0.1%   0.4%   0.1%   0.0%   0.1%   0.0%   0.0%   0.0%   0.0% |
       english |   0.5%   0.2%  <8.0%>  0.1%   0.1%   0.1%   0.1%   0.1%   0.1%   0.0%   0.7% |
    portuguese |   0.1%   0.3%   0.0%  <6.8%>  0.0%   0.0%   0.0%   0.0%   0.0%   0.0%   0.1% |
       italian |   0.3%   0.2%   0.0%   0.1%  <6.4%>  0.0%   0.0%   0.0%   0.0%   0.0%   0.0% |
        german |   0.1%   0.0%   0.0%   0.0%   0.0%  <6.5%>  0.0%   0.0%   0.0%   0.0%   0.0% |
         dutch |   0.2%   0.1%   0.0%   0.1%   0.0%   0.0%  <4.0%>  0.0%   0.0%   0.0%   0.0% |
       finnish |   0.0%   0.0%   0.0%   0.0%   0.0%   0.0%   0.0%  <3.4%>  0.0%   0.0%   0.0% |
       swedish |   0.0%   0.0%   0.0%   0.0%   0.0%   0.0%   0.0%   0.0%  <3.2%>  0.0%   0.0% |
        danish |   0.1%   0.1%   0.1%   0.1%   0.0%   0.1%   0.0%   0.0%   0.2%  <1.2%>  0.0% |
         greek |      .   0.0%   0.0%      .      .   0.0%      .   0.0%   0.0%      .  <0.0%>|
    -----------+------------------------------------------------------------------------------+

La ejecución de este script se realiza de la siguiente forma:

`~$ python3 classify.py model.pickle languages.txt ./wikipedia/`

En esta ocasión, necesita de:
* model.pickle fichero que contiene el modelo generado anteriormente mediante train.py.
* languages.txt fichero que contiene la lista de lenguajes que se desea evaluar, al igual que en train.py.
* ./wikipedia/ es el directorio utilizado para probar el sistema durante su desarrollo. El directorio puede ser cualquier otro con directorios por cada lenguaje en su interior. En este caso, se ha utilizado el subproyecto indicado anteriormente para utilizar wikipedia como corpus y realizar así la evaluación.

**Comentar aquí el código**

## _classify.py

Este es un script que se puede utilizar de la siguiente forma:

`~$ python3 classify.py model.pickle "This is an example."`

Su objetivo es poder ejecutar el clasificador indicando el modelo y el texto a identificar, obteniendo una salida como la siguiente:

`This is an example.	english`

## Tecnologías

Las tecnologías utilizadas son:
* [python3](https://www.python.org/download/releases/3.0/)
* [pip3](https://pypi.python.org/pypi/pip)
* [scikit-learn](http://scikit-learn.org/)
* [nltk](http://www.nltk.org/)
* [numpy](http://www.numpy.org/) 
* [scipy](https://www.scipy.org/)
* [tqdm](https://pypi.python.org/pypi/tqdm)
* [wikipedia](https://pypi.python.org/pypi/wikipedia/)