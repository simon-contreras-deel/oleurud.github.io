---
layout:     post
title:      "Formularios con Zend Framework (parte II)"
date:       2012-07-20 10:50
summary:    "En la parte I del tutorial vimos como crear un formulario con Zend Framework, sus posibilidades generales y cómo pasarlo a la vista. En este segundo vamos a ver como realizar la validación y en el…"
categories: PHP, Zend Framework
---

En [la parte I del tutorial vimos como crear un formulario con Zend Framework](/formularios-con-zend-framework-parte-i), sus posibilidades generales y cómo pasarlo a la vista. En este segundo vamos a ver como realizar la validación y en el caso de que existan errores, cómo mostrarlos sin que el usuario tenga que reescribir la información correcta. Vamos allá.

Dentro de nuestro Controller de Login, crearemos nuestro método encargado de la validación y submit de la información. En nuestro formulario, el action se dirigía a *check* y por *POST* `$form->setAction(‘/check’)->setMethod(‘post’);` de modo que nuestro método se llamará *checkAction* y contrendrá lo siguiente:

```
public function checkAction()
{
//comprobamos si nos llega un POST
	if(!$this->getRequest()->isPost()){
		return $this->_forward('index');
	}
//guardamos el POST y los datos del formulario
	$formData = $this->_request->getPost();
	$form = $this->_getForm();

//realizamos la validacion en función de valores de addValidator del formulario
	if(!$form->isValid($formData)) {
		// validación errónea: Poblamos al formulario con los datos
		$form->populate($formData);
		$this->view->form = $form;

		return $this->render('form');
	}

	//recogemos los datos y continuamos con nuestras gestiones
	//$values = $form->getValues();
}
```

El código está mínimamente comentado para que se pueda ver qué hace cada bloque. Una vez que comprobamos que realmente nos está llegando un POST, lo primero es guardar los datos que nos llegan, así como los del formulario.

¿Para qué guardamos los datos del formulario? Para que Zend\_Form sepa que tipos de datos debería haber en el POST y los validadores que asignamos a cada uno. De este modo y según creamos el formulario, Zend\_Form sabrá que tiene que haber dos datos: el primero de tipo email y el segundo de tipo password con una longitud entre 4 y 8 caracteres.

Con estos datos, realizamos la validación:

```
$form->isValid($formData)
```

Si es correcta, pasaríamos a las siguientes gestiones. Pero lo que nos interesa ahora mismo es qué hacer si los datos no son correctos.

Zend\_Form nos proporciona el método *populate*, el cual se encarga de recoger el formulario completo, adjunta los datos que se introdujeron y muestra los errores de cada uno. Después solo tenemos que pasar de nuevo el formulario a la vista y el render correspondientes. Si en nuestro formulario introducimos los siguientes datos erróneos:

![zend_form](/images/old-blog/zend_form.png)

El resultado sería el siguiente:

![error_zend_form](/images/old-blog/error_zend_form1.png)Así de fácil. El resultado es francamente rápido y para el usuario la respuesta con los errores parecerá como si estuviera hecha con AJAX.

Una vez que lo datos fueran correctos, tendríamos que hacer todas gestiones que necesitáramos en función de nuestro cometido.
