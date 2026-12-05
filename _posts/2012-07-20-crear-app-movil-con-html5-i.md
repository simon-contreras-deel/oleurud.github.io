---
layout:     post
title:      "Crear app móvil con HTML5 (I)"
date:       2012-07-20 11:30
summary:    "Para su desarrollo me he basado en Jquery Mobile, probablemente el framework HTML5 para dispositivos móviles más conocido, aunque seguramente, no el mejor. No entraremos a fondo en él, para eso ya…"
categories: HTML5, JavaScript, Mobile
---

![jQuery Mobile](/images/old-blog/jquery-mobile.png)

#### Parte 1: HTML de una webApp con jQuery Mobile

Para su desarrollo me he basado en [Jquery Mobile](http://jquerymobile.com/), probablemente el framework HTML5 para dispositivos móviles más conocido, aunque seguramente, no el mejor. No entraremos a fondo en él, para eso ya está [su documentación](http://jquerymobile.com/demos/1.1.0/), pero veremos algunos elementos básicos.

Comenzaremos viendo cómo definir páginas. En el archivo *index.html* podemos encontrar el siguiente código que define la home de la aplicación:

```
<div id="home" data-role="page" data-theme="a">
<div data-role="header">
<h1>geoMe</h1>
</div>
<div data-role="content">
<h3 class="c">Save a place easily</h3>
<p><a id="savePosition" href="#save" data-role="button" data-transition="slide" data-icon="check" data-theme="b">Save place</a> <a id="seePosition" href="#see" data-role="button" data-transition="flip" data-icon="search" data-theme="b">Load saved place</a> <a href="#about" data-role="button" data-transition="slideup" data-icon="info">About</a></p></div>
</div>
```

La propiedad data-role nos permite asignarle el tipo al elemento div que la contiene. Como veis en la primera línea se define la página con:

```
data-role="page"
```

Y dentro de la página hay otros dos bloques div con la propiedad data-role cuyas finalidades son crear los bloques cabecera y contenido:

```
data-role="header" y data-role="content"
```

También existe un tercer valor que no utilizo, “footer” para crear el bloque pie de página.

En el archivo *index.html* podemos observar como la aplicación tiene 4 páginas básicas y todas dentro del mismo archivo: la home, la página de guardar posición, la página de mostrar la posición guardada y una página informativa.

Otro elemento importante son los que nos permiten pasar de una página a otra. Veamos por ejemplo cómo la aplicación pasa de la home a la página que permite guardar una posición:

```
<a id="savePosition" href="#save" data-role="button" data-transition="slide" data-icon="check" data-theme="b">Save place</a>
```

En el atributo href apunta al id de la página de guardar posición y es el que permite pasar de una página a otra. Otro atributo importante es *data-transition* que permite realizar efectos en transiciones entre páginas: slide, flip, turn, …

jQuery Mobile dispone de histórico y gracias ello, en la página de destino, podemos poner un botón que nos permite regresar a la home y además, con el mismo efecto en la transición gracias a *data-rel = “back”*:

```
<a href="#home" data-icon="home" data-iconpos="notext" data-rel="back">Home</a>
```

Con esto, ya hemos visto unas pinceladas muy básicas de como crear páginas y navegar por ellas con jQuery Mobile. Ahora os toca a vosotros [trastear con la documentación](http://jquerymobile.com/demos/1.1.0/) para aprender más 😉

En el próximo tutorial nos centraremos en el [código JavaScript con jQuery Mobile, Google Maps API, HTML5 Local Storage y HTML5 caché](/crear-app-movil-con-html5-ii).
