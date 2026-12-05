---
layout:     post
title:      "Crear app móvil con HTML5 (II)"
date:       2012-07-20 11:40
summary:    "En la primera parte vimos cómo crear las páginas de una webapp y navegar por ellas, gracias HTML5 y jQuery Mobile. En esta segunda vamos a terminar la webApp viendo cómo funciona el código JavaScript…"
categories: HTML5, JavaScript, Mobile
---

![HTML5](/images/old-blog/html5_logo.png)

#### Parte 2: JavaScript con jQuery Mobile, Google Maps, HTML5 Local Storage y HTML5 caché

[En la primera parte](/crear-app-movil-con-html5-i) vimos cómo crear las páginas de una webapp y navegar por ellas, gracias HTML5 y jQuery Mobile. En esta segunda vamos a terminar la webApp viendo cómo funciona el código JavaScript de geoMe, la webApp que estamos utilizando como modelo. Veremos lo elemental de JS con jQuery Mobile, HTML5 LocalStorage y HTML5 caché.

**JavaScript con jQuery Mobile**

El código JS de geoMe está en el archivo *main.js*. Es muy sencillo, pero vamos a pasar a analizarlo. Existen 3 objetos JS principales: geoMe, Google Map y Storage.

Este objeto es el encargado de gestionar la aplicación. Veamos será su definición:

```
var geoMe = $.mobile.geoMe
```

Lo que hacemos es sobreescribir el objeto principal de jQuery Mobile y generamos las propiedades y métodos que necesitamos. Si observáis el archivo, solo tenemos los 3 constructores de los objetos y una llamada al método *init* del objeto geoMe. Por ello, este método sera el punto de entrada de nuestra app. Básicamente, su cometido es esperar los eventos que lance el usuario y realizar las tareas oportunas.

Lo primero que vemos en el método es:

```
$(document).bind('pageinit')
```

en lugar del clásico:

```
$(document).ready()
```

Esto es así ya que *ready()* se ejecuta cuando se carga el DOM, es decir en la primera carga de la webApp. Y como hemos visto en la primera parte de este tutorial, nuestra aplicación tiene varias páginas dentro de un solo archivo html. Por ello, si utilizamos *ready()*, cuando naveguemos por nuestras páginas, no ejecutaríamos este código. Gracias a *bind(‘pageinit)* siempre que carguemos una página de jQuery Mobile, podremos ejecutar el código que deseemos sin bugs no esperados.

Otro elemento importante de la función main es:

```
$('#save').live('pageshow')
o
$('#see').live('pageshow')
```

Este código llamará a la función que le precede justo en el momento en el que se carga la página de guardar posición (id=”save”). Esto nos permite realizar un código mucho más interesante, por ejemplo, que intentar capturar cuando se hace click en el botón que nos lleva a dicha página, porque si se recarga la página, siempre se ejecutará el código.

No olvidemos que es una app en un móvil y que se puede cerrar en cualquier momento, por ejemplo, al recibir una llamada. Sería bastante frustrante para el usuario que al volver a la aplicación (la página de la webApp se recargaría) y encontrarse con una página en blanco.

**Google Maps**

El objeto googleMap tiene dos métodos principales que se encargan de guardar la posición del usuario (método savePositionMap) y de mostrar la posición guardada (método loadPositionMap). Además, ambos muestran la información en un mapa de Google, construyendo los mapas con la versión 3 de estos. Para que funcionen correctamente, en las cabeceras de index.html hay que llamar a:

**HTML5 Local Storage**

Y por último, el objeto Storage que se encarga de guardar la información de la posición del usuario en el Local Storage que nos ofrece HTML5. Es un espacio de 5mb como máximo en el navegador para guardar la información que queramos. Los métodos son simples y se puede entender fácilmente.

Una cosa a tener en cuenta: se guarda en el navegador, por lo que si el usuario cambia del móvil al ordenador, o de móvil, la información no será accesible. Puedes ver más información en este tutorial de [Paper Killed](http://paperkilledrock.com/2010/05/html5-localstorage-part-one/).

**HTML5 caché**

Una app no serviría de nada, si cuando accedemos a ella sin conexión a internet, no nos muestrara nada. Por las funcionalidades de geoMe, esta app no tiene sentido sin conexión a internet, pero eso no impide que no podamos utilizarla o dar un servicio adecuado.

HTML5 trae la posibilidad de cachear todo los elementos que necesitemos para el funcionamiento de nuestra aplicación. Para ello, dentro del archivo *cache.manifest* debemos poner todas las rutas de nuestros ficheros. Y después, al comienzo del archivo html, hay que decirle al navegador que en la primera carga, guarde todos los archivos en caché:

Todo archivo manifest debe tener al menos la siguiente línea:

```
CACHE MANIFEST
```

Detrás, vienen todas las rutas de los archivos que queremos cachear.

Si queremos que algún elemento sea llamado a través de la red, tendremos que ponerlo detrás de

```
NETWORK
```

En nuestro caso, la llamada a Google será obligatoria si queremos que funcionen los mapas.

Puedes encontrar más información sobre HTML5 caché en [HTML5 Rocks](http://www.html5rocks.com/en/features/offline).

Ya tenemos lista la webApp. En caso de que nos interesara que la webApp estuviera en Google Play o en la App Store, os recomiendo que uséis [PhoneGap](http://phonegap.com/). Desde su [documentación de inicio](http://docs.phonegap.com/en/1.7.0/guide_getting-started_index.md.html#Getting%20Started%20Guides) no tendréis demasiados problemas para conseguir ejecutar la webApp como si de una app nativa se tratara. Después del proceso de testeo de la app, llegará el momento de subirla a los markets.
