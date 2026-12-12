---
titulo: "El píxel por dentro: cómo una plataforma sabe que compraste"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 16 de 21"
url: https://aaramirez.github.io/sistemas-crm/16-el-pixel.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El píxel por dentro: cómo una plataforma sabe que compraste

*Mariana Lozano, jefa de marketing de Fibra Ejemplo, ve en Meta una conversión que su CRM no tiene, y en su CRM una instalación que Meta no vio. Este capítulo abre el píxel: qué petición sale del navegador, qué cookies lleva, cómo la venta ganada en el CRM vuelve a la plataforma desde el servidor y por qué, cada año, el navegador ve menos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/16-el-pixel.html.

Este capítulo resuelve un problema concreto del **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) de Fibra Ejemplo: el anuncio lo paga marketing, la venta se cierra en el CRM, y entre las dos cosas hay un hueco que el CRM no ve. Mariana Lozano, la jefa de marketing, lo vive todos los lunes. En el administrador de anuncios de Meta aparecen más conversiones que ventas tiene el CRM del fin de semana, porque algunas están contadas dos veces; y varias ventas del CRM, entre ellas las que cierra Andrés en la tienda, la plataforma nunca las vio. Nicolás Mena, el administrador del CRM, lo resume así: «La plataforma sabe lo que pasa en el navegador. Nosotros sabemos lo que pasa en la empresa». Para cerrar ese hueco hay que entender cómo funciona el píxel.

Lo que sigue vale para cualquier empresa que anuncie en internet: una tienda de paneles solares, una aseguradora, una academia de cursos o una mueblería tienen el mismo hueco entre «alguien hizo clic» y «alguien pagó». Si todavía no leíste cómo se arman las etiquetas de campaña (los **UTM**, *Urchin Tracking Module*) y qué guarda el CRM de cada visita, el capítulo anterior ([UTM y analítica web](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html)) es el punto de partida; y el permiso del visitante, del que depende casi todo lo de aquí, está en [Consentimiento y privacidad](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html).

> **Imagínalo así.** Imagina un local con una campanita sobre la puerta. Cada vez que alguien entra, suena una campanita en la oficina de otra empresa, la que te vendió la publicidad. No sabe qué te dijo el visitante ni qué llevó: solo recibe un timbrazo con una etiqueta («alguien entró», «alguien miró la vitrina de planes», «alguien dejó su teléfono») y, pegado al timbrazo, un papelito con el número de socio que ese visitante ya tenía anotado en el bolsillo. Con eso la oficina puede decir: «ese del timbrazo es el mismo que vio nuestro anuncio ayer». Un **píxel** (*pixel*) es esa campanita. Y todo lo difícil viene de tres preguntas: quién puede poner campanitas en tu puerta, quién lee el papelito del bolsillo, y qué hacer con las ventas que se cierran en una puerta donde no hay campanita.

## Qué es un píxel

El nombre viene de la primera forma que tuvo: una imagen transparente de un solo punto (1×1 píxeles) que la página pedía a otro servidor. El navegador no puede pedir una imagen sin decir quién es y de dónde viene, así que esa petición minúscula avisaba: «alguien abrió esta página». Hoy casi todos los píxeles son un **script** (un fragmento de JavaScript que la página carga desde la plataforma), pero conservan el gesto: al final, siempre hay una petición pequeña que sale del navegador hacia el servidor de la plataforma, y casi siempre su respuesta es esa misma imagen de 1×1.

Cada plataforma publicitaria tiene el suyo: el **píxel de Meta** (Facebook e Instagram), la **etiqueta de Google** (*Google tag*, que sirve a Google Ads y a Google Analytics 4, **GA4**), el **píxel de TikTok** y el **Insight Tag de LinkedIn**. Todos hacen lo mismo con nombres distintos: reconocer al visitante, registrar lo que hace y entregárselo a la plataforma para tres usos. El primero es medir qué anuncios llevaron a conversiones. El segundo es optimizar, es decir, enseñarle al algoritmo qué tipo de persona compra para mostrarle el anuncio a otras parecidas. Y el tercero es armar audiencias: «los que miraron planes y no contrataron».

Cuando hay cuatro o cinco píxeles, pegar cada fragmento en la página es incómodo. Un **administrador de etiquetas** (*tag manager*; Google Tag Manager es el más conocido) pone en la página un solo fragmento y desde su panel se agregan, cambian o apagan los demás sin tocar el sitio. Es cómodo para marketing y es también la razón de que un píxel pueda aparecer sin que sistemas se entere: conviene saber quién tiene permiso para publicar en él.

## Paso a paso: el viaje de un clic

Volvamos a Carmen Díaz, la vecina de la casa 214. El sábado 15 de noviembre de 2025, a las 21:12, ve en Facebook el anuncio de lanzamiento de Las Acacias y hace clic. Es el recorrido que vas a ver en el primer laboratorio, y estos son sus pasos:

1. **El clic.** El navegador pide `/acacias` con las etiquetas UTM que armó Mariana (`utm_source=facebook`, `utm_medium=paid_social`, `utm_campaign=acacias-lanzamiento-2025-11`, `utm_content=video-vecinos`) y un `fbclid` (*Facebook click identifier*, identificador del clic en Facebook) que agregó Facebook para ese clic.
2. **La página.** El sitio responde con el **HTML** (*HyperText Markup Language*, el lenguaje en que está escrita la página), y dentro de él va el fragmento del píxel.
3. **Las cookies.** El script se ejecuta en el navegador de Carmen y crea sus **cookies** (*cookies*, datos pequeños que el navegador guarda para un sitio y que se explican más abajo) de primera parte: `_fbp` (que identifica al navegador) y `_fbc` (que guarda el clic del anuncio).
4. **El evento.** El script dispara `PageView` (*page view*, «página vista»: la visita) hacia la plataforma, con las cookies y la dirección de la página, UTM y `fbclid` incluidos.
5. **El cruce.** La plataforma recibe la petición. Si Carmen tiene una sesión abierta en Facebook, la cookie de esa sesión viaja en la misma petición y la plataforma sabe quién es; si no, la guarda por su `_fbp`.
6. **Los demás eventos.** Carmen consulta la cobertura (21:14) y deja su correo con «Avísame cuando pueda contratar» (21:17): cada acción dispara otra petición, la última de ellas el evento `Lead` (*lead*, prospecto: alguien que dejó sus datos).

*Diagrama: **La petición de un píxel, parte por parte.** Arriba, la dirección que el navegador de Carmen pide a la plataforma cuando deja su correo, dividida en seis trozos. `id` es el píxel de Fibra Ejemplo; `ev`, lo que ocurrió (`Lead`); `dl`, la página completa con los UTM y el `fbclid`; `fbp` y `fbc`, las cookies; `eid`, el identificador del evento, que sirve para no contarlo dos veces; `em`, el correo con hash. Debajo de cada trozo, la pregunta que responde. Abajo a la izquierda, la cabecera `Cookie` que el navegador agrega solo, y abajo en el centro, la respuesta: una imagen transparente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-diagrama-1))

*Diagrama: **El viaje del clic de Carmen, con sus seis pasos y la respuesta.** Tres columnas: el navegador de Carmen, el sitio de Fibra Ejemplo y el servidor de la plataforma. Las marcas ① a ⑥ siguen el orden de la lista anterior, y el ⑦ es la respuesta de la plataforma (un `200` y la imagen de 1×1). Los pasos ① y ② van entre el navegador y el sitio; del ④ al ⑥ el navegador habla directo con la plataforma, sin pasar por el sitio. A la derecha, una columna resume qué ve cada parte, incluido el CRM: por omisión, nada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-diagrama-2))

El punto de este recorrido es el último: **los pasos 4 a 6 no pasan por el servidor de Fibra Ejemplo.** El sitio entrega la página y el script, y desde ese momento el navegador habla solo con la plataforma. Por eso el CRM no sabe qué eventos llegaron a Meta, ni cuántos, ni con qué identificador, y por eso una de las secciones de más abajo existe.

> **Laboratorio interactivo: El viaje de un clic**
>
> Sigue el clic de Carmen paso a paso, del anuncio de Facebook del sábado 15 a la instalación del viernes 5 de diciembre. En cada paso mira la petición, las cookies del navegador, lo que registra la plataforma y lo que registra el CRM. Apaga la repetición del Lead desde el servidor, o quítale su identificador de evento, y mira cuántos Lead cuenta la plataforma.
>
> Es el recorrido canónico de Carmen del curso: el anuncio de Facebook del sábado 15 de noviembre (21:12), el Lead (21:17) y la instalación del viernes 5 de diciembre (11:05), con la cuenta 48214. Las cookies, los identificadores y el correo con hash son de ejemplo; la llamada del 20 de noviembre y la compra por Google del 3 de diciembre se ven en el capítulo 17.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-lab-1

### Práctica (en el navegador): Mira un píxel de juguete en las herramientas de desarrollo

Vas a levantar en tu computadora un «servidor de la plataforma» de juguete, abrir una página que lleva un píxel de 20 líneas y mirar, en el navegador y en la terminal, qué sale y con qué cookies. No se envía nada fuera de tu computadora. Necesitas el proyecto `crm-ejemplo` con su entorno virtual activado (la instalación está en el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html)). Los comandos van desde la carpeta `crm-ejemplo`.

```
python -m cap16.colector
```

Deja esa terminal abierta. En el navegador abre la dirección de abajo: es el clic de Carmen, con los UTM y un `fbclid` de ejemplo.

```
http://127.0.0.1:8130/?utm_source=facebook&utm_medium=paid_social&utm_campaign=acacias-lanzamiento-2025-11&utm_content=video-vecinos&fbclid=IwAR0carmen2025lanzamientovecinos
```

1. Abre las herramientas de desarrollo (tecla F12), pestaña **Red** (*Network*), y escribe `tr` en el filtro. Recarga la página y haz clic en la petición `tr?…`: mira sus parámetros (`ev`, `eid`, `dl`, `fbp`, `fbc`) en la pestaña de encabezados.
2. En la misma herramienta, pestaña **Aplicación** (*Application*, en Chrome) o **Almacenamiento** (en Firefox), mira las cookies del sitio: deben estar `_fbp` y `_fbc`.
3. Pulsa «Consultar la cobertura de mi casa» y después «Avísame cuando pueda contratar». El primero dispara el evento personalizado `CoberturaConsultada` y el segundo, `Lead`.
4. Vuelve a la terminal del colector y compara lo que imprimió con lo que viste en la pestaña Red.
5. Abre la misma dirección sin el `fbclid` (borra de ella todo lo que sigue a `&fbclid=`) en una ventana de incógnito y fíjate en cuál de las dos cookies falta.

**Qué observar:** la cookie `_fbc` termina exactamente en el `fbclid` de la dirección (`fb.1.<hora en milisegundos>.IwAR0carmen2025lanzamientovecinos`) y `_fbp` termina en un número al azar: la primera guarda el clic del anuncio y la segunda identifica al navegador. En la petición `Lead` el correo no aparece: viaja como `em=e63127e3862a4a09144e70a2b83891817501525b5f51681dbdf2d7a2bba03acb`, el **SHA-256** (*Secure Hash Algorithm* de 256 bits, una función de hash) de `carmen.diaz@ejemplo.com` en minúsculas (la mayúscula de `Carmen.Diaz` no cambia el resultado porque se normaliza antes). El navegador agregó solo la cabecera `Cookie`, y el colector la imprimió: es la cookie viajando sin que nadie la programe. Si en esa cabecera ves cookies de otros programas tuyos que usaron `127.0.0.1`, es normal: las cookies se guardan por nombre de máquina, no por puerto. El eje del capítulo está en la pestaña Red: el sitio (en este caso, la página) no participó en esa petición.

## Cookies de primera y de tercera parte, e identificadores

Una **cookie** es un dato pequeño que un sitio le pide al navegador que guarde y que el navegador le devuelve en cada petición posterior a ese mismo sitio. Son de **primera parte** (*first-party*) cuando pertenecen al sitio que visitas, y de **tercera parte** (*third-party*) cuando las guarda otro dominio, el de la plataforma, que está presente dentro de tu página: con ellas la misma plataforma reconoce a la misma persona en sitios que no se conocen entre sí. Esa capacidad de seguirte de un sitio a otro es lo que los navegadores han ido recortando.

*Diagrama: **Primera parte, tercera parte e identificadores.** A la izquierda, el sitio de Fibra Ejemplo con tres cookies suyas, creadas por scripts en su propia página. En el centro, una plataforma con una cookie en su propio dominio, que recibe de tres sitios distintos y por eso reconoce a la misma persona en todos; debajo, el estado de las cookies de tercera parte en Safari, Firefox y Chrome a diciembre de 2026. A la derecha, los identificadores que el curso usa: `fbclid` y `gclid` (el clic), `_fbp` y `_ga` (el navegador), `_fbc` (el clic guardado) y el identificador del cliente que pone el CRM.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-diagrama-3))

Los identificadores que verás en casi todo este capítulo:

- **`fbclid`** y **`gclid`** (*Google click identifier*, identificador del clic en Google): no son cookies; viajan en la dirección. Cada clic en un anuncio recibe el suyo, y sirve para decirle a la plataforma «esta persona es la del clic». Son los que se guardan en el formulario, como viste en el capítulo anterior.
- **`_fbp`**: la cookie de primera parte con la que el píxel de Meta identifica al navegador. Meta documenta su forma como versión, índice del subdominio, hora de creación en milisegundos y un número al azar: `fb.1.1596403881668.1116446470` es el ejemplo de su documentación.
- **`_fbc`**: la cookie que guarda el clic del anuncio. Tiene la forma `fb.<índice>.<hora del clic>.<fbclid>`, y el `fbclid` va tal cual, respetando mayúsculas y minúsculas. Meta recomienda guardarla 90 días.
- **`_ga`**: la cookie con la que la etiqueta de Google identifica al navegador para GA4. Google dice que dura 2 años por omisión; su valor tiene la forma `GA1.1.<número>.<hora de la primera visita>`, y los dos últimos números son lo que GA4 llama `client_id`. Esto último lo vas a necesitar en la sección de conversiones del servidor.

Una advertencia sencilla que ahorra muchos errores: **un identificador no es una persona.** Carmen en su celular y Carmen en su computadora son dos `_fbp` distintos; si borra las cookies, el mismo navegador pasa a ser otro. La plataforma tiene una cola de identificadores sueltos y trata de unirlos; quien conoce a la persona completa es el CRM, y por eso termina siendo el lugar donde se pegan.

## Eventos estándar y personalizados

Cada petición del píxel lleva un **evento** (*event*): lo que ocurrió, con un nombre. Meta define una lista de **eventos estándar** (*standard events*) que su sistema entiende y usa para optimizar: entre ellos `ViewContent` (miró un contenido), `Lead` (dejó sus datos), `AddToCart`, `InitiateCheckout` (empezó a pagar) y `Purchase` (compró), además de `PageView`, que el propio píxel dispara al cargar la página. Un evento puede llevar **parámetros**: para `Purchase` los obligatorios son el valor y la moneda (`value` y `currency`). Los eventos **personalizados** (*custom events*) tienen el nombre que les des, como `CoberturaConsultada` en el caso de Fibra Ejemplo: sirven para medir y armar audiencias, pero la plataforma sabe menos qué hacer con ellos.

Elegir bien cuál evento marca cada paso del embudo es una decisión de negocio. Para Fibra Ejemplo, Mariana y Nicolás acordaron que `Lead` es el prospecto que deja su correo, que `Purchase` es la **instalación hecha** (y no el clic en «Contratar»: una venta que no se instala no es un ingreso) y que ambos se envían con el mismo identificador que tiene el CRM.

Con los eventos se arman las **audiencias** (*audiences*): conjuntos de visitantes que la plataforma recuerda para dos fines. Uno es el **remarketing** (*retargeting*), volver a mostrarle un anuncio a quien miró los planes y no contrató; el otro, las audiencias parecidas, para encontrar personas como las que sí compraron. Aquí aparece la obligación del [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html): una audiencia armada con los correos de los clientes del CRM es un uso de datos que necesita su base legal y su permiso de «audiencias publicitarias», y quien pidió el olvido tiene que salir de ella.

## Conversiones del lado del servidor

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

El problema de la apertura del capítulo se llama **conversión del lado del servidor** (*server-side conversion*): en lugar de esperar a que el navegador avise, el CRM, que sí sabe que la instalación se hizo, le manda el evento a la plataforma desde su propio servidor. Meta lo ofrece como **API de conversiones** (*Conversions API*; una **API**, *Application Programming Interface*, es la puerta por la que un programa habla con otro) y Google, para GA4, como **Measurement Protocol** (protocolo de medición). La venta ganada que vuelve a la plataforma se llama a veces **conversión fuera de línea** (*offline conversion*): ocurrió donde el navegador no la ve.

Es la única forma de que Meta se entere del evento clave de Carmen: el viernes 5 de diciembre, a las 11:05, Jorge termina la instalación y el **ERP** (*Enterprise Resource Planning*, el sistema que lleva pedidos, facturas e inventario) avisa al CRM que el servicio está activo (el aviso, con su secuencia, está en [De la venta a la activación](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html)). El CRM reconoce a la clienta 48214 por su correo normalizado (el capítulo 2 lo explica: la ficha del prospecto y la de la clienta se unen por ese correo), recupera el `fbclid` y la cookie `_fbp` que el formulario guardó el 15 de noviembre para el visitante `v-c4a7e210`, y manda a Meta un `Purchase` de US$52,00.

La API de conversiones de Meta es una petición `POST` a `graph.facebook.com/{versión}/{id del píxel}/events` con un **token de acceso** (*access token*, la clave que autoriza al CRM a enviar eventos a ese píxel). Cada evento lleva el nombre, la hora (hasta 7 días antes de enviarlo; si algún evento es más viejo, la petición entera se rechaza), el origen (`action_source`: `website`, `physical_store`, `phone_call`, `system_generated`, `other` y otros) y los datos del usuario. Esos datos van con **hash** (*hash*): una función matemática que convierte un texto en una cadena de letras y números de largo fijo, de modo que el mismo texto da siempre la misma cadena, y de la cadena no se puede volver al texto. Meta pide **SHA-256** para el correo (recortado de espacios y en minúsculas), el teléfono (solo dígitos, con el código del país), el nombre y otros campos; no se aplica hash a las dos cookies (`fbc` y `fbp`), a la dirección **IP** (*Internet Protocol*) ni al agente de usuario. La plataforma hace el mismo hash con sus propios usuarios y compara.

Así queda, abreviado, el evento de Carmen (`python -m cap16.conversiones` lo arma entero):

```
{"data": [{
    "event_name": "Purchase",
    "event_time": 1764932700,
    "event_id": "PC-48213-instalada",
    "action_source": "other",
    "user_data": {"em": ["e63127e3…"], "fbc": "fb.1.1763241120000.IwAR0carmen…", "fbp": "fb.1.1763241120000.9894095723"},
    "custom_data": {"currency": "USD", "value": 52.0, "order_id": "PC-48213"}
}]}
```

Sobre `action_source`: `website` y `physical_store` no aplican, porque la instalación no ocurrió en una página ni en una tienda; `system_generated`, según Meta, es para conversiones automáticas (por ejemplo, una renovación con cobro automático), y una instalación hecha por una cuadrilla no lo es. El ejemplo usa `other`, que Meta define como una conversión que ocurrió «de una manera no listada». Lo importante es no declarar `website` para algo que no ocurrió en una página (los eventos de la web exigen además la dirección de la página). La plataforma une el evento con el clic gracias a `fbc`, `fbp` y el correo con hash, que el CRM guardó el sábado 15. Si el formulario no los guardó, el `Purchase` llega, pero sin saber a qué anuncio atribuirlo.

**La deduplicación.** Si un mismo hecho llega dos veces, por el navegador y por el servidor, la plataforma contaría dos. Para evitarlo, los dos envíos llevan el mismo **identificador de evento** (*event ID*): Meta compara el nombre y el identificador, y si coinciden dentro de las primeras 48 horas, se queda con uno solo, el primero que recibió. Meta documenta además un segundo método, sin identificador, que compara el nombre del evento con `fbp` o `external_id`; en general funciona solo si el navegador llega primero y el servidor después, dentro de esas 48 horas, y por eso el identificador sigue siendo lo fiable. Sin él, la plataforma puede contar dos: el servidor repite lo que el navegador ya contó. En el capítulo, el `Lead` de Carmen sale así por los dos caminos con `lead-OP-10412`, el prospecto del CRM, y el `Purchase` sale solo por el servidor, con `PC-48213-instalada`, el pedido más lo que ocurrió.

El **Measurement Protocol de GA4** funciona parecido, con una diferencia útil: el CRM manda su evento a `https://www.google-analytics.com/mp/collect?measurement_id=…&api_secret=…` con un `client_id` que debe coincidir con el que generó la etiqueta de la página, la parte final de la cookie `_ga`, y un `timestamp_micros` (microsegundos, no milisegundos; se admite hasta 72 horas atrás). El servidor responde siempre `204`, incluso si el evento es incorrecto: por eso Google ofrece un **servidor de validación**, `/debug/mp/collect`, que acepta la misma petición pero devuelve una lista `validationMessages` con los errores y **no registra nada en los informes**. Es el que usa la práctica de abajo.

*Diagrama: **El Lead y el Purchase de Carmen por el servidor.** Tres columnas: el navegador con el píxel, el CRM de Fibra Ejemplo y la plataforma. El navegador manda `Lead` con un identificador (①); el formulario lleva al CRM los UTM, el clic y la cookie (②); el CRM repite el mismo `Lead` con el mismo identificador (③) y la plataforma lo cuenta una vez. El viernes 5 a las 11:05 el ERP avisa que el servicio está activo (④) y el CRM manda el `Purchase` de US$52,00 con `PC-48213-instalada` (⑤), que la plataforma une al clic (⑥). A la derecha, lo que cuenta la plataforma: un `Lead` y un `Purchase`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-diagrama-4))

> **Laboratorio interactivo: Navegador o servidor**
>
> Cien prospectos de Fibra Ejemplo que dejan sus datos (el evento `Lead`; el `Purchase` de la instalación sale solo del servidor y no está aquí). Elige quién manda el Lead (el píxel, el servidor o los dos), dale o quítale el identificador de evento, y sube el porcentaje de visitantes con el píxel bloqueado y el de prospectos que llegan fuera de la web (tienda, teléfono). Mira cuántos Lead cuenta la plataforma contra los cien reales.
>
> Cien prospectos de Fibra Ejemplo que dejan sus datos (el evento Lead). Los que atiende Andrés en la tienda y los que llaman a Lucía no pasan por la página, así que el píxel no los ve; el CRM los conoce todos. Cuando el servidor y el píxel mandan el mismo Lead con el mismo event_id, la plataforma se queda con uno solo (la ventana de deduplicación de Meta es de 48 horas). El Purchase de la instalación no está en este laboratorio: solo puede salir del servidor, porque la instalación ocurre en la casa del cliente.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-lab-2

### Práctica (en la terminal): Arma las conversiones de Carmen y valida el evento de GA4

Con el proyecto `crm-ejemplo` vas a leer el viaje de Carmen en `datos/visitas.csv`, armar el cuerpo de la API de conversiones de Meta (que solo se imprime: enviarlo exige un píxel y un token que aquí no hay), armar el evento `purchase` del Measurement Protocol y mandarlo al **servidor de validación** de Google, que no registra nada. Necesitas conexión a internet solo para la validación. Los comandos van desde la carpeta `crm-ejemplo`, con el entorno virtual activado.

```
python -m cap16.conversiones --validar
```

1. Lee la sección 1: el viaje de Carmen, con sus seis filas (tres del sábado 15, dos del miércoles 3 y el `Purchase` del viernes 5).
2. En la sección 2 compara `fbc` con el `fbclid` de la fila del `Lead`, y `em` con el valor que viste en el navegador en la práctica anterior.
3. En la sección 4 mira cuántos `Lead` cuenta la plataforma en cada caso.
4. En la sección 5 mira la respuesta del servidor de validación a un evento correcto y a uno con un nombre inválido.
5. Carga la base con `python -m crm.cargar`, levanta el CRM con `python -m crm.api` en otra terminal, mira la línea de tiempo de Carmen y busca el `Purchase`.

```
# Windows (PowerShell)
curl.exe "http://127.0.0.1:8100/cuentas/48214/linea-de-tiempo?limite=200" -H "X-Usuario: lucia"

# macOS y Linux
curl "http://127.0.0.1:8100/cuentas/48214/linea-de-tiempo?limite=200" -H "X-Usuario: lucia"
```

**Qué observar:** el `em` de Carmen en el servidor es el mismo `e63127e3…` que mandó el navegador: es la razón por la que la plataforma puede unir los dos. La sección 4 imprime 1, 2 y 1: el píxel solo cuenta un `Lead`; píxel y servidor sin identificador cuentan dos para una sola persona (el peor caso: Meta puede unirlos con `fbp` o `external_id` si el navegador llegó primero, pero no cuentes con ello); con el mismo identificador vuelve a ser uno. El evento correcto devuelve `0 mensaje(s)`; el de nombre `compra de carmen!` devuelve `NAME_INVALID: … Only alphanumeric characters and underscores are allowed`: el servidor de validación revisa el formato, no si la venta ocurrió. En la línea de tiempo aparece `2025-12-05 11:05 web Purchase (servidor)`, pero no el `Lead` del 15 de noviembre: esa visita quedó en la ficha de otro contacto (`C-000001`, el prospecto «Carmen Diaz»), que el capítulo 2 enseña a unir con la clienta 48214.

## El píxel de apertura del correo

El mismo truco sirve para otra medición: un correo de marketing puede llevar una imagen de 1×1 con una dirección única para cada destinatario. Cuando el programa de correo descarga la imagen, el servidor de Fibra Ejemplo anota «Elena abrió el mensaje». Durante años, la **tasa de apertura** (*open rate*) fue el indicador estrella de las campañas por correo. Hoy no es confiable, por dos razones. Una, que muchos programas de correo cargan las imágenes por su cuenta, no cuando una persona lee el mensaje: Mail Privacy Protection de Apple, desde iOS 15, oculta la dirección IP del lector y descarga el contenido remoto de un correo apenas llega, a través de los servidores de Apple. Otra, que quien desactiva las imágenes nunca figura como lector. Una «apertura» puede ser un teléfono que bajó el correo de noche; el clic en un enlace del mensaje, con su UTM, dice mucho más. [Los canales](https://aaramirez.github.io/sistemas-crm/12-los-canales.html) explica cómo se mide cada uno.

## Menos cookies, más bloqueos y el modo de consentimiento

El píxel nació en un internet donde la cookie de tercera parte reconocía a casi cualquiera. Cada año reconoce menos, por razones que conviene separar y fechar, porque se mezclan seguido en las conversaciones de marketing.

*Diagrama: **Qué ve el píxel según el visitante.** Una tabla con seis filas (Chrome con cookies de terceros permitidas, Safari, Firefox, un bloqueador de anuncios, quien rechaza las cookies y la conversión desde el servidor) y tres columnas: si la petición del píxel sale del navegador, si duran las cookies que escribe el script y si el servidor puede recuperar el evento. La última fila es la única que no depende del navegador, pero sí del permiso del visitante.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-diagrama-5))

- **Safari** (**WebKit** es su motor, el programa que dibuja las páginas; su prevención inteligente de rastreo, *Intelligent Tracking Prevention*, **ITP**) bloquea por omisión todas las cookies de terceros. Además, WebKit documenta que borra las cookies creadas por JavaScript después de 7 días sin que la persona interactúe con el sitio, y que cuando la persona llega desde un rastreador conocido con parámetros pegados a la dirección, como el `fbclid` de un anuncio, las cookies que el script escribe en esa primera página no duran más de 24 horas. Para una compra que se decide en dos o tres semanas, como la de Carmen, es lo que borra la pista del primer clic.
- **Firefox** (protección mejorada contra rastreo, *Enhanced Tracking Protection*, **ETP**) en su modo estándar, el que viene por omisión, bloquea los rastreadores sociales conocidos y las cookies de rastreo entre sitios (según su [ayuda oficial](https://support.mozilla.org/es/kb/proteccion-mejorada-contra-el-rastreo-firefox-escritorio)), y aísla las cookies por sitio (**Total Cookie Protection**, «protección total de cookies»): cada sitio recibe su propio frasco y los rastreadores no pueden compararlos entre sí.
- **Chrome** es el que todo el mundo esperaba que las eliminara. El 17 de octubre de 2025 Google publicó que Chrome «mantendrá su enfoque actual de ofrecer a los usuarios la elección sobre las cookies de terceros» y que retiraba diez tecnologías de su **Privacy Sandbox** (el conjunto de propuestas con que Google pensaba reemplazar las cookies de terceros) por su bajo uso, entre ellas la API de informes de atribución y **Topics** (una propuesta para mostrar anuncios según temas de interés que el propio navegador calculaba). A la fecha de este curso (diciembre de 2026), y salvo que una publicación posterior de Google diga otra cosa, las cookies de terceros siguen permitidas por omisión en Chrome y el usuario puede bloquearlas. Cuenta de todos modos con que Safari y Firefox, juntos, dejan una parte importante de tu tráfico sin ellas.
- **Los bloqueadores** de anuncios y de rastreadores, en forma de extensión o de red doméstica, simplemente no dejan salir la petición: usan listas con las direcciones de los píxeles conocidos. Tampoco hay manera de saber, desde el sitio, cuántos visitantes los llevan.

A estas reglas de los navegadores se suman las del visitante. Con el **modo de consentimiento** (*consent mode*) de Google, el sitio le dice a la etiqueta qué permisos dio la persona: con `analytics_storage` denegado, la etiqueta no lee ni escribe cookies de analítica y manda **pings sin cookies** (*cookieless pings*), señales con datos gruesos que GA4 usa para estimar, con modelos, lo que falta. Otras plataformas ofrecen controles parecidos: revisa su documentación. La regla que más importa es otra: **el servidor no es un atajo.** Si Carmen rechazó el uso de sus datos para publicidad, el CRM tampoco debe mandarle sus eventos a la plataforma; el permiso que registraste en el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) decide qué conversiones pueden salir. El último laboratorio es esa tabla en movimiento.

> **Laboratorio interactivo: Lo que el píxel ya no ve**
>
> Los seis eventos de Carmen (el clic, la cobertura, el Lead, su vuelta por Google y la instalación). Cambia su navegador (Chrome, Safari, Firefox o Chrome con un bloqueador), haz que rechace las cookies o que el CRM no haya guardado el `fbclid`, y mira cuáles eventos se pierden, cuáles llegan sin el clic y cuáles recupera el servidor.
>
> Los seis eventos son los de Carmen: tres el sábado 15 de noviembre (el clic y el Lead), dos cuando vuelve el miércoles 3 de diciembre por un anuncio de Google y el Purchase de la instalación del viernes 5 de diciembre, que el navegador nunca ve. Las reglas de cada navegador son las de los documentos de WebKit y Mozilla citados en el capítulo; la de Chrome es la vigente a diciembre de 2026. El servidor solo repite el Lead y el Purchase, que son los que el CRM conoce.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/16-el-pixel.html#16-lab-3

> **Un caso real.** Un operador FTTH de la región mandaba sus ventas a la plataforma de anuncios por dos caminos: el píxel de la web y un envío nocturno del CRM, sin identificador de evento. El informe de la plataforma mostraba casi el doble de compras que el CRM, y el costo por compra parecía excelente. Al agregar el mismo identificador de evento a los dos envíos, la cifra bajó a la del CRM y el costo por compra subió al triple de lo que se creía. La campaña no había empeorado; solo se había dejado de contar dos veces. La lección: antes de celebrar una cifra de la plataforma, comprueba que cada hecho entra con una sola identidad.

Lo que te llevas: **un píxel es una petición que lleva un evento y una cookie a otro servidor; cuando el navegador la bloquea, la venta tiene que volver desde el servidor y desde el CRM, con un identificador que evite contarla dos veces y con el permiso del cliente.**

### Pruébate

- **¿Qué ve el sitio de Fibra Ejemplo de la petición que el píxel manda a la plataforma?**
  Respuesta: Nada: sale directo del navegador a la plataforma. Por eso el CRM no sabe qué eventos llegaron, y por eso guarda los UTM, el `fbclid` y la cookie `_fbp` en el formulario.
- **¿Para qué sirven `_fbp` y `_fbc`, y cuál de las dos guarda el clic del anuncio?**
  Respuesta: `_fbp` identifica al navegador y `_fbc` guarda el clic: termina en el `fbclid` de la dirección.
- **¿Por qué el correo viaja con hash y no en claro?**
  Respuesta: Para que la plataforma pueda compararlo con el de sus propios usuarios sin que quien lo transporte lo lea; el hash (SHA-256, en minúsculas y sin espacios) da siempre lo mismo para el mismo correo y no se puede deshacer.
- **El píxel y el CRM mandan el mismo `Lead` de Carmen. ¿Qué cuenta la plataforma si no llevan identificador de evento?**
  Respuesta: Puede contar dos Lead de una sola persona: el segundo método de Meta (nombre del evento más `fbp` o `external_id`) en general solo funciona si el navegador llega primero y el servidor después, dentro de 48 horas. Con el mismo nombre de evento y el mismo identificador dentro de 48 horas, se queda con uno, y eso sí es fiable.
- **¿Por qué el `Purchase` de Carmen solo puede salir del servidor?**
  Respuesta: Porque la instalación ocurrió en su casa con la cuadrilla, no en una página con el píxel; solo el CRM, que recibió el aviso del ERP, lo sabe.
- **Carmen rechazó la publicidad personalizada. ¿Puede el CRM mandar igual su `Purchase` por la API de conversiones?**
  Respuesta: No: el servidor no evita el consentimiento. Sin permiso, el evento no debe enviarse por ningún camino.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre un hash y un cifrado, y por qué un hash de un correo no es del todo anónimo?
   Pista: busca «hash vs cifrado» y «pseudonimización hash correo protección de datos».
2. ¿Qué es el etiquetado del lado del servidor (*server-side tagging*) del administrador de etiquetas de Google y en qué se parece y se diferencia de mandar los eventos desde el CRM?
   Pista: busca «server-side tagging Google Tag Manager».
3. ¿Qué es la API de almacenamiento de acceso (*Storage Access API*) y por qué existe?
   Pista: busca «Storage Access API» en la documentación de Mozilla.
4. ¿Cómo trata Gmail las imágenes de un correo y qué le hace eso a la tasa de apertura?
   Pista: busca «Gmail image proxy open tracking».
5. ¿Qué es la «partición de cookies» (**CHIPS**, *Cookies Having Independent Partitioned State*) que Google decidió conservar?
   Pista: busca «CHIPS Cookies Having Independent Partitioned State».

### Para saber más

- [Píxel de Meta: referencia de eventos estándar (inglés)](https://developers.facebook.com/docs/meta-pixel/reference) · referencia
- [Meta: deduplicar eventos del píxel y del servidor (inglés)](https://developers.facebook.com/docs/marketing-api/conversions-api/deduplicate-pixel-and-server-events/) · lectura
- [Google Analytics: Measurement Protocol para GA4 (inglés)](https://developers.google.com/analytics/devguides/collection/protocol/ga4) · referencia
- [Update on Plans for Privacy Sandbox Technologies, 17 de octubre de 2025 (inglés)](https://privacysandbox.google.com/blog/update-on-plans-for-privacy-sandbox-technologies) · lectura
- [WebKit: prevención de rastreo (inglés)](https://webkit.org/tracking-prevention/) · lectura
- [Firefox: protección mejorada contra el rastreo](https://support.mozilla.org/es/kb/proteccion-mejorada-contra-el-rastreo-firefox-escritorio) · lectura
- [Google: el modo de consentimiento y sus parámetros](https://support.google.com/analytics/answer/9976101) · lectura
