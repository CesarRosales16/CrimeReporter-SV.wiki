<br> <p align="center">
    <span>
      <a href="#" target="blank"><img src="https://github.com/dannielarenderos/WebMappingMunicipiosRiosCerrosES/blob/main/img/CrimeReporterLOGO.png" width="500" alt="Crime Reporter SV" /></a>
    </span>
    <br/> 
</p>

# 1. Bases teóricas
## 1.1 Suport-Vector Machine (SVM)
En el aprendizaje automático, las máquinas de vectores de soporte, en inglés, _Support Vector Machine (SVM)_, son modelos de aprendizaje supervisado con algoritmos de aprendizaje asociados que analizan los datos para el análisis de clasificación y regresión. En el caso de la regresión con vectores de soporte o apoyo, la línea que se requiere para ajustar los datos se denomina **hiperplano**, en ingles, _hyperplane_ y al modelo se le conoce como _**Support Vector Regression (SVR)**_.

El objetivo de este tipo de algoritmo es encontrar un hiperplano en un espacio n-dimensional que clasifique claramente los puntos de datos. Los puntos de datos a ambos lados del hiperplano que están más cerca del mismo se denominan _vectores de soporte_, e influyen directamente en la posición y orientación del hiperplano.

### **Hiperparametros en SVR.**

**1. Hiperplano:** Los hiperplanos son límites de decisión que se utilizan para predecir la salida del algoritmo.

**2. Núcleo:** En inglés kernel, es un conjunto de funciones matemáticas que toma los valores de entrada y los transforma en la forma requerida. Generalmente se utilizan para encontrar un hiperplano en el espacio dimensional superior. Los núcleos más utilizados son el lineal (linear), el polinómico (poly), la función de base radial (rbf), por sus siglas en ingles, y el sigmoide. Por defecto, se utiliza el RBF como núcleo y cada uno se utiliza en función del conjunto de datos.

**3. Líneas límite:** Son las dos líneas que se dibujan alrededor del hiperplano a una distancia de _**ε**_ (épsilon). Se utiliza para crear un margen entre los puntos de datos.

## 1.2 Support-Vector Regression (SVR)
La idea básica de SVR es encontrar la línea de mejor ajuste. En SVR, la línea de mejor ajuste es el hiperplano que tiene el máximo número de puntos. Similar a como se puede apreciar en la imagen:
### Centren la imagen y el "pie de foto"
![Support Vector Regression (SVR). Imagen de Semspirit](https://github.com/CesarRosales16/CrimeReporter-SV/blob/main/img/SVR-model.gif)

**Support Vector Regression (SVR). _Imagen de referencia de:_** [Sem Spirit](http://www.semspirit.com/artificial-intelligence/machine-learning/regression/support-vector-regression/support-vector-regression-in-r/)

A diferencia de otros modelos de regresión que tratan de minimizar el error entre el valor real y el predicho, el SVR trata de ajustar la mejor línea dentro de un valor límite. El valor del límite es la distancia entre el hiperplano y la línea límite. La complejidad del tiempo de ajuste de SVR es más que cuadrática [ ![O(f(n))>O(n^2)](https://chart.apis.google.com/chart?cht=tx&chl=O(f(n))%3EO(n^2)) ] con el número de muestras, lo que hace que sea difícil de escalar a conjuntos de datos con más de de 10,000 resgistros, según la propia documentación de _scikit-learn_.

Para conjuntos de datos grandes, se utiliza el SVR lineal o el regresor SGD. El SVR lineal proporciona una implementación más rápida que el SVR, pero sólo considera el núcleo lineal, lo cual no es muy útil para problemas cuya tendencia tiene poca o nula linealidad.

### 1.2.1 Ventajas de SVR
**1.** Es robusto ante los valores atípicos.<br>
**2.** El modelo puede actualizarse fácilmente.<br>
**3.** Tiene una excelente capacidad de generalización, con una alta precisión de predicción.<br>
**4.** Su implementación es sencilla.<br>

### 1.2.2 Desventajas de SVR
**1.** No son recomendados para grandes conjuntos de datos debido a su complejidad en tiempo de ejecución.<br>
**2.** En los casos en los que el número de características para cada punto de datos supera el número de muestras de datos de entrenamiento, el modelo SVR tendrá un rendimiento inferior.<br>
**3.** El parámetro gamma (_**γ**_) define hasta dónde llega la influencia del entrenamiento, con valores bajos que significan "lejos" y valores altos que significan "cerca".

# 2. Implementación del Support-Vector Regression en Crime Reporter SV.
Dado la gran complejidad de la mayoría de algoritmos de Machine Learning no es viable entrenar el modelo al momento de hacer peticiones a una pagina web, es por ello que la comunidad se apoya de librerías como **joblib** para guardar una instancia del modelo y que este persista una vez entrenado. El modelo se desarrolló en Google Colab y con ayuda de joblib este se guardó en un archivo .pkl, dicho modelo entrenado se utiliza para predecir al momento de hacer peticiones en la página web.

## 2.1. Desarrollo del modelo
Se puede acceder al modelo documentado en el archivo [.ipynb](https://github.com/CesarRosales16/CrimeReporter-SV/blob/main/model/ModeloFinal.ipynb) en la carpeta [model](https://github.com/CesarRosales16/CrimeReporter-SV/tree/main/model) y para ejecutarlo puede hacer uso de [Google Colab](https://research.google.com/colaboratory/) o de [Jupyter Notebook](https://jupyter.org/), para su debida ejecución es necesario también los archivos .csv que se encuentran en la carpeta [model/data](https://github.com/CesarRosales16/CrimeReporter-SV/tree/main/model/data), el archivo '_AllMunWithDept.csv_' contiene los nombres de los municipios y los departamentos que se encuentran los datos espaciales del [Geoportal del CNR](https://www.cnr.gob.sv/) mientras que el archivo '_IMLHom.csv_' contiene los registros de homicidios en El Salvador en el período de 2008 a 2018, los cuales se obtuvieron de una [recopilación de Bases de Datos sobre indicadores de criminalidad y justicia en el triángulo norte](https://www.aas.jjay.cuny.edu/single-post/base-de-datos?fbclid=IwAR3Itx49fRZJoazPUPWYLpASA3bag7UjRUCzey4pvtec5O9mjdwG9QLboUE).

### 2.1.1. Librerías necesarias
