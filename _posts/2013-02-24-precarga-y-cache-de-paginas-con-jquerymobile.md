---
layout:     post
title:      "Precarga y caché de páginas con jQueryMobile"
date:       2013-02-24 12:00
summary:    "En general, cuando utilizamos jQueryMobile es conveniente no sobrecargar los archivos HTML con gran cantidad de páginas para hacer el DOM más liviano y por lo tanto, mejorar el rendimiento."
categories: HTML5, JavaScript, Mobile
---

![Regreso al futuo](/images/old-blog/list_640px.jpg)

En general, cuando utilizamos jQueryMobile es conveniente no sobrecargar los archivos HTML con gran cantidad de páginas para hacer el DOM más liviano y por lo tanto, mejorar el rendimiento.

Esto no significa que no puedas poner algunas en un solo archivo, a lo que me refiero es que si tu app tiene 50 páginas, no es recomendable ponerlo todo en un solo HTML. No solo por la carga excesiva a la que vas a someter al teléfono o tablet con la merma de rendimiento que lleva asociado, sino también por una cuestión de limpieza y mantenimiento del código.

#### Precarga

Si ya actúas de esta manera, ahora el siguiente paso es aprovechar la funcionalidad de precarga de páginas jQueryMobile. Para ello, simplemente tienes que utilizar el atributo **data-prefetch** en tus enlaces:

```
<a href="precarga.html" data-prefetch>Precarga está página</a>
```

Con este método, lo que haces es precargar todos los elementos del archivo *precarga.html* cuando termine de cargarse el archivo actual, por lo que por un lado no ralentiza la página actual y por otro mejora el rendimiento al visitar la siguiente página.

Ni que decir tiene, que esto no tiene sentido entre las propias páginas de un mismo archivo HTML, puesto que ya están cargadas en el DOM.

#### Caché

El siguiente paso, es utilizar el caché de jQueryMobile. Las páginas que ya has visitado, se pueden guardar en caché mediante el atributo **data-dom-cache=”true”** De esta manera, cuando vuelvas a visitarlas se cargarán instantáneamente. Su uso es simple:

```
<div data-role="page" id="cacheame" data-dom-cache="true">
```

Ojo con el uso excesivo de esto, ya que si cacheamos las 50 páginas de nuestra app, volveremos a tener el problema del que hablaba al principio y en vez de mejorar el rendimiento de nuestra app, lo empeoraremos.

Esto son solo dos formas de mejorar el rendimiento de nuestras apps que nos ofrece jQueryMobile, pero realmente, el sentido común es la mejor forma 😉
