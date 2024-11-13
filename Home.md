# Mini Proyecto: Higher Order Functions
Programación funcional y reactiva

# Objetivos:
* Aplicar los conocimientos sobre funciones de orden superior.
* Utilizar funciones como parametros para calcular derivadas.
* Implementar un manejo adecuado de excepciones.

Descripcion del Trabajo
Implementar tres metodos de derivacion numerica:
1. Diferencias Finitas hacia Adelante: <br>
f'(x) \approx \frac{f(x+h) - f(x)}{h}
2. Diferencias Finitas Centradas: <br>
f'(x) \approx \frac{f(x+h) - f(x-h)}{2h}
3. Diferencias Finitas hacia Atras: <br>
f'(x) \approx \frac{f(x) - f(x-h)}{h}

donde h es un valor pequeno. ˜
Tambien se debe implementar un manejo adecuado de excepciones, tales como:
• Errores de tipos de datos (por ejemplo, si la funcion a derivar no es una funcion numerica).
• Valores de parametros inv ´ alidos (como ´ h = 0).
• Cualquier otra excepcion que pueda surgir durante la ejecucin.