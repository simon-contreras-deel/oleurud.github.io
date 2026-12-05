---
layout:     post
title:      "Inicialización de modelos en Code Ingniter 2"
date:       2012-07-20 12:00
summary:    "Uno de los problemas que encuentro al usar Code Igniter 2, es la forma de utilizar los modelos. Como casi todo en Code Igniter, los modelos están optimizados para que la programación se realice lo…"
categories: PHP
---

![Codeigniter](/images/old-blog/Codeigniter_Wallpaper_by_benrivero1.jpg)

Uno de los problemas que encuentro al usar Code Igniter 2, es la forma de utilizar los modelos. Como casi todo en Code Igniter, los modelos están optimizados para que la programación se realice lo más rápido posible. Así, crear un modelo tiene básicamente el siguiente código:

```
class nombre_modelo extends CI_Model
{
	private $_id;

	public function __construct()
	{
		parent::__construct();
	}

	public function metodo()
	{
		//hago algo;
	}
}
```

Y cuando lo necesitas, lo instancias y usas así:

```
$this->load->model('nombre_modelo');
$this->nombre_modelo->metodo();
```

El problema que encuentro y que no llego a comprender, es por qué no puedo pasarle parámetros al construct en la función load del modelo. Es decir:

```
new Modelo($parametro1, $parametro2);
```

Una solución a este *error* (al menos yo no encuentro otra forma de llamarlo) de Code Igniter es modificar la base del Framework y darle esta funcionalidad al modelo CI\_Model. Y esto es un hardcodeo en toda regla…

La solución que utilizo es crear un método *initialize* que haga la labor definida para el método *construct*. Esto me sigue pareciendo algo cercano a lo absurdo, pero no se me ha ocurrido nada mejor, ni he encontrado nada mejor googleando. De esta manera, el modelo y su uso sería el siguiente:

```
class nombre_modelo extends CI_Model
{
	private $_id;

	public function __construct()
	{
		parent::__construct();
	}

	public function init($id)
	{
		$this->_id = $id;
	}

	public function metodo()
	{
		//hago algo;
	}
}
```

```
$this->load->model('nombre_modelo');
$this->nombre_modelo->init($id);
$this->nombre_modelo->metodo();
```

¿Alguien usa una solución mejor? Se que a algunos esto les parecerá una pequeñez, pero en ocasiones hago código erróneo por esta cuestión.

Y sobre todo, ya que Code Igniter es muy simple de usar, se recomienda a programadores nóveles, los cuales no utilizan los objetos adecuadamente por esta razón, con los problemas que esto acarrea.
