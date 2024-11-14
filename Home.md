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
