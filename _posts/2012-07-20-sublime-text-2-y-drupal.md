---
layout:     post
title:      "Sublime Text 2 y Drupal"
date:       2012-07-20 10:30
summary:    "Desde hacía un tiempo, estaba cansado del gran gasto de recursos que necesita Eclipse para funcionar y los problemas que ello me conllevaba a la hora de desarrollar, sobre todo la lentitud en las…"
categories: Drupal, PHP
---

Desde hacía un tiempo, estaba cansado del gran gasto de recursos que necesita Eclipse para funcionar y los problemas que ello me conllevaba a la hora de desarrollar, sobre todo la lentitud en las tareas más insignificantes. De este modo conocí [Sublime Text 2](http://www.sublimetext.com/2) que desde un principio enamora, principalmente por todo lo contrario: simplicidad, rapidez y un gran diseño. Si tienes los mismos problemas, no lo dudes, la adaptación es muy rápida.

![sublime-text2](/images/old-blog/sublime-text2-300x156.png)

Sublime Text 2 ya trae por defecto el control de sintaxis de una cantidad impresionante de lenguajes: prácticamente cualquiera actual está incluido. Además, opciones como el gestor de Snippets, los plugins, la velocidad del buscador o la configuración, lo hacen realmente funcional. Si quieres leer todas sus bondades, pásate por su web, lo terminarás usando.

Si trabajas con un Framework existen configuraciones para adaptarlo totalmente con tu trabajo diario. Vamos a ver la configuración básica para Drupal.

Lo primero sería configurar la sintaxis de nuestro código para adaptarlo al de Drupal. Para ello hay que cambiar las siguientes campos del archivo de configuración (Preferences -\> File Settings – Default):

```
"rulers": [80],
"tab_size": 2,
"translate_tabs_to_spaces": true,
"use_tab_stops": true,
"trim_automatic_white_space": true,
"trim_trailing_white_space_on_save": true,
"ensure_newline_at_eof_on_save": true,
"fallback_encoding": "UTF-8",
"default_line_ending": "unix",
"shift_tab_unindent": true,
```

Y el siguiente paso sería obtener el autocompletado de las funciones de Drupal. Una vez configurado y como es de esperar, al comenzar a escribir una función podremos presionar las teclas control + espacio y nos parecerá un cuadro con las funciones disponibles.

[Drupal6.sublime-completions](http://blog.simonmartin.eu/wp-content/uploads/2011/12/Drupal6.sublime-completions.zip)

Descarga el archivo anterior y ponlo en tu carpeta de usuario de Sublime Text, que para Ubuntu estará en la siguiente ruta:

```
~/.config/sublime-text-2/Packages/User/
```

Este archivo lo ha realizado [Tanc y lo publicó en su web](http://tanc.me/blog/2011/drupal-autocomplete-file-sublime-text-2). El paso siguiente será buscar algo similar para Zend Framework y para Drupal 7 😉
