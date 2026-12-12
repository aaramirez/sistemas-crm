---
titulo: "Los canales: web, redes sociales, correo, WhatsApp, SMS, push y teléfono"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 12 de 21"
url: https://aaramirez.github.io/sistemas-crm/12-los-canales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los canales: web, redes sociales, correo, WhatsApp, SMS, push y teléfono

*Un mismo cliente puede llegar por un anuncio, escribir por WhatsApp, recibir un correo y contestar una llamada. Cada puerta tiene su costo, sus reglas y su manera de entrar al CRM. Este capítulo recorre cada canal, qué permite y qué prohíbe, y por qué el CRM es el que debe recordar cuál usa y prefiere cada cliente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/12-los-canales.html.

El [capítulo anterior](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html) armó los grupos de clientes: quién recibe qué. Este responde la otra mitad: **por dónde**. Un segmento sin canal es una lista que nadie recibe, y un canal sin segmento es ruido.

Carmen Díaz entró a Fibra Ejemplo por un anuncio de Facebook: hizo clic, llegó a la web, dejó su correo en un formulario y recibió un correo de confirmación. El 20 de noviembre de 2025 llamó a Contacto Uno para preguntar por la fecha de instalación, el 3 de diciembre volvió por un anuncio de búsqueda de Google y compró por la web y, ya clienta, recibe un mensaje de texto (**SMS**, *Short Message Service*, servicio de mensajes cortos) con el código para entrar a su cuenta. Fueron cinco puertas para una persona, y en cada una ocurrió algo distinto: en una había un anuncio pagado, en otra un correo que los servidores revisaron antes de entregarlo, en otra una llamada con su propio registro. Si el CRM no guardara ese camino en una sola ficha, cada puerta habría tratado a Carmen como a una desconocida.

## La analogía de las puertas de una casa

> **Imagínalo así.** Una casa tiene varias puertas. La principal es para las visitas que se anuncian: toca el timbre, espera, entra. La de servicio es para el repartidor: rápida, sin ceremonia. El portón del garaje se abre solo para quien tiene el control remoto. Y el teléfono fijo suena cuando alguien no quiere esperar. Todas llegan a la misma sala, pero cada visita espera un trato distinto en cada puerta: nadie quiere que el repartidor entre por el garaje, ni que la visita formal toque la ventana. Un canal es una puerta: tiene su permiso, su costo y su regla de tiempo. El CRM es la persona que vive en la casa y recuerda por cuál puerta prefiere entrar cada visita.

La analogía pide una precaución: la puerta no es la persona. Una cliente puede preferir WhatsApp para recordatorios y correo para facturas. El CRM guarda esa preferencia por cliente y por tipo de mensaje, no una sola vez para toda la empresa.

*Diagrama: **Las puertas del CRM.** Al centro, el CRM con la ficha de Carmen. A la izquierda, los canales por los que el cliente llega o contesta: la web (formularios, chat y anuncios de búsqueda), las redes sociales (formularios de prospectos y mensajes), el teléfono (llamada). A la derecha, los canales por los que la empresa escribe: correo, WhatsApp, SMS, notificación push. Cada flecha lleva un rótulo con la regla más importante de ese canal: la web, la cookie y el consentimiento; las redes, el formulario nativo y la audiencia; el correo, SPF, DKIM y DMARC; WhatsApp, plantilla y ventana de 24 horas; el SMS, el remitente; el push, el permiso del teléfono; la llamada, la lista de exclusión.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-diagrama-1))

## La web y la búsqueda

El sitio web de Fibra Ejemplo es la puerta que nunca cierra. Entra por tres vías al CRM.

- **El formulario.** «¿Llega la fibra a mi casa?» pide una dirección y un contacto. Es la entrada con más intención: quien llena un formulario quiere algo. El formulario crea o actualiza un contacto, una oportunidad y, si se marcó la casilla, un consentimiento, como se vio en los capítulos [02](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) y [03](https://aaramirez.github.io/sistemas-crm/03-prospectos.html).
- **La página de aterrizaje** (*landing page*). Es una página hecha para una campaña, con un solo mensaje y un solo botón. Lleva en la dirección las marcas de campaña que el [capítulo 15](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html) explica, las **UTM** (*Urchin Tracking Module*, módulo de seguimiento Urchin: parámetros como `utm_source` en la dirección), que el CRM guarda con el prospecto para saber de qué anuncio vino.
- **El chat.** Un chat en la web, atendido por una persona o por un asistente, es un canal más: cada conversación queda como una actividad en la [línea de tiempo](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html).

Los **anuncios de búsqueda** (*search ads*) son el caso en que la puerta se anuncia en el buscador: alguien escribe «internet por fibra Las Acacias» y aparece un anuncio de Fibra Ejemplo. Se paga por clic, y el clic lleva a una página de aterrizaje. Google Ads es el ejemplo público más conocido; lo que el CRM necesita de él es solo el identificador del clic y la campaña, para atribuir la venta. La medición completa está en el capítulo del [píxel](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html) y en el de [atribución](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html).

## Redes sociales

Las redes sociales son dos canales en uno.

**Orgánico.** La página de Fibra Ejemplo publica, responde mensajes y comentarios. No cuesta pagar por alcance, cuesta tiempo de una persona. Un mensaje directo por Messenger o Instagram es una conversación que debe entrar a la ficha igual que un WhatsApp.

**Pagado.** Se paga por mostrar un anuncio a una audiencia. Cada plataforma (Facebook e Instagram, que son de Meta; TikTok; LinkedIn; X) tiene su sistema de anuncios, y lo que le interesa al CRM de cada una son dos puntos de contacto:

1. **Formularios nativos de prospectos** (*lead forms*). El usuario no sale de la red: toca el anuncio y se abre un formulario ya relleno con los datos de su perfil. Es la vía que menos fricción tiene, y por eso llega más gente, con datos menos pensados.
2. **Audiencias armadas desde el CRM.** El CRM puede exportar una lista (un segmento) a la plataforma para mostrarle un anuncio solo a ellos, o para excluirlos: no tiene sentido pagar un anuncio de «contrata» a quien ya es cliente. Las plataformas piden que esa lista se haga con un permiso específico (el de **audiencias** de `datos/consentimientos.csv`) y la comparan con sus usuarios usando un resumen irreversible (*hash*) de cada correo o teléfono, que no se puede deshacer pero sí comparar. El [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) explica la regla y el [18](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html), cómo se arma una audiencia parecida.

Con Meta, el camino de un formulario de prospectos al CRM, por ejemplo el de una vecina de Los Robles que responde al anuncio de la campaña `robles-preventa-2026-10`, es así, según su documentación (consultada el 11 de diciembre de 2026): cuando alguien llena el formulario, Meta envía a la dirección que definas un aviso (*webhook*) de tipo `leadgen` con el identificador del prospecto, la página, el formulario y el anuncio; después tu aplicación pide el detalle del prospecto a la Graph API (la **API**, *Application Programming Interface*, interfaz de programación de aplicaciones, de Meta) y recibe `field_data`, una lista con el nombre de cada pregunta y su valor. Meta avisa que el aviso puede demorar unos minutos, y exige permisos específicos como `leads_retrieval`. También existe una descarga en **CSV** (*Comma-Separated Values*, valores separados por comas: una tabla en un archivo de texto) por rango de fechas, que sirve en un apuro y es lo contrario de lo que se quiere: el prospecto espera a que alguien baje un archivo.

*Diagrama: **Del anuncio al CRM.** Cinco participantes: una vecina de Los Robles, el anuncio de Meta de la campaña `robles-preventa-2026-10`, el formulario, la aplicación de integración y el CRM. Uno: la vecina toca el anuncio. Dos: el formulario se abre ya relleno con sus datos de perfil. Tres: ella lo envía. Cuatro: Meta avisa por el webhook `leadgen` con el identificador del prospecto, en unos minutos. Cinco: la aplicación pide el detalle a la Graph API y recibe nombre, correo, teléfono y las preguntas propias. Seis: la aplicación busca un contacto repetido, normaliza los datos y crea el contacto y la oportunidad en el CRM. Siete: el CRM le escribe a la vecina, con su permiso. A un lado, lo que se puede perder en el camino: un campo sin mapear, el permiso que no se registra, la dirección como texto libre.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-diagrama-2))

> **Laboratorio interactivo: Del anuncio al CRM**
>
> Un formulario de prospectos de una red social llena sus campos. Elige a qué campo del CRM va cada uno, decide si normalizas y si buscas repetidos, y mira qué llega, qué se pierde y cuánto tarda. Prueba la descarga manual del CSV contra el webhook.
>
> Un formulario de prospectos de Meta (Facebook e Instagram) entrega cada respuesta como `field_data`: nombre de la pregunta y valor. Por el webhook `leadgen` llega un aviso con el `leadgen_id` y la app pide el detalle a la Graph API (documentación de Meta consultada el 11 de diciembre de 2026; los avisos pueden demorar «unos minutos»). Los tiempos de la descarga manual son un supuesto del laboratorio. El formulario es el de la campaña de Meta `robles-preventa-2026-10`: una vecina de Los Robles (un nombre inventado, no un personaje del curso) lo llenó con sus datos pegados del perfil, sin tilde y con mayúscula en el correo, el mismo problema de datos que tuvo Carmen en el [capítulo 02](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-lab-2

## Correo electrónico

El correo es el canal más barato por mensaje y el que más reglas técnicas tiene, porque es el más abusado. Para que un correo llegue a la bandeja de entrada y no al spam, el dominio de la empresa debe demostrar que quien envía tiene permiso de hacerlo.

**Dominio propio.** Fibra Ejemplo envía desde `ejemplo.com`, no desde una cuenta gratuita. Quien envía desde un dominio compartido hereda la mala fama de los demás.

**Autenticación: SPF, DKIM y DMARC.** Son tres comprobaciones que el servidor receptor hace sobre el dominio, y las tres se publican en el **DNS** (*Domain Name System*, sistema de nombres de dominio: la «agenda» de internet que traduce nombres en direcciones y datos):

- **SPF** (*Sender Policy Framework*, marco de política del remitente; **RFC** 7208, de *Request for Comments*, solicitud de comentarios: los documentos con que se definen los estándares de internet): una lista de los servidores a los que el dominio autoriza a enviar en su nombre. El receptor mira si el servidor que le entregó el correo está en la lista.
- **DKIM** (*DomainKeys Identified Mail*, [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376)): una firma digital en el encabezado del correo. El receptor busca la clave pública en el DNS y comprueba que el mensaje no se alteró en el camino.
- **DMARC** (*Domain-based Message Authentication, Reporting and Conformance*): le dice al receptor qué hacer si fallan SPF y DKIM (nada, cuarentena o rechazo) y a dónde enviar los informes. Verifica además que el dominio del `From:` que ve la persona coincida con el que autenticó SPF o DKIM. La especificación original es el [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489), y hoy la reemplazan los [RFC 9989](https://www.rfc-editor.org/rfc/rfc9989), [9990](https://www.rfc-editor.org/rfc/rfc9990) y [9991](https://www.rfc-editor.org/rfc/rfc9991) (según el editor de los RFC, consultado el 11 de diciembre de 2026; el **IETF**, *Internet Engineering Task Force*, grupo de trabajo de ingeniería de internet, es quien los publica).

**Los requisitos de Gmail.** Desde el 1 de febrero de 2024, Google pide a quienes envían más de 5.000 mensajes al día a cuentas de Gmail: SPF y DKIM, una política DMARC (puede ser `none`), el dominio del `From:` alineado con SPF o DKIM, y para los correos de marketing, un botón de baja de un clic y un enlace visible; y a todos, mantener la tasa de quejas por spam por debajo de 0,30 % y, como recomendación, de 0,10 % (página «Directrices para remitentes de correo electrónico» de Google, consultada el 11 de diciembre de 2026). Yahoo publicó requisitos equivalentes para esa misma fecha (en la página de buenas prácticas para remitentes de Yahoo, consultada el 11 de diciembre de 2026). En ambos, el correo que no cumple puede no entregarse como se espera o terminar marcado como spam.

**Rebotes y entregabilidad.** Un correo puede **rebotar** (*bounce*): duro, si la dirección no existe; blando, si el buzón está lleno o el servidor falló un momento. La regla es sencilla: el CRM no insiste con un rebote duro, lo marca y deja de escribirle a esa dirección. La **entregabilidad** (*deliverability*) es la parte de los correos que llega a la bandeja de entrada; depende de la autenticación, de la tasa de rebotes, de las quejas y de si la gente abre lo que se le manda.

*Diagrama: **Qué revisa el receptor de un correo.** De izquierda a derecha: el servidor de Fibra Ejemplo entrega un correo de `ejemplo.com`. El servidor receptor (Gmail, por ejemplo) hace tres consultas al DNS del dominio. SPF: ¿esta dirección IP está autorizada? DKIM: ¿la firma coincide con la clave pública y el contenido no cambió? DMARC: ¿alguna de las dos pasó y el dominio coincide con el del `From:`? Si pasan, la bandeja de entrada. Si no, y el dominio lo pide, cuarentena (la carpeta de spam) o rechazo. Debajo, las cinco cosas que el CRM debe cuidar: dominio propio, baja de un clic, rebotes marcados, quejas por debajo de 0,30 % y consentimiento.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-diagrama-3))

## WhatsApp Business API

WhatsApp es la puerta más usada: en la base de Fibra Ejemplo, 664 de 1.199 contactos tienen WhatsApp como canal preferido, más que correo, llamada y SMS juntos. Y es la puerta con las reglas más estrictas, porque Meta decide cuándo y cómo una empresa puede escribirle a una persona.

**Proveedores autorizados.** Una empresa no se conecta directamente: usa la **WhatsApp Business Platform** (la Cloud API de Meta) a través de Meta o de un proveedor autorizado de soluciones de negocio, y tiene un número verificado.

**La ventana de 24 horas.** Según la documentación de Meta (consultada el 11 de diciembre de 2026), cuando una persona escribe o llama a la empresa se abre una **ventana de atención al cliente** (*customer service window*) de 24 horas; cada mensaje nuevo del cliente la reinicia. Dentro de la ventana, la empresa puede enviar **mensajes libres** (texto, imágenes, lo que sea). Fuera de ella, solo **plantillas aprobadas**.

**Plantillas por categoría.** Una **plantilla** (*template*) es un mensaje con texto fijo y espacios para datos ({{1}}, {{2}}), que Meta aprueba antes de usarse. Hay tres categorías:

- **Marketing:** ofertas, promociones, anuncios.
- **Utilidad:** mensajes transaccionales: una cita, un cambio de estado, una factura.
- **Autenticación:** códigos de verificación.

A los mensajes libres dentro de la ventana Meta los llama **servicio**.

**Cuánto cuesta.** Desde el 1 de julio de 2025, Meta cobra **por mensaje entregado**, no por conversación como antes; el precio depende de la categoría y del país del cliente. Los mensajes que envía el cliente no se cobran. Hasta el 30 de septiembre de 2026, las plantillas de utilidad dentro de la ventana y los mensajes de servicio eran gratis; **desde el 1 de octubre de 2026 se cobran las plantillas de utilidad aunque la ventana esté abierta**, y los mensajes de servicio, solo los que pasen de 1.000 al mes por número. Si el cliente llega desde un anuncio que abre WhatsApp, la respuesta dentro de las 24 horas abre una ventana de hasta 7 días con todos los mensajes gratis, siempre que el cliente escriba desde la aplicación de WhatsApp para Android o iOS (documentación de Meta sobre precios, consultada el 11 de diciembre de 2026). Los precios cambian solo en enero, abril, julio y octubre y con aviso previo, así que hay que mirar la tabla vigente antes de presupuestar. El simulador del curso usa precios de ejemplo (US$0,06 de marketing, US$0,02 de utilidad, US$0,03 de autenticación), y el laboratorio deja encender la regla de octubre.

**El permiso del cliente.** Las plantillas de marketing exigen que la persona haya dado su permiso (*opt-in*) para recibir mensajes de la empresa por WhatsApp. En el CRM de Fibra Ejemplo, 594 contactos lo dieron y 62 lo retiraron. El [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) es dueño de ese registro; aquí solo se recuerda que **el CRM debe preguntar al consentimiento antes de enviar**, no después de que Meta lo rechace.

*Diagrama: **La ventana de 24 horas.** Una línea de tiempo de 72 horas. El cliente escribe en la hora 0 y se abre la ventana hasta la hora 24: dentro, texto libre y plantillas de utilidad; la respuesta libre es «servicio». En la hora 10 el cliente vuelve a escribir y la ventana se reinicia hasta la hora 34. En la hora 34 se cierra: desde ahí, solo plantillas aprobadas, y cada una se cobra según su categoría. En la hora 60, la empresa envía una plantilla de marketing que cuesta. Debajo, los cuatro tipos de mensaje con su regla: servicio (libre, solo dentro de la ventana), utilidad (plantilla; hasta septiembre de 2026 gratis dentro de la ventana), marketing (plantilla, con permiso, siempre se cobra) y autenticación (plantilla, se cobra).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-diagrama-4))

> **Laboratorio interactivo: La ventana de WhatsApp**
>
> Conversa con Carmen, el cliente simulado de Fibra Ejemplo. Deja pasar las horas y mira cuándo puedes escribir texto libre, cuándo solo una plantilla aprobada y cuánto cuesta cada mensaje. Enciende la regla que Meta aplica desde el 1 de octubre de 2026 y mira qué cambia con la utilidad dentro de la ventana.
>
> Es el simulador del proyecto (`python -m servicios.whatsapp`): el texto libre solo entra con la ventana abierta, y lo demás es una plantilla aprobada. Los precios son de ejemplo (marketing US$0,06, utilidad US$0,02, autenticación US$0,03), no los de Meta. Según Meta, el servicio (texto libre dentro de la ventana) se cobra solo después de 1.000 mensajes al mes por número, y la utilidad dentro de la ventana fue gratis hasta el 30 de septiembre de 2026 (documentación de Meta consultada el 11 de diciembre de 2026).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-lab-1

### Práctica (en la terminal): Envía por WhatsApp desde Python y registra cada mensaje en el CRM

Vas a usar el simulador de la WhatsApp Business API del proyecto `crm-ejemplo` (no sale ningún mensaje a ningún teléfono) para enviar una plantilla, responder dentro de la ventana de 24 horas, ver qué rechaza la API fuera de ella y dejar cada mensaje en la línea de tiempo de la cuenta de Carmen. El proyecto y sus comandos de arranque están en el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html). Si prefieres usar la cuenta de prueba de la WhatsApp Business Cloud API de Meta, la lógica es la misma, pero necesitas un número de prueba y credenciales de tu propia cuenta. Los comandos van desde la carpeta `crm-ejemplo`, con el entorno virtual activado y los datos cargados con `python -m crm.cargar`. Abre tres terminales (o dos, si dejas el simulador en segundo plano). La práctica agrega cinco actividades a la cuenta 48214 en tu base `crm.db`; para volver a los datos originales corre `python -m crm.cargar`.

```
python -m crm.api
python -m servicios.whatsapp
python -m cap12.ventana
```

El script usa `momento` para simular que pasa el tiempo (la fecha y hora de cada mensaje), sin esperar de verdad: manda un texto libre antes de que Carmen escriba, una plantilla, un mensaje de Carmen que abre la ventana, texto libre y plantillas dentro de ella, y a las 25 horas intenta otra vez. Cada mensaje aceptado se registra con `POST /actividades` como una actividad de canal `whatsapp` en la cuenta 48214, con el `mensaje_id` del simulador como referencia. El CRM le pone a cada actividad la hora de la máquina (esa llamada no recibe una fecha), así que el `momento` simulado de cada mensaje viaja al principio del resumen, entre corchetes.

1. Corre el script y mira la columna del resultado de cada paso (el 2 y el 8 son los rechazos).
2. Mira cuánto costó cada categoría, y fíjate en la plantilla de utilidad dentro de la ventana: como los mensajes del script son de diciembre de 2026, ya se cobra.
3. Consulta la línea de tiempo de Carmen: `GET /cuentas/48214/linea-de-tiempo` (con la cabecera `X-Usuario: lucia`) y busca los mensajes del canal `whatsapp`.
4. Abre `GET http://127.0.0.1:8103/envios` y compara el costo total (US$0,16 de ejemplo) con la suma que muestra el script.

**Qué observar:** el texto libre antes de que Carmen escriba, y el texto libre 25 horas después, reciben `409 fuera_de_ventana`: la API no deja pasar un mensaje libre sin una ventana abierta, y obliga a usar una plantilla. Es una regla de la plataforma, no un error de tu código, y lo que cambia al diseñar es que el programa debe preguntar por la ventana (`GET /ventana/{teléfono}`) antes de decidir entre un texto y una plantilla. La plantilla de utilidad cuesta US$0,02 tanto dentro de la ventana como a las 25 horas (precios de ejemplo del simulador): desde el 1 de octubre de 2026 Meta cobra también la utilidad dentro de la ventana, y el simulador aplica esa regla según la fecha de cada mensaje (antes salía a US$0,00). El script envía cinco mensajes aceptados por US$0,16 de ejemplo en total. En la línea de tiempo, los mensajes llevan la fecha simulada entre corchetes. Y el CRM registra solo lo que se aceptó: los dos rechazos no son actividades, porque no hubo mensaje. Si tus datos fueran otros, las cifras cambiarían, pero el orden de las reglas sería el mismo.

## SMS, notificaciones push y mensajes dentro de la app

Estos tres son canales cortos y rápidos, y cada uno tiene su regla.

**SMS.** Es un mensaje de texto de 160 caracteres que llega a cualquier teléfono, aunque no tenga datos ni aplicaciones. Su ventaja es la universalidad y la lectura casi inmediata; sus límites son el costo por mensaje, que lo paga la empresa, y que es **unidireccional en la práctica**: la conversación es pobre. Lleva un **remitente** (*sender ID*): un nombre o un número corto que el operador de telefonía debe aprobar, y en muchos países se exige registrarlo. Es el canal de los códigos de verificación y de los avisos urgentes: «mantenimiento hoy de 22:00 a 23:00».

**Notificación push.** La envía una aplicación instalada, sin pasar por el número de teléfono. Para recibirlas, el sistema operativo (Android o iOS) debe haber dado el permiso: en iOS se pide una vez, y si el usuario dice que no, la empresa no puede volver a preguntar; en Android, desde la versión 13 también se pide el permiso. Cada instalación tiene un **token** que identifica el teléfono ante el servicio de notificaciones de Apple o de Google. Si la persona desinstala la aplicación o cambia de teléfono, el token muere. Es gratis por mensaje, y solo llega a quien instaló la aplicación.

*Diagrama: **Cómo se registra y se usa el token de una notificación push.** Tres participantes: la aplicación en el teléfono, el servicio de notificaciones de Apple o de Google y el CRM. ① La aplicación pide al sistema el permiso y un token; en iOS el permiso se pide una sola vez. ② El servicio le entrega el token, que identifica ese teléfono con esa aplicación. ③ La aplicación guarda el token en el CRM, en la cuenta del cliente. ④ Para enviar, el CRM entrega al servicio el mensaje y el token. ⑤ El servicio muestra la notificación en el teléfono. ⑥ Si la persona desinstala la aplicación o cambia de teléfono, el servicio responde que el token ya no vale y el CRM lo borra de la ficha.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-diagrama-6))

**Mensajes dentro de la app.** Son avisos que se muestran mientras la persona la usa: un banner, un cuadro. No necesitan permiso del sistema, solo que abra la aplicación. Sirven para ofertas con contexto («tu consumo subió; mira un plan mayor»).

Un dato práctico para el CRM: de estos tres, solo el SMS depende del número de teléfono. Los otros dos dependen de un dispositivo, y el CRM debe guardar cuántos tiene cada cliente.

## Llamadas y centro de contacto

La llamada es el canal más personal y el más intrusivo. Se usa en tres situaciones: **entrante**, cuando el cliente llama (es su canal, y se atiende); **saliente de servicio**, cuando la empresa llama para resolver algo, como confirmar una visita; y **saliente de venta o cobranza**, la que más reglas tiene. Los **marcadores automáticos** (*dialers*) llaman a una lista, conectan la llamada con un agente libre y dejan registro. Las **listas de exclusión** son los números a los que no se debe llamar: quien pidió no ser llamado, quien está en un registro nacional de no llamar (donde exista). El CRM debe verificar la lista antes de entregar un número al marcador, no después.

Cómo funciona el centro de contacto por dentro (colas, agentes, grabación, calidad) está en [Cómo funciona un call center](https://aaramirez.github.io/call-center/). En el CRM queda lo que importa para la relación: la actividad de la llamada con su motivo, su resultado y la referencia a la grabación.

## Comparar canales

Con tantos canales, la pregunta es cuál conviene para qué. Se miran cinco cosas:

| Canal | Costo por mensaje | Alcance con permiso | Respuesta | Intrusión |
|---|---|---|---|---|
| Web (formulario y chat) | por clic, si viene de un anuncio | quien visita el sitio y acepta las cookies | sin medir | baja |
| Redes sociales | por anuncio mostrado; los mensajes directos cuestan tiempo | la audiencia con permiso y quien escribe | sin medir | media |
| Correo | casi cero | 62 % de los contactos | 25 % | baja |
| WhatsApp | desde cero hasta una tarifa por plantilla | 50 % | 23 % | media |
| SMS | por mensaje | 24 % | 30 % (pocos envíos) | media |
| Push | cero | quien instaló la app | supuesto | media |
| Llamada | por minuto de agente | 27 % | supuesto | alta |
| Carta | impresión y correo | todos con dirección | supuesto | baja |

La **carta** (*direct mail*) es un canal postal: llega a cualquier casa con dirección y no necesita aplicación ni teléfono, pero tarda días y cada pieza se imprime y se envía. Sirve para documentos y avisos que deben quedar por escrito, y es el único canal de la tabla que no depende de un dispositivo.

Las cifras de alcance son de `consentimientos.csv` (1.199 contactos) y las de respuesta, de `envios.csv` (las campañas de 2026, incluidas «Sube a 500», de televisión, de Los Robles y de recuperación). La respuesta del correo y de WhatsApp es parecida; el correo es una fracción del costo y llega a más gente con permiso, pero se lee en horas. WhatsApp se lee en minutos, y cada plantilla de marketing se cobra.

Elegir canal depende del mensaje, no del canal:

- **Una oferta** va por el canal que el cliente aceptó y prefiere, con el menor costo por respuesta.
- **Un aviso de servicio** (una cita, el estado de una orden) va por el canal más rápido que esté disponible, y no necesita permiso de marketing.
- **Una urgencia** (un corte, un mantenimiento hoy) va solo por canales que se leen en minutos.
- **Un cobro** va por el canal que el cliente eligió para las facturas.

*Diagrama: **Qué canal elegir.** Un diagrama de decisión. Empieza con «tengo un mensaje para un cliente». Primera pregunta: ¿es una oferta? Si sí, ¿hay permiso de marketing para algún canal? Si no, no se envía. Si sí, el canal que el cliente prefiere. Si no es una oferta, segunda pregunta: ¿es urgente? Si sí, SMS, WhatsApp (plantilla de utilidad o ventana abierta) o push; si no, el canal preferido del cliente, correo por defecto. Al final de todos los caminos: el envío se registra como actividad en la línea de tiempo del cliente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-diagrama-5))

> **Laboratorio interactivo: El mismo aviso por seis canales**
>
> Elige un tipo de mensaje, cuántos clientes hay que avisar y cuántos tienen la app. Compara costo, alcance y respuesta de los seis canales y mira cuál conviene para cada mensaje. Tacha los canales que llegan demasiado tarde para una urgencia.
>
> El alcance y la respuesta de correo, WhatsApp y SMS salen de `datos/consentimientos.csv` (1.199 contactos) y `datos/envios.csv` (las campañas de 2026; SMS tiene solo 20 envíos y no es una cifra firme). Los costos son de ejemplo, no de ningún proveedor (WhatsApp usa los del simulador); la respuesta de push, llamada y carta es un supuesto del laboratorio. «Alcance» es la parte de los clientes a los que se puede escribir porque dieron permiso para ese canal. Las ofertas exigen permiso de marketing; los avisos del servicio, no.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/12-los-canales.html#12-lab-3

## Lo que el CRM guarda de cada canal

El CRM no manda los mensajes (eso lo hace una plataforma de mensajería, de correo o de marketing), pero guarda cuatro cosas de cada canal, y son las que justifican tenerlo:

1. **Los datos de contacto:** el correo, el celular (con su número de WhatsApp), el token de la app.
2. **El permiso por canal y por propósito**, con su fecha y origen.
3. **La preferencia:** el canal que prefiere para cada tipo de mensaje; en la base, 664 prefieren WhatsApp, 243 el correo, 176 la llamada y 116 el SMS.
4. **Cada envío y su resultado:** enviado, entregado, abierto, respondido, rebotado, dado de baja. En `datos/envios.csv`, cada fila de una campaña lleva su canal y resultado.

Es la misma historia con una puerta más: lo que no queda en la ficha no ocurrió, y lo que se manda sin mirar la ficha es ruido.

> **Un caso real.** Un operador FTTH de la región mandaba todas sus ofertas por SMS, porque era el canal que tenía a mano, y mantenía una lista de más de diez mil números. Cuando empezó a medir, vio que casi nadie respondía y que la queja principal era «me escriben a cualquier hora». Pasó las ofertas a correo y a WhatsApp con permiso, dejó el SMS solo para códigos y avisos de corte, y puso una regla en el CRM: nada de ofertas fuera del horario de las nueve a las ocho. Los mensajes enviados bajaron a la mitad, y las respuestas subieron. El cambio no fue técnico: fue de dejar que el CRM decidiera la puerta, y no la costumbre.

> **En la práctica.** Una empresa de seguros avisa del vencimiento de una póliza por correo, y del siniestro en curso, por llamada; un banco manda el código por SMS y el estado de cuenta por correo; una tienda en línea avisa que el paquete salió por push. Todos hacen lo mismo que Fibra Ejemplo: **el tipo de mensaje elige el canal, y el permiso lo habilita.** Lo que cambia entre empresas es la tabla de reglas, y la buena práctica, escribirla en un lugar donde el CRM la pueda consultar.

Lo que te llevas: **cada canal tiene su permiso, su costo y su regla de tiempo; el CRM es el que recuerda cuál usa y prefiere cada cliente.**

### Pruébate

- **¿Qué es la ventana de 24 horas de WhatsApp y qué puede enviar la empresa fuera de ella?**
  Respuesta: Es el tiempo, desde el último mensaje del cliente, durante el cual la empresa puede responder con texto libre. Fuera de ella solo puede enviar plantillas aprobadas por Meta, cada una con su categoría y su precio.
- **¿Qué categorías de plantilla hay y cuál exige permiso del cliente para enviarse?**
  Respuesta: Marketing, utilidad y autenticación. Las de marketing exigen el permiso (*opt-in*) del cliente; las de utilidad y de autenticación son mensajes transaccionales.
- **¿Para qué sirven SPF, DKIM y DMARC?**
  Respuesta: SPF dice qué servidores pueden enviar en nombre del dominio; DKIM firma el mensaje para comprobar que no se alteró; DMARC dice qué hacer si fallan y comprueba que el dominio visible coincida con el autenticado.
- **Fibra Ejemplo envía 20.000 correos al día a cuentas de Gmail. ¿Qué le pide Google desde febrero de 2024?**
  Respuesta: SPF y DKIM, una política DMARC, el dominio alineado, baja de un clic en los correos de marketing, y una tasa de quejas por spam por debajo de 0,30 % (idealmente 0,10 %).
- **Un formulario de prospectos de Meta llega por el webhook, pero la dirección queda como texto libre. ¿Qué se pierde?**
  Respuesta: La factibilidad: sin una dirección válida, el CRM no puede consultar si la fibra llega ni ubicarla en el mapa hasta que alguien la convierta.
- **Hay un mantenimiento de la red hoy. ¿Por qué no sirve el correo ni la carta?**
  Respuesta: Porque se leen en horas o días. Un aviso urgente necesita un canal que se lea en minutos: SMS, WhatsApp o push.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un BIMI y cómo se relaciona con DMARC?
   Pista: busca «BIMI logo en el correo».
2. ¿Qué es un bucle de retroalimentación (*feedback loop*) de los proveedores de correo y cómo se usa para saber quién marcó un mensaje como spam?
   Pista: busca «email feedback loop FBL».
3. ¿Qué es calentar (*warm-up*) un dominio o una dirección IP nueva antes de enviar muchos correos y por qué importa para la reputación?
   Pista: busca «email domain warm-up reputation».
4. ¿Qué es el estándar RCS y por qué se le compara con WhatsApp y el SMS?
   Pista: busca «RCS business messaging».
5. ¿Qué es el límite de calidad de un número de WhatsApp Business y qué pasa si los clientes bloquean los mensajes?
   Pista: busca «WhatsApp Business quality rating messaging limits».

### Para saber más

- [WhatsApp Business Platform: precios (inglés)](https://developers.facebook.com/docs/whatsapp/pricing) · referencia
- [Meta: cómo recibir prospectos de anuncios de clientes potenciales (inglés)](https://developers.facebook.com/docs/marketing-api/guides/lead-ads/retrieving) · referencia
- [Google: directrices para remitentes de correo electrónico](https://support.google.com/a/answer/81126) · referencia
- [Yahoo: buenas prácticas para remitentes (inglés)](https://senders.yahooinc.com/best-practices/) · referencia
- [RFC 7208: SPF (inglés)](https://datatracker.ietf.org/doc/html/rfc7208) · referencia
- [RFC 6376: DKIM (inglés)](https://datatracker.ietf.org/doc/html/rfc6376) · referencia
- [RFC 9989: DMARC (inglés)](https://datatracker.ietf.org/doc/html/rfc9989) · referencia
- [Arquitectura de sistemas de un telco: los canales y el CRM](https://aaramirez.github.io/arquitectura-de-sistemas-telco/03-canales-y-crm.html) · lectura
