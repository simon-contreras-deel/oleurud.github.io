---
layout:     post
title:      "Gmail ha decidido bloquear mis mails…"
date:       2013-08-01 12:00
summary:    "Por problemas con spam de una de las web que tengo en mi servidor, mi servidor ha terminado viéndose señalado por Google como un spamer, lo que ha llevado a que ninguno de las webs del servidor podía…"
categories: Otros
---

Por problemas con spam de una de las web que tengo en mi servidor, mi servidor ha terminado viéndose señalado por Google como un spamer, lo que ha llevado a que ninguno de las webs del servidor podía enviar un mail a Gmail. Y eso que muchos cuentan con los certificados [DKIM](http://es.wikipedia.org/wiki/DomainKeys_Identified_Mail) y [SPF](http://es.wikipedia.org/wiki/Sender_Policy_Framework).

Consultando los logs, el error tenía una pinta como la siguiente:

> Aug 1 13:47:32 XXX postfix/smtp\[6473\]: XXXX: **to=XXX@gmail.com**, relay=gmail-smtp-in.l.google.com\[173.194.67.26\]:25, delay=1.1, delays=0.4/0.11/0.16/0.42, dsn=5.7.1, **status=bounced (host gmail-smtp-in.l.google.com\[173.194.67.26\] said: 550-5.7.1 \[XXX.XXX.XXX.XXX\] Our system has detected that this message is 550-5.7.1 likely unsolicited mail.** To reduce the amount of spam sent to Gmail, 550-5.7.1 this message has been blocked. Please visit 550-5.7.1 http://support.google.com/mail/bin/answer.py?hl=en&answer=188131 for 550 5.7.1 more information. a19si1537658wiw.32 – gsmtp (in reply to end of DATA command))

Después de visitar la web de Google que indica el error y de googlear todo lo que se me ha ocurrido, no he sacado nada en claro, salvo un recordatorio de lo que son los [DKIM](http://es.wikipedia.org/wiki/DomainKeys_Identified_Mail) y [SPF](http://es.wikipedia.org/wiki/Sender_Policy_Framework). Así que después de asegurarme de que en mi servidor no se genera SPAM y sabiendo que de los DKIM no hay mucho que se pueda sacar (son las firmas que son), me he planteado revisar los SPF a los que personalmente nunca les había dedicado más tiempo del que se tarda en copiar en los DNS lo que te recomienda Google Apps o Outlook para dominios.

Resulta que tanto Google Apps como Outlook para dominios, te dan un SPF como los siguientes:

Google Apps: v=spf1 include:\_spf.google.com ~all

Outlook para dominios: v=spf1 include:hotmail.com ~all

Esto significa básicamente que son SPF de versión 1, que valide los mails que vienen de google.com o hotmail.com y que rechace los demás. Esto ha sido lo que me ha llamado la atención. Así que he pensado: “bueno, si pudiera añadir la IP de mi servidor, solucionado”. Y así ha sido. [Tras pasar por una herramienta onine para estos menesteres](http://www.spfwizard.net/), he visto que solo tenía que añadir una simple “a” a los SPF que ya tenía:

Google Apps: v=spf1 **a** include:\_spf.google.com ~all

Outlook para dominios: v=spf1 **a** include:hotmail.com ~all

Lo que significa esa letra, es que también se valide la IP que marca el registro A de los DNS, es decir, la IP de mi servidor.
