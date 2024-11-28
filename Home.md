# Mini Proyecto: Higher Order Functions
## Programación funcional y reactiva

## Objetivos:
* Aplicar los conocimientos sobre funciones de orden superior.
* Utilizar funciones como parametros para calcular derivadas.
* Implementar un manejo adecuado de excepciones.

Descripcion del Trabajo
Implementar tres metodos de derivacion numerica:
1. Diferencias Finitas hacia Adelante:

$$
f'(x) \approx \frac{f(x+h) - f(x)}{h}
$$

2. Diferencias Finitas Centradas:

$$
f'(x) \approx \frac{f(x+h) - f(x-h)}{2h}
$$

3. Diferencias Finitas hacia Atras:

$$
f'(x) \approx \frac{f(x) - f(x-h)}{h}
$$


donde `h` es un valor pequeno.<br>
Tambien se debe implementar un manejo adecuado de excepciones, tales como:
* Errores de tipos de datos (por ejemplo, si la funcion a derivar no es una funcion numerica).
* Valores de parametros invalidos (como  `h = 0`).
* Cualquier otra excepcion que pueda surgir durante la ejecucion.

## Actividades
1. Implementacion de Funciones
Crear tres funciones con los siguientes parametros:
* Funcion a derivar (`f`).
* Punto de evaluacion (`x`).
* Valor de aproximacion (`h`)<br>
Cada funcion debe incluir un bloque de manejo de excepciones para controlar los posibles errores que puedan ocurrir.

```Scala
object CalculadorasDeDiferencias {

  // Diferencia hacia Adelante
  def diferenciaAdelante(f: Double => Double, x: Double, h: Double): Option[Double] = {
    try {
      if (h == 0) {
        throw new IllegalArgumentException("El valor de 'h' no puede ser 0.")
      }
      Some((f(x + h) - f(x)) / h)
    } catch {
      case e: IllegalArgumentException => 
        println(s"Error en diferenciaAdelante: ${e.getMessage}")
        None
      case e: Exception => 
        println(s"Error inesperado en diferenciaAdelante: ${e.getMessage}")
        None
    }
  }

  // Diferencia Central
  def diferenciaCentral(f: Double => Double, x: Double, h: Double): Option[Double] = {
    try {
      if (h == 0) {
        throw new IllegalArgumentException("El valor de 'h' no puede ser 0.")
      }
      Some((f(x + h) - f(x - h)) / (2 * h))
    } catch {
      case e: IllegalArgumentException =>
        println(s"Error en diferenciaCentral: ${e.getMessage}")
        None
      case e: Exception =>
        println(s"Error inesperado en diferenciaCentral: ${e.getMessage}")
        None
    }
  }

  // Diferencia hacia Atrás
  def diferenciaAtras(f: Double => Double, x: Double, h: Double): Option[Double] = {
    try {
      if (h == 0) {
        throw new IllegalArgumentException("El valor de 'h' no puede ser 0.")
      }
      Some((f(x) - f(x - h)) / h)
    } catch {
      case e: IllegalArgumentException =>
        println(s"Error en diferenciaAtras: ${e.getMessage}")
        None
      case e: Exception =>
        println(s"Error inesperado en diferenciaAtras: ${e.getMessage}")
        None
    }
  }


  def main(args: Array[String]): Unit = {
    val f: Double => Double = x => x * x
    val x = 2.0
    val h = 0.01

    val fdAdelante = diferenciaAdelante(f, x, h)
    val fdCentral = diferenciaCentral(f, x, h)
    val fdAtras = diferenciaAtras(f, x, h)


    println(s"Diferencia hacia Adelante: ${fdAdelante.getOrElse("Error en el cálculo")}")
    println(s"Diferencia Central: ${fdCentral.getOrElse("Error en el cálculo")}")
    println(s"Diferencia hacia Atrás: ${fdAtras.getOrElse("Error en el cálculo")}")
  }
}
```

## 2. Comparación de Métodos

Utilizar `h = 0.0001` para calcular la derivada de:

1. $$f(x) = x^2 + 3x + 5$$ en $$x = 2$$  
   - **Derivada analítica**: $$f'(x) = 2x + 3$$  
   - Evaluada en $$x = 2$$: $$f'(2) = 2(2) + 3 = 7$$

2. $$f(x) = \sin(x)$$ en $$x = \frac{\pi}{4}$$  
   - **Derivada analítica**: $$f'(x) = \cos(x)$$  
   - Evaluada en $$x = \frac{\pi}{4}$$: $$f'\left(\frac{\pi}{4}\right) = \cos\left(\frac{\pi}{4}\right) = \frac{\sqrt{2}}{2} \approx 0.7071067811865476$$

3. $$f(x) = e^x$$ en $$x = 1$$  
   - **Derivada analítica**: $$f'(x) = e^x$$  
   - Evaluada en $$x = 1$$: $$f'(1) = e^1 \approx 2.718281828459045$$

Aplicar los tres métodos numéricos y calcular el error absoluto para cada caso, comparando con el valor de la derivada analítica evaluada en el punto correspondiente. Asegurarse de manejar adecuadamente cualquier excepción que pueda surgir durante los cálculos.

```Scala
object DerivativeComparison {
  // Funciones y sus derivadas analíticas
  def f1(x: Double): Double = x * x + 3 * x + 5
  def f1Derivative(x: Double): Double = 2 * x + 3

  def f2(x: Double): Double = math.sin(x)
  def f2Derivative(x: Double): Double = math.cos(x)

  def f3(x: Double): Double = math.exp(x)
  def f3Derivative(x: Double): Double = math.exp(x)

  // Métodos numéricos para calcular la derivada
  def forwardDifference(f: Double => Double, x: Double, h: Double): Double = 
    (f(x + h) - f(x)) / h

  def backwardDifference(f: Double => Double, x: Double, h: Double): Double = 
    (f(x) - f(x - h)) / h

  def centralDifference(f: Double => Double, x: Double, h: Double): Double = 
    (f(x + h) - f(x - h)) / (2 * h)

  // Función principal
  def main(args: Array[String]): Unit = {
    val h = 0.0001 // Valor de h
    val points = List(
      (f1 _, f1Derivative _, 2.0),               // (Función, Derivada analítica, Punto x)
      (f2 _, f2Derivative _, math.Pi / 4),       // Sin(x) en π/4
      (f3 _, f3Derivative _, 1.0)                // e^x en x = 1
    )

    println("Comparación de métodos numéricos:")

    // Iteramos sobre cada función y calculamos
    for ((f, fDerivative, x) <- points.zipWithIndex.map { case (p, i) => (p, i + 1) }) {
      val (func, analyticFunc, point) = f
      val analytical = analyticFunc(point) // Derivada analítica

      // Calculamos derivadas numéricas
      val forward = forwardDifference(func, point, h)
      val backward = backwardDifference(func, point, h)
      val central = centralDifference(func, point, h)

      // Calculamos errores absolutos
      val errorForward = math.abs(forward - analytical)
      val errorBackward = math.abs(backward - analytical)
      val errorCentral = math.abs(central - analytical)

      // Mostramos resultados
      println(s"\nFunción ${x + 1}:")
      println(f" - Derivada analítica: $analytical%.10f")
      println(f" - Diferencias hacia adelante: $forward%.10f, Error: $errorForward%.10f")
      println(f" - Diferencias hacia atrás: $backward%.10f, Error: $errorBackward%.10f")
      println(f" - Diferencias centradas: $central%.10f, Error: $errorCentral%.10f")
    }
  }
}
```
## 3. Cálculo del Error

Implementar una función para calcular el **error absoluto** entre el valor esperado y el aproximado. Esta función también debe incluir un bloque de manejo de excepciones.

```Scala
object CalculoError {
  // Definición de la función y su derivada analítica
  def f(x: Double): Double = math.pow(x, 3) - 4 * x + 6
  def fDerivative(x: Double): Double = 3 * math.pow(x, 2) - 4

  // Métodos numéricos para calcular la derivada
  def forwardDifference(f: Double => Double, x: Double, h: Double): Double = 
    (f(x + h) - f(x)) / h

  def backwardDifference(f: Double => Double, x: Double, h: Double): Double = 
    (f(x) - f(x - h)) / h

  def centralDifference(f: Double => Double, x: Double, h: Double): Double = 
    (f(x + h) - f(x - h)) / (2 * h)

  // Función para calcular el error absoluto con manejo de excepciones
  def calcularError(valorAproximado: => Double, valorReal: Double): Double = {
    try {
      math.abs(valorAproximado - valorReal)
    } catch {
      case e: Exception =>
        println(s"Error al calcular: ${e.getMessage}")
        Double.NaN // Retorna NaN si ocurre algún error
    }
  }

  // Función principal
  def main(args: Array[String]): Unit = {
    val x = 1.0        // Punto de evaluación
    val h = 0.0001     // Incremento pequeño
    val derivadaReal = fDerivative(x) // Derivada analítica en x = 1

    // Calcular las derivadas numéricas
    val adelante = forwardDifference(f, x, h)
    val atras = backwardDifference(f, x, h)
    val centrada = centralDifference(f, x, h)

    // Calcular errores absolutos
    val errorAdelante = calcularError(adelante, derivadaReal)
    val errorAtras = calcularError(atras, derivadaReal)
    val errorCentrada = calcularError(centrada, derivadaReal)

    // Mostrar resultados
    println("Resultados:")
    println(f" - Derivada real: $derivadaReal%.10f")
    println(f" - Método Adelante: $adelante%.10f, Error: $errorAdelante%.10f")
    println(f" - Método Atrás: $atras%.10f, Error: $errorAtras%.10f")
    println(f" - Método Centrado: $centrada%.10f, Error: $errorCentrada%.10f")
  }
}
```
## Ejemplo de Ejercicio

Para la función $$f(x) = x^3 - 4x + 6$$ en $$x = 1$$:

- **Calcular la derivada analítica**  
  $$f'(x) = 3x^2 - 4$$

- **Implementar los tres métodos con $$h = 0.0001$$**:
  - **Adelante:**  
    $$f'(x) \approx \frac{f(1 + h) - f(1)}{h}$$
  - **Centrada:**  
    $$f'(x) \approx \frac{f(1 + h) - f(1 - h)}{2h}$$
  - **Atrás:**  
    $$f'(x) \approx \frac{f(1) - f(1 - h)}{h}$$

- **Calcular el error absoluto para cada método**:  
  $$\text{Error} = |\text{valor.aproximado} - \text{valor.real}|$$

- **Manejar adecuadamente cualquier excepción** que pueda surgir durante los cálculos.

**CODIGO:**
```Scala
object EjemploEjercicio {
  // Función definida: f(x) = x^3 - 4x + 6
  def f(x: Double): Double = math.pow(x, 3) - 4 * x + 6

  // Derivada analítica: f'(x) = 3x^2 - 4
  def fDerivative(x: Double): Double = 3 * math.pow(x, 2) - 4

  // Métodos numéricos
  def forwardDifference(f: Double => Double, x: Double, h: Double): Double =
    (f(x + h) - f(x)) / h

  def backwardDifference(f: Double => Double, x: Double, h: Double): Double =
    (f(x) - f(x - h)) / h

  def centralDifference(f: Double => Double, x: Double, h: Double): Double =
    (f(x + h) - f(x - h)) / (2 * h)

  // Función para calcular el error absoluto con manejo de excepciones
  def calcularError(valorAproximado: => Double, valorReal: Double): Double = {
    try {
      math.abs(valorAproximado - valorReal)
    } catch {
      case e: Exception =>
        println(s"Error al calcular: ${e.getMessage}")
        Double.NaN
    }
  }

  // Función principal
  def main(args: Array[String]): Unit = {
    val x = 1.0        // Punto de evaluación
    val h = 0.0001     // Incremento pequeño
    val derivadaReal = fDerivative(x) // Derivada analítica en x = 1

    // Calcular derivadas numéricas
    val adelante = forwardDifference(f, x, h)
    val atras = backwardDifference(f, x, h)
    val centrada = centralDifference(f, x, h)

    // Calcular errores absolutos
    val errorAdelante = calcularError(adelante, derivadaReal)
    val errorAtras = calcularError(atras, derivadaReal)
    val errorCentrada = calcularError(centrada, derivadaReal)

    // Imprimir resultados
    println("Resultados:")
    println(f" - Derivada real: $derivadaReal%.10f")
    println(f" - Método Adelante: $adelante%.10f, Error: $errorAdelante%.10f")
    println(f" - Método Atrás: $atras%.10f, Error: $errorAtras%.10f")
    println(f" - Método Centrado: $centrada%.10f, Error: $errorCentrada%.10f")
  }
}
```