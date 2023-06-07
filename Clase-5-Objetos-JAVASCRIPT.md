## Constructores de objetos javascript
### En JavaScript, los constructores de objetos son funciones especiales que se utilizan para crear e inicializar nuevos objetos. Estas funciones actúan como plantillas para la creación de múltiples objetos con propiedades y métodos similares.

Aquí tienes dos formas comunes de crear constructores de objetos en JavaScript:

Funciones constructoras:
Puedes definir una función constructora utilizando la palabra clave function. Por convención, los nombres de las funciones constructoras comienzan con una letra mayúscula para distinguirlas de las funciones normales.

`function Persona(nombre, edad) {
  this.nombre = nombre;
  this.edad = edad;
}
// Crear una nueva instancia del objeto Persona
var persona1 = new Persona("Juan", 30);
var persona2 = new Persona("María", 25);
`

En JavaScript, los constructores de objetos son funciones especiales que se utilizan para crear e inicializar nuevos objetos. Estas funciones actúan como plantillas para la creación de múltiples objetos con propiedades y métodos similares.

Aquí tienes dos formas comunes de crear constructores de objetos en JavaScript:

Funciones constructoras:
Puedes definir una función constructora utilizando la palabra clave function. Por convención, los nombres de las funciones constructoras comienzan con una letra mayúscula para distinguirlas de las funciones normales.
javascript

`function Persona(nombre, edad) {
  this.nombre = nombre;
  this.edad = edad;
}
// Crear una nueva instancia del objeto Persona
var persona1 = new Persona("Juan", 30);
var persona2 = new Persona("María", 25);`

En el ejemplo anterior, la función constructora Persona tiene dos parámetros (nombre y edad). Dentro de la función, utilizamos la palabra clave this para asignar los valores de los parámetros a las propiedades del objeto que se está creando.

Clases (introducidas en ECMAScript 2015):
A partir de ECMAScript 2015, se introdujo la sintaxis de clases en JavaScript, que proporciona una forma más clara y concisa de crear objetos y sus constructores.

`class Persona {
  constructor(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
  }
}
// Crear una nueva instancia del objeto Persona
var persona1 = new Persona("Juan", 30);
var persona2 = new Persona("María", 25);`

### En este ejemplo, utilizamos la palabra clave class para definir la clase Persona y el método constructor para inicializar las propiedades del objeto.

En ambos casos, puedes agregar métodos adicionales a los objetos creados utilizando funciones prototipo o métodos de clase, dependiendo de si estás utilizando funciones constructoras o clases.

Recuerda que los objetos creados a través de constructores en JavaScript heredan propiedades y métodos de su prototipo, lo que les permite compartir funcionalidad común entre varias instancias.