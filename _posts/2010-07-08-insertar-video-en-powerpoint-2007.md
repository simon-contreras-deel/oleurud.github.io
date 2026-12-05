---
layout:     post
title:      "Insertar vídeo en PowerPoint 2007"
date:       2010-07-08 12:00
summary:    "Vamos a ver como insertar un video online (en este ejemplo de Youtube) o uno offline en una presentación de PowerPoint 2007. Debería ser simple, ¿verdad? Pues se puede convertir en un suplicio."
categories: Tecnología
---

Vamos a ver como insertar un video online (en este ejemplo de Youtube) o uno offline en una presentación de PowerPoint 2007. Debería ser simple, ¿verdad? Pues se puede convertir en un suplicio.

Después de mucho investigar y de probar muchos remedios “caseros”, he encontrado la forma correcta de hacerlo. Antes de nada, hay que tener en cuenta una serie de consideraciones:

1. ONLINE:  
   - Algunos videos de Youtube no permiten ser embebidos (insertados en otro sitio externo a Youtube). Así que, comprueba esta opción antes del momento de la presentación o todo esto no te servirá para nada- Evidentemente, tendrás que disponer de conexión a internet. Solo lo embebemos, no hacemos milagros.
2. OFFLINE: debes saber que PowerPoint trabaja con los siguientes formatos de vídeo: asf, avi, mpeg y wmv. Yo recomiendo usar la última opción, puesto que el resto da problemas o más trabajo, como queramos verlo.

A partir de aquí, con todo clarito, comenzamos:

1. Clicamos en el **botón de Office** (1) y después en **Opciones de Powerpoint** (2)
2. En la ventana que nos aparece (estaremos dentro de la pestaña “Más frecuentes” por defecto), marcamos la casilla “**Mostar ficha programador en la cinta de opciones**”
3. Nos aparece una nueva pestana en nuestro PowerPoint, llamada “**Programador**” (1). Entramos en ella y pinchamos en el botón “**más controles**” (2).
4. En la ventana que nos aparece, en función de si queremos poner un video de Youtube o uno que tengamos en nuestro ordenador seleccionamos un reproductor u otro:

   1. **YOUTUBE: Shockwave Flash Object**
   2. **OFFLINE: Windows Media Player**
5. Ya tenemos nuestro reproductor, para terminar, hay que indicarle cual es el archivo que tiene que reproducir:

   1. YOUTUBE: si la dirección es por ejemplo: **http://www.youtube.com/watch?v=lFZ0z5Fm-Ng,** debemos dejarla de la siguiente manera:**http://www.youtube.com/v/lFZ0z5Fm-Ng.** Es decir, quitamos “watch?”. En ocasiones la dirección de los vídeos tienen elementos como:**&feature=player\_embedded** después. Esto debe ser eliminado también.Pinchamos con el botón derecho encima del reproductor y nos aparece una ventanita. En la opción **EmbebedMovie** la ponemos en **True** y en la opción **movie** añadimos la **dirección URL modificada**:
   2. OFFLINE: Pinchamos con el botón derecho encima del reproductor y nos aparece una ventanita nueva donde debemos ponerle la dirección de nuestro vídeo en la opción **URL** (1). Además, ahí podemos cambiar unos cuantos parámetros más de nuestro reproductor.  
      Simplemente hay que darle la ruta desde el archivo Powerpoint hasta el video. Es decir, si nuestro video (que se llama *video.wmv*) lo tenemos en la misma carpeta que el powerpoint, simplemente debemos poner el nombre. Si está dentro de una carpeta debemos poner: *nombreCarpeta/video.wmv*
