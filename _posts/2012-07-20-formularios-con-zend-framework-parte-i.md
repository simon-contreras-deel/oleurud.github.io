---
layout:     post
title:      "Formularios con Zend Framework (parte I)"
date:       2012-07-20 10:40
summary:    "Los formularios son una tarea repetitiva que todo desarrollador web ha tenido que hacer en un centenar de ocasiones, como mínimo. A pesar de ello, cuando comienzas a utilizar Zend Framework…"
categories: PHP, Zend Framework
---

Los formularios son una tarea repetitiva que todo desarrollador web ha tenido que hacer en un centenar de ocasiones, como mínimo. A pesar de ello, cuando comienzas a utilizar Zend Framework, Zend\_Form se convierte en una de las clases estrella.

Zend Form permite crear los formularios desde el propio PHP sin utilizar HTML, facilita las tareas de validación y devuelve los errores como si de AJAX se tratara. Además, esto nos evita las clásicos errores en la elaboración del HTML. En este primer tutorial, vamos a ver un ejemplo básico de su uso con la creación del clásico formulario de Login.

Dentro de nuestro Controller de Login o aquel que se encargue de dicha tarea, construiremos el método que cree del formulario con dos campos, el mail y el password:

```
private function _getForm()
{
	$form = new Zend_Form();
	$form->setAction('/check')
		->setMethod('post');
	//creamos los dos campos
	$mail = $form->createElement('text', 'email');
	$mail->addValidator('emailAddress')
		->setRequired(true)
		->setLabel('Email');

	$password = $form->createElement('password', 'pass');
	$password->addValidator('stringLength', false, array(4, 8))
		->setRequired(true)
		->setLabel('Password');

	// Agregar los elementos al formumario:
	$form->addElement($mail)
		->addElement($password)
		->addElement('submit', 'login', array('label' => 'Login'));

	return $form;
}
```

El primer paso es la llamada a Zend\_Form, el cual ya habremos cargado con anterioridad con un requiere o con la clase Zend\_Loader\_Autoloader.

A continuación definimos el *action* del formulario con *setAction* enviándolo a la URL que lo recibirá y el método con *setMethod* que puede ser POST o GET. Si quisiéramos podríamos añadir atributos al formulario con *setAttrib*, por ejemplo:

```
$form->setAttrib('id', 'login');
```

El siguiente paso es la creación de los dos campos. Vamos todos los pasos y posibilidades. El primero es la definición del tipo de campo con *createElement* que recibe como parámetros el tipo y el nombre del campo. Existen los siguientes tipos: *button, checkbox, hidden, image, password, radio, reset, select, submit, text* y *textarea*.

Después, añadimos un validador con *addValidator*. Estos son los tipos principales:  
- alnum: alfanumérico  
- alpha: solo letras  
- digits: solo números  
- stringLength: nos permite configurar la longitud mínima y/o máxima en caracteres. En el ejemplo el password debe contener entre 4 y 8 caracteres.

```
$password->addValidator('stringLength', false, array(4, 8));
```

- emailAddress: email  
- notEmpty: campo no vacío  
- regex: expresión regular. Por ejemplo:

```
$campo->addValidator('regex', false, array('/^[a-z]/'));
```

Como podéis ver en el ejemplo, para añadir un label hay que utilizar *setLabel*.

Otra posibilidad más son los filtros con *addFilter*. Si por ejemplo, queremos pasar todos los caracteres a minúsculas utilizaremos:

```
$campo->addFilter('StringtoLower');
```

Y la última posibilidad que os comento será *setOrder*, que como os imaginaréis sirve para ordenar los elementos como queramos. Por defecto se muestran en el orden en que se crean.

Bien, ya tenemos nuestro formulario creado, pero aun nos queda pasárselo a la vista. Para ello, dentro del método encargado de mostrar este formulario, tendremos que añadir la llamada a la creación del formulario y pasárselo a la vista. Por último, tendremos que hacer el *render* del contenido.

```
$this->view->form = $this->_getForm();
$this->render('form');
```

Tener en cuenta que el formulario será renderizado en el archivo *form.phtml*. Si quisiéramos mostrarlo dentro de otro archivo, por ejemplo el *index.phtml*:

```
$this->render('index');
```

Dentro del archivo form.phtml simplemente tendremos que hacer lo siguiente:

```
<h2>Introduce tus datos de acceso:</h2>
<?php echo $this->form ?>
```

En el [siguiente tutorial, veremos como realizar la validación del formulario](/formularios-con-zend-framework-parte-ii).
