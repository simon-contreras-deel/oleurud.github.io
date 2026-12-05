---
layout:     post
title:      "El selector nth-child"
date:       2012-07-20 11:00
summary:    "Al maquetar cualquier proyecto, tenemos que lidiar en varias ocasiones con un listado de elementos como el de la imagen siguiente, es decir, muchos elemento cogiendo el ancho completo de la capa en…"
categories: CSS3, HTML5
---

![CSS3](/images/old-blog/css3.jpg)

Al maquetar cualquier proyecto, tenemos que lidiar en varias ocasiones con un listado de elementos como el de la imagen siguiente, es decir, muchos elemento cogiendo el ancho completo de la capa en la que trabajamos con un margen separando cada uno de los elementos.

![listado](/images/old-blog/listado.png)

Si le asignamos a cada elemento un margen para separarlos, siempre tendremos un espacio indeseable al final de cada fila. Para estas ocasiones, se suele utilizar el truco de ponerle un clase “last” a cada uno de los últimos elementos de cada fila en el HTML y ponerle un margen cero a ese elemento en la hoja de estilos:

```
elemento {margin-right:10px;}
elemento.last {margin-right:0;}
```

Si el contenido es estático no tendremos ningún problema, pero para el caso de que sea dinámico, tendremos que forzar el “truco” y el resultado del código no será tan limpio. Pero gracias a CSS2 y CSS3, ya no existe este problema y podemos usar el selector:

```
nth-child()
```

Así, para el caso de la imagen, en el que cada 3 elementos el margen tiene que ser cero, nos podemos olvidar del HTML y procederemos de la siguiente manera:

```
elemento {margin-right:10px;}
elemento:nth-child(3n) {margin-right:0;}
```

Como veis, simplemente le indicamos que seleccione cada 3 elementos (3n).

Otro ejemplo clásico de este selector se produce cuando queremos darle claridad a un listado de elementos de texto:

![listado2](/images/old-blog/listado2.png)  
En este caso, el css necesario sería al siguiente:

```
li:nth-child(even) {background: #eee;}
li:nth-child(odd) {background: #fff;}
```

Así, a cada elemento impar le asignamos un background gris y a cada par uno blanco. Y si quisiéramos, por ejemplo, asignarle un color al texto de cada uno de los elementos:

```
li:nth-child(1) {color: black;}
li:nth-child(2) {color: Blue;}
li:nth-child(3) {color: red;}
li:nth-child(4) {color: yellow;}
```
