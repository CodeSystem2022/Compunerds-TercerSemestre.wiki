## En JavaScript, las funciones son bloques de código reutilizables que realizan una tarea específica. Puedes definir funciones para encapsular la lógica de tu programa y ejecutarla en cualquier momento que lo necesites. Aquí tienes información sobre cómo puedes crear y utilizar funciones en JavaScript:
### Definir una función:
Puedes definir una función utilizando la palabra clave function, seguida del nombre de la función, paréntesis que pueden contener parámetros separados por comas (opcional) y las llaves que contienen el cuerpo de la función.

`function nombreDeLaFuncion(parametro1, parametro2) {
  // Cuerpo de la función
}
`

### Llamar a una función:
Para ejecutar el código dentro de una función, simplemente utiliza el nombre de la función seguido de paréntesis que pueden contener los argumentos (valores) que se pasan a los parámetros de la función.

`nombreDeLaFuncion(valor1, valor2);
`
### Retornar un valor:
Puedes usar la palabra clave return dentro de una función para devolver un valor. Esto permite que la función calcule un resultado y lo devuelva al punto donde se llamó.

`function sumar(a, b) {
  return a + b;
}
var resultado = sumar(3, 5); // resultado contendrá el valor 8`

### Funciones anónimas:
También puedes crear funciones anónimas, que no tienen un nombre asignado. Estas funciones se pueden asignar a variables o utilizarse como argumentos en otras funciones.

`var miFuncion = function(parametro) {
  // Cuerpo de la función
};
miFuncion(valor);
`
### Funciones flecha (arrow functions):
A partir de ECMAScript 6, puedes utilizar funciones flecha, que son una forma más concisa de escribir funciones en JavaScript. Estas funciones tienen una sintaxis especial con la flecha (=>), y tienen un comportamiento ligeramente diferente en cuanto al alcance del this.

`var sumar = (a, b) => a + b;
var resultado = sumar(3, 5); // resultado contendrá el valor 8
`

### Estas son solo algunas de las características básicas de las funciones en JavaScript. Hay muchas más cosas que puedes hacer con ellas, como utilizar funciones como argumentos, funciones recursivas, funciones de orden superior, entre otros.