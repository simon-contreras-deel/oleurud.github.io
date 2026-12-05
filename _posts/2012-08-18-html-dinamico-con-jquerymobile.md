---
layout:     post
title:      "HTML dinámico con jQueryMobile"
date:       2012-08-18 12:00
summary:    "Un poco de historia (si quieres)"
categories: JavaScript, Mobile
---

![listado dinamico](/images/old-blog/listado-dinamico.png)

**Un poco de historia (si quieres)**

jQuery Mobile tiene 5 temas que nos ayudan en gran medida a la hora de desarrollar nuestras aplicaciones, los utilicemos de serie o con nuestras propias modificaciones. Cada uno de los temas tiene un diseño predefinido para páginas, toolbars, botones, formularios, listados, … Además, estos temas aprovechan en gran medida las ventajas de CSS3, como el uso de gradientes de color para los backgrounds, el listado de iconos (quizás un poco corto), … que nos reduce la carga de imágenes y las peticiones al servidor.

Para poder utilizar estos temas, hay que añadir atributos al elemento html que especifiquen qué queremos utilizar. El más básico es:

```
<div data-theme="a">
```

Este uso de atributos hace que una vez cargado el DOM, **si añadimos o modificamos dinámicamente algún elemento** que los utilice, **no se verán reflejados** los cambios en nuestro navegador.

Existen múltiples formas de solucionarlo, si bien, jQuery Mobile ya nos da la herramienta adecuada para ello… bueno, una para cada caso. Vemos un ejemplo con un listado.

**Veamos la solución con un ejemplo**

Supongamos que queremos realizar el listado de la imagen de la cabecera del post. El código que lo genera es el siguiente:

```
<ul id="listado" data-role="listview">
<li data-role="list-divider">Listado dinámico</li>
<li>Elemento 1</li>
<li>Elemento 2</li>
<li>Elemento 3</li>
</ul>
```

Si lo generáramos dinámicamente tendríamos un listado sin ningún estilo por las razones que os comentaba antes. La solución es refrescar el listado para que se recojan los cambios:

```
$('#listado').append('<li>Elemento 1</li><li>...);
$('#listado').listview('refresh');
```

En el caso de que ni siquiera tengamos el inicializado el listado antes de añadirle los elementos, es decir:

```
<ul id="listado" data-role="listview"></ul>
```

Tendríamos que anteponer una sentencia más a nuestro código para realizar la inicialización del listado:

```
$('#listado').listview();
$('#listado').append('<ul ...><li></li>...</ul>');
$('#listado').listview('refresh');
```

Os dejo la solución para algunos elementos más:

**Checkbox:**

```
$("input[type='checkbox']").prop("checked",true).checkboxradio("refresh");
```

**Radio:**

```
$("input[type='radio']").prop("checked",true).checkboxradio("refresh");
```

**Select:**

```
var myselect = $("#selectfoo");
myselect[0].selectedIndex = 3;
myselect.selectmenu("refresh");
```

**Slide:**

```
$("input[type='range']").val(60).slider("refresh");
```

**Listado:**

```
$('#listado').listview('refresh');
```
