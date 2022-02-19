# Project Rules ❗

## Reglas generales

- Usaremos `feature-branch`.Cada vez que se vaya a trabajar en una terea o implementación se tiene que crear una rama nueva donde se trabajara y haciendo pull de la rama master.
- NUNCA SE HARA PUSH A LA MASTER SIN ANTES SER REVISADA POR EL ARQUITECTO MEDIANTE UN PULL REQUST.
- El arquitecto analizará el pull request y solo aceptará los cambios si los considera pertinentes, en caso tal de que no se acepten el desarrollador debera revisarlo y correguir sus errores.
- El código subido tiene que estar bien tabulado e identado (Eslint, Prettier y Editconfig serán los encargados de esta función).
- Todos los archivos y clases deben de ser nombrados según las reglas de convención.
- Los commits contendrán una breve descripción de la función agregada o corregida.

##React

* Al abrir {, utilice siempre una nueva línea para el código.
* En un bucle el parámetro (HTML) pasado debe terminar con una coma al final.
* Sólo incluya un componente React por archivo.
* Utilice siempre la sintaxis JSX.
* Inserte siempre un espacio después de abrir y antes de cerrar las llaves de la expresión jsx.


##NEST.JS

* Mantenga siempre un espacio antes y después (excepto si provoca un espacio final): 
*  { y }.
*  Atribución.
*  Operadores condicionales.
* Utilice siempre ; excepto en condiciones, bucles y funciones.
* Los objetos cortos pueden ser declarados en una sola línea, en este caso no utilice la coma final.
* Si el objeto tiene demasiadas propiedades, utilice varias líneas, siempre con una coma al final.
* Las cadenas deben usar '.
* Las excepciones son las cadenas de las plantillas y el HTML en React (que deben ser ")

##Condicionales

IF
* Los paréntesis y la nueva línea son siempre necesarios.
* Cuando hay demasiadas condiciones hay que dejar claro el significado de la condición compuesta. Si se va a utilizar en múltiples lugares extraiga a una función y utilice if (canContinue())
* Cuando se rompa la condición en varias líneas, mantenga siempre el operador al principio de la línea.
* if / else if / else siempre se usaran en una linea nueva.

LOOPS

* Siempre dejar un espacio despues de una declaracion de un loop.

##Functions
* El nombre de la función y () deben ir juntos.
* Añadir un espacio después del cierre ().
* Añadir un espacio después de la coma en los argumentos.
* Abrir paréntesis en la misma línea.
* Las funciones anónimas deben tener un espacio entre la función y (.
* No hay punto y coma después del bloque de la función.
* Las funciones de flecha deben utilizar siempre (), incluso para un solo parámetro.
* Añadir un punto y coma después del bloque de código.

## Standards

* En el nombre de las clases, archvivos y metodos se debe nombrar las palabras separadas por mayúsculas usando la notacion de uppercamel case. Ejemplo "autController"
* Solo se importaran las librerias necesarias para la el archivo dentro de si mismo.


## Conventions

Para los nombres de los metodos: Cuando un objeto tiene una relacion con 'algo', como objeros, parametros, etc.
 se deben usar estos nombres.
* set()
* has()
* all()
* get()
* replace()
* remove()
* clear()
* isEmpty()
* add()
* register()
* count()
* keys()




