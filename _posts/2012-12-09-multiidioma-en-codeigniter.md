---
layout:     post
title:      "Multiidioma en Codeigniter"
date:       2012-12-09 12:00
summary:    "CodeIgniter no trae por defecto un buen soporte para multiidioma y si quieres añadirlo recomiendan utilizar el paquete de internacionalización i18n. Pero este paquete no es de mi agrado, por dos…"
categories: PHP
---

![i18n](/images/old-blog/i18n.png)

![i18n](/images/old-blog/i18n.png)

CodeIgniter no trae por defecto un buen soporte para multiidioma y si quieres añadirlo recomiendan utilizar el [paquete de internacionalización i18n](https://github.com/EllisLab/CodeIgniter/wiki/CodeIgniter-2.1-internationalization-i18n). Pero este paquete no es de mi agrado, por dos razones.

La primera es que te fuerzan a cambiar tus url al tipo:

- http://tuproyecto/es/…
- http://tuproyecto/en/…

Y por supuesto, esta solución tiene que hacer uso del archivo routes, que modifica las rutas de los controladores, lo que para mi es una verdadera fuente de problemas.

Como googleando no he encontrado nada nuevo, he tenido que crear un pequeño y simple sistema para poder poner la funcionalidad de [multiidioma en CodeIgniter que podéis descargar de GitHub](https://github.com/oleurud/Codeigniter_Multi-language_Package).

La idea ha sido añadir un poco de funcionalidad a la clase Lang.php creando una extensión que añada un método que borre los textos que ya se han cargado y otro que recargue los textos de un nuevo idioma.

Básicamente, el proceso es el siguiente:

- el usuario elige el idioma y se guarda en sesión
- la librería multiidioma lee esta variable de sesión y le dice a la extensión que recargue los textos del idioma elegido

## Instrucciones:

1- Copia los archivos en su respectivas carpetas de tu proyecto (/application/)  
2- En el archivo de configuración autoload (/application/config/autoload.php):

- Añade la librería multilanguage: $autoload\['libraries'\] = array(‘multilanguage’);
- Añade los archivos de idiomas: $autoload\['language'\] = array(‘app’);

3- Prueba: [http://tuporoyecto.com/test](http://tuporoyecto.com/test)

Y listo, ya lo tienes funcionando.
