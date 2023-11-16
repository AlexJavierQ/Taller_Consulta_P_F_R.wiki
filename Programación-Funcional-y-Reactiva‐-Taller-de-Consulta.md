 # Trabajo de consulta-Funciones de Alto Orden 
***
Objetivos:
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro
### Descripcion:
La integración numérica desempeña un papel fundamental en la aproximación de áreas bajo curvas, uno de los métodos de integración numérica se denomina como Simpson 1/3.

El método Simpson se utiliza para aproximar el valor de una integral definida, destaca por su eficacia en el caso de funciones suaves y bien comportadas, además, gráficamente el método Simpson usa segmentos en forma de parábolas en lugar de líneas rectas para aproximar el área bajo la curva de una función.

A pesar de que este método destaca por su simplicidad y eficacia, su rendimiento puede verse afectado por la naturaleza de la función y puede no ser la elección óptima en todos los casos.

![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/a818da50-d8cf-4f5d-aa93-1189b9bc7a85)
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/1fcdd26d-230c-4340-b363-c7ba5a8c70ec)


***


##  Realizar 

1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función . Se recomienda analizar lo
siguiente:

>###  a. El tipo de dato que devolverá la función integración:

> El tipo de dato que debería devolver la función integrar es Double, ya que se espera que devuelva el valor aproximado de la integral de la función 
f(x) en el intervalo dado.

***


> ### b. ¿Cuáles son los parámetros que recibe la función?
> Necesitaremos 3 parámetros principales para realizar el cálculo de cualquier integral y son:
> Límites: Dos de los tres parámetros son los extremos del intervalo sobre el cual se realizará la integral, identificados como las variables 
a y b.

```Scala

val a = 3
val b = 5

```
>Función f(x): Es esencial poseer la función que se pretende integrar.

```Scala

def f(x: Double): Double = -x * x + 8 * x - 12

```



***


2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1
### EJERCICIOS:

***

1. 
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/89d5eaea-ad6a-4a40-bf2c-6c4e75530edb)

```Scala
val a = 3
val b = 5
def f(x: Double): Double = -x * x + 8 * x - 12

def integrar(a: Double, b: Double, f: Double => Double): Double = 
  val h = (a + b) / 2
  val resultado = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  resultado

integrar(a,b,f)    // Resultado: 7.333...
```
> Margen de Error:
```Scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(7.33, integrar(a,b,f))  // Margen de Error: 0.0033333333333329662
```

***

### 2. 
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/fc03783d-a00d-4475-aab0-cbeaee81ddee)
```Scala
val a = 0
val b = 2
def f(x: Double): Double = 3 * Math.pow(x,2)
def integrar(a: Double, b: Double, f: Double => Double): Double = 
  val h = (a + b) / 2
  val resultado = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  resultado

integrar(a,b,f)  // Resultado: 8.0
```

 >Margen de Error:
```Scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(8, integrar(a,b,f))  // Margen de Error: 0.0
```

***

### 3. 
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/b31a4695-bfe9-457c-b11d-52b59e4ce47e)

```Scala
val a = -1
val b = 1
def f(x: Double): Double = x + (2 * Math.pow(x,2)) - (Math.pow(x,3)) + (5 * Math.pow(x,4))
def integrar(a: Double, b: Double, f: Double => Double): Double = 
  val h = (a + b) / 2
  val resultado = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  resultado

integrar(a,b,f)  // Resultado: 4.666666666666667
```

>Margen de Error:
```Scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = 
Math.abs(valorEsperado-valorObtenido)
margenError(3.333, integrar(a,b,f))  //Margen de Error: 1.3336666666666668
```

***

### 4. 
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/6e71ffd2-cbd6-4bda-b425-2d075545b41b)

```Scala
val a = 1
val b = 2
def f(x: Double): Double = (2 * x + 1)/(Math.pow(x,2) + x)
def integrar(a: Double, b: Double, f: Double => Double): Double = 
  val h = (a + b) / 2
  val resultado = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  resultado

integrar(a,b,f)  // Resultado: 1.099999....
```

 >Margen de Error:
```Scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(1.09861, integrar(a,b,f))  //Margen de Error: 0.0013899999999997803
```
***

### 5. 
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/8b7eac76-1d97-4fa4-815a-f6e89ffe8cf2)

```Scala
val a = 0
val b = 1
def f(x: Double): Double = Math.pow(2.71828,x)
def integrar(a: Double, b: Double, f: Double => Double): Double = 
  val h = (a + b) / 2
  val resultado = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  resultado

integrar(a,b,f)  // Resultado: 1.7188604774611995
```

 >Margen de Error:
```Scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(1.71828, integrar(a,b,f)) 
```
***

### 6. 
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/824087d3-20e5-49a6-84c4-4fb77b369203)

```Scala
val a = 2
val b = 3
def f(x: Double): Double = 1/sqrt(x-1)
def integrar(a: Double, b: Double, f: Double => Double): Double =
  val h = (a + b) / 2
  val resultado = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  resultado

integrar(a,b,f)  // Resultado: 0.8288488508162422
```

>Margen de Error:
```Scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(0.828427, integar(a,b,f))  
```
***

### 7. 
![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/9d92fbbe-e6f5-4e15-a67e-4fcc398d5e7b)
```Scala
val a = 0
val b = 1
def f(x: Double): Double = 1/(1 + Math.pow(x,2))
def integrar(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val resultado = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  resultado

integrar(a,b,f)   // Retorna: 0.78333...
```

>Margen de Error:
```Scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(0.785398, integrar(a,b,f))  // Margen de Error: 0.0020646666666667146
```
***

## 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:

![image](https://github.com/AlexJavierQ/Taller_Consulta_P_F_R/assets/116389713/dce020f3-2a29-414d-a53b-bb895d054497)

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.
Según lo establecido podemos establecer una función denominada margenError que toma dos parámetros, el valor deseado y el valor obtenido a través de la función de integración. El cálculo del error se define como el valor absoluto de la diferencia entre el valor esperado y el valor obtenido. En Scala, esto se puede expresar de la siguiente manera:
```Scala
def margenError(valorDeseado: Double, valorObtenido: Double): Double = {
  scala.math.abs(valorDeseado - valorObtenido)
}
```

