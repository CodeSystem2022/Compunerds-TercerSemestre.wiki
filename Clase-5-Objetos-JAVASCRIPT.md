### Los métodos get y set son características de JavaScript que permiten definir propiedades con un comportamiento especial al acceder o modificar su valor. Estos métodos son utilizados para implementar el concepto de acceso a propiedades (property accessors) y son parte de la sintaxis de los objetos en JavaScript. Aquí te explico cómo se utilizan:

Método get:
El método get se utiliza para definir el comportamiento al acceder a una propiedad. Permite leer el valor de una propiedad de un objeto como si fuera una propiedad normal, pero en realidad, se ejecuta una función que devuelve el valor deseado. Para definir un método get, se utiliza la palabra clave get seguida del nombre de la propiedad.

`var persona = {
  nombre: "Juan",
  apellido: "Pérez",
  get nombreCompleto() {
    return this.nombre + " " + this.apellido;
  }
};
console.log(persona.nombreCompleto); // "Juan Pérez"
`

Los métodos get y set son características de JavaScript que permiten definir propiedades con un comportamiento especial al acceder o modificar su valor. Estos métodos son utilizados para implementar el concepto de acceso a propiedades (property accessors) y son parte de la sintaxis de los objetos en JavaScript. Aquí te explico cómo se utilizan:

Método get:
El método get se utiliza para definir el comportamiento al acceder a una propiedad. Permite leer el valor de una propiedad de un objeto como si fuera una propiedad normal, pero en realidad, se ejecuta una función que devuelve el valor deseado. Para definir un método get, se utiliza la palabra clave get seguida del nombre de la propiedad.


`var persona = {
  nombre: "Juan",
  apellido: "Pérez", 
  get nombreCompleto() {
    return this.nombre + " " + this.apellido;
  }
};`

console.log(persona.nombreCompleto); // "Juan Pérez"

En el ejemplo anterior, hemos definido un método get llamado nombreCompleto dentro del objeto persona. Al acceder a persona.nombreCompleto, se ejecuta la función asociada y se devuelve el resultado.

Método set:
El método set se utiliza para definir el comportamiento al asignar un valor a una propiedad. Permite establecer el valor de una propiedad de un objeto como si fuera una propiedad normal, pero en realidad, se ejecuta una función que realiza alguna lógica adicional. Para definir un método set, se utiliza la palabra clave set seguida del nombre de la propiedad.

`var persona = {
  nombre: "",
  apellido: "",  
  set nombreCompleto(valor) {
    var partes = valor.split(" ");
    this.nombre = partes[0];
    this.apellido = partes[1];
  }
};
persona.nombreCompleto = "Juan Pérez";
console.log(persona.nombre); // "Juan"
console.log(persona.apellido); // "Pérez"
`
En este ejemplo, hemos definido un método set llamado nombreCompleto dentro del objeto persona. Al asignar un valor a persona.nombreCompleto, se ejecuta la función asociada y se realiza la lógica para separar el nombre y el apellido y asignarlos a las propiedades correspondientes.

Los métodos get y set se utilizan para controlar el acceso y la modificación de propiedades en objetos JavaScript. Pueden ser útiles para realizar validaciones, cálculos o acciones adicionales al acceder o asignar valores a propiedades específicas.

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