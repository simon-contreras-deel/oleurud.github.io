---
layout:     post
title:      "Recordatorio: truncar textos con CSS"
date:       2014-02-10 12:00
summary:    "Esta es la típica cuestión que tengo que mirar en Google una y otra vez porque soy incapaz de memorizarla, así que la escribo aquí a ver si por fin se me queda grabado…"
categories: CSS3
---

Esta es la típica cuestión que tengo que mirar en Google una y otra vez porque soy incapaz de memorizarla, así que la escribo aquí a ver si por fin se me queda grabado…

En muchas situaciones, por ejemplo cuando desarrollamos para diferentes dispositivos, suele haber problemas con las longitudes de los textos. Este es el truquito para que aparezcan los puntos suspensivos:

```
 {white-space: nowrap; text-overflow: ellipsis; overflow: hidden;}
```
