# Nest.js / typescript

* Mantenga siempre un espacio antes y después (excepto si provoca un espacio final): 
*  { y }.
*  Atribución.
*  Operadores condicionales.
* Utilice siempre ; excepto en condiciones, bucles y funciones.
* Los objetos cortos pueden ser declarados en una sola línea, en este caso no utilice la coma final.
* Si el objeto tiene demasiadas propiedades, utilice varias líneas, siempre con una coma al final.
* Las cadenas deben usar '.
* Las excepciones son las cadenas de las plantillas y el HTML en React (que deben ser ")



#React

* Al abrir {, utilice siempre una nueva línea para el código.
* En un bucle el parámetro (HTML) pasado debe terminar con una coma al final.
* Sólo incluya un componente React por archivo.
* Utilice siempre la sintaxis JSX.
* Inserte siempre un espacio después de abrir y antes de cerrar las llaves de la expresión jsx.


## Names
* Utilice PascalCase para los nombres de los tipos.
* Utilice PascalCase para los valores de enum.
* Utilice camelCase para los nombres de las funciones.
* Utilice camelCase para los nombres de propiedades y variables locales.
* No utilice _ como prefijo para las propiedades privadas.
* Utilice palabras enteras en los nombres cuando sea posible.

## Components

* 1 archivo por componente lógico (por ejemplo, analizador, escáner, emisor, verificador).
* No añada nuevos archivos :)
* No exporte tipos/funciones a menos que necesite compartirlos entre varios componentes.
* No introduzca nuevos tipos/valores en el espacio de nombres global.
* Los tipos compartidos deben ser definidos en types.ts.
* Dentro de un archivo, las definiciones de tipos deben ir primero.
* null y undefined
* Utilice undefined. No utilice null.

## Supuestos generales

* Considere los objetos como Nodos, Símbolos, etc. como inmutables fuera del componente que los creó. No los modifique.
* Considere los arrays como inmutables por defecto después de su creación.

## Clases

*Por consistencia, no use clases en el pipeline del compilador principal. Utilice cierres de función en su lugar.
Banderas

## Comentarios
*Utilice comentarios de estilo JSDoc para funciones, interfaces, enums y clases.
Cadenas
*Utilice comillas dobles para las cadenas.
*Todas las cadenas visibles para el usuario deben ser localizadas (hacer una entrada en diagnosticMessages.json).
*Utilice un punto al final de la frase.
*Utilice artículos indefinidos para entidades indefinidas.
*Las entidades definidas deben ser nombradas (esto es para un nombre de variable, nombre de tipo, etc.).

# Style

*Rodea siempre los cuerpos de los bucles y las condicionales con llaves. Las declaraciones en la misma línea pueden omitir las llaves.
*Las llaves abiertas siempre van en la misma línea que lo que las requiere.
*Las construcciones con paréntesis no deben tener espacios en blanco alrededor.
*Un solo espacio sigue a las comas, los dos puntos y el punto y coma en esas construcciones.
*Utilice una sola declaración por cada declaración de variable
*else va en una línea separada de la llave de cierre.
