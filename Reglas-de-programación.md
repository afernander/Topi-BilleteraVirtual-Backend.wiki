# Nest.js / typescript

#Names
* Utilice PascalCase para los nombres de los tipos.
* Utilice PascalCase para los valores de enum.
* Utilice camelCase para los nombres de las funciones.
* Utilice camelCase para los nombres de propiedades y variables locales.
* No utilice _ como prefijo para las propiedades privadas.
* Utilice palabras enteras en los nombres cuando sea posible.

#Components

* 1 archivo por componente lógico (por ejemplo, analizador, escáner, emisor, verificador).
* No añada nuevos archivos :)
* No exporte tipos/funciones a menos que necesite compartirlos entre varios componentes.
* No introduzca nuevos tipos/valores en el espacio de nombres global.
* Los tipos compartidos deben ser definidos en types.ts.
* Dentro de un archivo, las definiciones de tipos deben ir primero.
* null y undefined
* Utilice undefined. No utilice null.

##Supuestos generales

* Considere los objetos como Nodos, Símbolos, etc. como inmutables fuera del componente que los creó. No los modifique.
* Considere los arrays como inmutables por defecto después de su creación.

##Clases

*Por consistencia, no use clases en el pipeline del compilador principal. Utilice cierres de función en su lugar.
Banderas

##Comentarios
*Utilice comentarios de estilo JSDoc para funciones, interfaces, enums y clases.
Cadenas
*Utilice comillas dobles para las cadenas.
*Todas las cadenas visibles para el usuario deben ser localizadas (hacer una entrada en diagnosticMessages.json).
*Utilice un punto al final de la frase.
*Utilice artículos indefinidos para entidades indefinidas.
*Las entidades definidas deben ser nombradas (esto es para un nombre de variable, nombre de tipo, etc.).

#Style

*Rodea siempre los cuerpos de los bucles y las condicionales con llaves. Las declaraciones en la misma línea pueden omitir las llaves.
*Las llaves abiertas siempre van en la misma línea que lo que las requiere.
*Las construcciones con paréntesis no deben tener espacios en blanco alrededor.
*Un solo espacio sigue a las comas, los dos puntos y el punto y coma en esas construcciones.
*Utilice una sola declaración por cada declaración de variable
*else va en una línea separada de la llave de cierre.

#React

