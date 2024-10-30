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

En el ámbito de la programación funcional, Scala destaca como un lenguaje versátil y poderoso. Uno de los conceptos fundamentales de Scala, y en realidad en todos los lenguajes de programación funcional, es la función. En este artículo, profundizaremos en el concepto de definir funciones en Scala, ilustrando el tema con ejemplos y proporcionando consejos y trucos para ayudarte a evitar errores comunes. Ejemplo en Scala usando una función anónima, pero con un propósito diferente: calcular el producto de tres números y luego sumarle un número adicional.

// Definimos una función anónima que calcula el producto de tres números y le suma un cuarto número
```
val calcularResultado: (Int, Int, Int, Int) => Int = (x: Int, y: Int, z: Int, adicional: Int) => (x * y * z) + adicional
```
// Llamada a la función anónima con diferentes valores para cada parámetro
```
val resultado = calcularResultado(2, 3, 4, 5)
println(s"El resultado de la operación es: $resultado")
```

## COMPARACION ESTRE FUNCIONES CON NOMBRE Y SIN NOMBRE:
Funciones con nombre: Son aquellas a las que se les asigna un nombre, permitiendo su reutilización en varias partes del código. Suelen definirse con def.

```
def suma(a: Int, b: Int): Int = a + b
```
Funciones sin nombre: Son funciones anónimas, definidas para usarse en el lugar donde se declaran y no necesitan un identificador de nombre. Por lo general, se utilizan para simplificar el código en operaciones de orden superior como map, filter, etc.

```
val sumaAnonima = (a: Int, b: Int) => a + b
```
## TRANSFORMACION DE UNA FUNCION CON NOMBRE A UNA SIN NOMBRE

La función con nombre en Scala sería algo como esto:

```
def producto(n: Int): Int = (1 to n).product
```
Para transformarla en una función sin nombre, podemos asignarla a una variable:

```
val productoAnonimo = (n: Int) => (1 to n).product
```
Ahora productoAnonimo es una función sin nombre que se puede usar de manera similar a la función producto, solo que sin un identificador explícito en la definición.

## BIBLIOGRAFIA

https://scalajp.github.io/scala.github.com/es/tutorials/tour/anonymous-function-syntax.html

https://la.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html

https://www.gyata.ai/es/scala/scala-define-function



