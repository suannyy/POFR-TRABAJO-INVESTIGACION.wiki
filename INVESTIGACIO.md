# ¿QUE SON LAS FUNCIONES ANONIMAS?

Una función anónima es una función que no se almacena en un archivo de programa, pero se asocia con una variable cuyo tipo de datos es function_handle. Las funciones anónimas pueden aceptar varias entradas y devuelven una salida. Solo pueden contener una instrucción ejecutable.
Por ejemplo, cree un identificador para una función anónima que busque el cuadrado de un número:
```
sqr = @(x) x.^2;

```
La variable sqr es un identificador de función. El operador @ crea el identificador y los paréntesis () inmediatamente después del operador @ incluyen los argumentos de entrada de la función. Esta función anónima acepta una sola entrada x y devuelve implícitamente una sola salida, un arreglo del mismo tamaño que x que contiene los valores cuadrados.

Busque el cuadrado de un valor particular (5) pasando el valor al identificador de la función, tal y como pasaría un argumento de entrada a una función estándar.
```
a = sqr(5)
a =
   25
```
#  EN ESCALA

Scala provee una sintaxis relativamente livana para definir funciones anónimas. Ejemplo en Scala usando una función anónima, pero con un propósito diferente: calcular el producto de tres números y luego sumarle un número adicional.

// Definimos una función anónima que calcula el producto de tres números y le suma un cuarto número
```
val calcularResultado: (Int, Int, Int, Int) => Int = (x: Int, y: Int, z: Int, adicional: Int) => (x * y * z) + adicional
```
// Llamada a la función anónima con diferentes valores para cada parámetro
```
val resultado = calcularResultado(2, 3, 4, 5)
println(s"El resultado de la operación es: $resultado")
```
#BIBLIOGRAFIA

https://scalajp.github.io/scala.github.com/es/tutorials/tour/anonymous-function-syntax.html

https://la.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html



