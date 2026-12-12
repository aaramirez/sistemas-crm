---
titulo: "Factibilidad y disponibilidad: ¿se lo puedo vender?"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 04 de 21"
url: https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Factibilidad y disponibilidad: ¿se lo puedo vender?

*Dos vecinas escriben su dirección en la web de Fibra Ejemplo: una recibe un «sí» y la otra un «todavía no». Este capítulo muestra cómo el CRM llega a esa respuesta antes de cotizar nada: la dirección como dato, el mapa de cobertura, la consulta a la red, los equipos en bodega y las citas, y qué hace con el «no» para no perder al interesado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html.

Carmen Díaz escribe su dirección en la página de cobertura de Fibra Ejemplo: manzana 14, casa 214, Las Acacias. Clara Vargas escribe la suya: manzana 3, casa 45, Los Robles, el barrio vecino. Es el mismo formulario y el mismo botón, pero el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el sistema que guarda a cada prospecto y a cada cliente, tiene que contestarles cosas distintas. A Carmen, que hay fibra y se puede contratar. A Clara, que todavía no llega la red, pero que se le va a avisar cuando llegue.

Este capítulo resuelve un problema muy concreto del CRM: **no prometer lo que no se puede entregar**. Un vendedor que cotiza sin saber si la fibra llega a la casa vende una instalación que luego hay que cancelar, y un cliente que se queda esperando es un cliente que se va. La respuesta se llama **factibilidad** (*feasibility*, si se puede entregar el servicio en esa dirección) y **disponibilidad** (*availability*, si hay con qué y cuándo hacerlo: equipos y cita).

> **Imagínalo así.** Piensa en un restaurante. Antes de tomar tu pedido, el mesero revisa cuatro cosas, aunque no te las cuenta: si el local está abierto (la cocina funciona), si hay mesa (cabe uno más), si hay ingredientes (el plato se puede preparar) y a qué hora puede salir (la cocina tiene turno). Si falta una, no te dice «anotado» y te deja esperando: te dice «no tenemos ese plato, pero tenemos este». Para vender internet por fibra pasa lo mismo: ¿la red llega a esta calle?, ¿cabe un cliente más en la caja de la manzana?, ¿hay equipo en bodega?, ¿hay un técnico libre esta semana?

Las cuatro preguntas se hacen en orden, y cada «no» corta el recorrido y deja una consecuencia distinta. En el diagrama las verás como un árbol: lo importante es que **ningún «no» termina la conversación**.

*Diagrama: **Las cuatro preguntas del restaurante.** De arriba abajo, cuatro preguntas en orden: ¿hay red en la zona?, ¿hay puerto libre en la caja?, ¿hay equipos en bodega?, ¿hay cita de instalación? Con un «sí» se baja a la siguiente; con un «no» se sale a la derecha, a un recuadro con lo que se hace en ese caso: sin red es un «no» o un «todavía no» y va a la lista de espera; caja llena es un «no» por capacidad y se avisa a la planta; sin equipo es un «sí» con espera; sin cita es un «sí» sin fecha todavía. Abajo, el único camino que cotiza: cuatro «sí» y la oportunidad avanza a «Propuesta».* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-diagrama-1))

## La dirección como dato: normalizar, geocodificar y elegir de una lista

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

Una dirección escrita a mano no es un dato, es un texto. «Los Sauces, mz. 14, c 214», «los sauces manzana 14 casa 214» y «Los Sauses 14-214» son la misma casa para una persona y tres cadenas distintas para un sistema. Si el CRM guarda el texto tal cual, no puede preguntarle a la red por esa casa, no puede dibujarla en un mapa y no puede saber que dos prospectos viven en la misma. Por eso la dirección se vuelve un **identificador**: en Fibra Ejemplo, `DIR-ACA-14-214` (barrio, manzana, casa) es la casa de Carmen, y `DIR-ROB-03-045`, la de Clara.

Se llega a ese identificador en tres movimientos.

**Normalizar** (*normalize*): dejar el texto en una forma única antes de compararlo. Minúsculas, sin tildes, «mz.», «mza» y «mnz» convertidos en «manzana», «c» y «cs» en «casa», sin signos. Es lo mismo que se hizo con nombres y teléfonos en el [capítulo 2](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html).

**Geocodificar** (*geocoding*): convertir una dirección en un punto del mapa, con **latitud** y **longitud**. Es lo que hace el buscador de un mapa cuando escribes una calle. Existen servicios públicos y de pago que lo hacen, como **Nominatim**, el buscador de OpenStreetMap (gratuito, con reglas de uso estrictas), y las **API** (*Application Programming Interface*, interfaz para que un programa le pida cosas a otro) de geocodificación de Google Maps Platform o de Mapbox, que cobran por uso. Si el operador ya tiene su propia lista de direcciones con coordenadas, como Fibra Ejemplo, no necesita geocodificar a cada visitante: ya sabe dónde está cada casa. Esa lista es la **lista de direcciones válidas** (en inglés, *address master* o *gazetteer*), y es la mejor herramienta que hay contra los errores de tipeo.

**Elegir de una lista** (*pick from a list*) en vez de escribir a mano: el formulario sugiere direcciones de la lista mientras la persona escribe (*autocomplete*, autocompletar) y guarda **la elegida**, con su identificador, no lo tecleado. Si el texto no coincide con nada, el CRM no adivina: muestra las direcciones parecidas.

*Diagrama: **De un texto escrito a una cobertura.** Cinco recuadros de izquierda a derecha, cada uno con su valor de ejemplo: el texto escrito «los sauces, mz. 14, c 214, las acacias»; el mismo texto normalizado; la dirección elegida de la lista, `DIR-ACA-14-214`; su punto en el mapa, con latitud y longitud; y el polígono de Las Acacias, que dice «con red». Debajo, tres cuadros con el camino cuando no se puede: «Los Sedros mz 22 casa 337» se parece 83 de 100 a una dirección real, menos que el umbral de 88, así que no se adivina y se muestran las direcciones parecidas; y un error en un número no se perdona, porque una casa mal tecleada es otra casa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-diagrama-2))

El proyecto del curso lleva esa lista: `datos/direcciones.csv`, con las 512 casas de Las Acacias y las de Los Robles, Villa Sol y El Mirador, cada una con su identificador, su texto, su latitud y longitud, su caja y su estado de cobertura. Las coordenadas, como todo lo del curso, son inventadas. Por eso la práctica de esta sección resuelve las direcciones contra **esa lista** y no contra Nominatim: un servicio real no conoce la manzana 14 de un barrio que no existe.

La regla de la coincidencia difusa es la que más importa. Se compara el texto con las direcciones de la lista usando **rapidfuzz**, una biblioteca de Python que mide qué tan parecidos son dos textos de 0 a 100. Pero solo entre direcciones que tienen **los mismos números** de manzana y de casa: un error en una letra («Sauses») se perdona; un error en un dígito (casa 241 por 210, por ejemplo) no, porque «casi igual» es una casa distinta, con otra familia y otra caja.

### Práctica (en la terminal): Geocodifica direcciones escritas a mano y cruza los puntos con el mapa de cobertura

Vas a llevar 20 direcciones escritas como las escribe la gente (abreviadas, con errores, incompletas) hasta su identificador, su punto y su cobertura, con `rapidfuzz`, `shapely` y el inventario de red simulado del proyecto. Necesitas el proyecto `crm-ejemplo` instalado como explica el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) (está en el archivo `crm-ejemplo.zip` del curso, con su `README.md`) y con los datos cargados (`python -m crm.cargar`). Abre dos terminales en la carpeta `crm-ejemplo`, con el entorno virtual activado. En la primera, levanta el inventario (si usas otro puerto, agrega `--puerto N` y define `INVENTARIO_URL` en la segunda):

```
python -m servicios.inventario
```

En la segunda, corre el script del capítulo. Sus tres pasos están en `cap04/geocodificar.py` y las 20 direcciones, en `cap04/direcciones_a_mano.csv`:

```
python -m cap04.geocodificar
python -m cap04.geocodificar --umbral 80
python -m cap04.geocodificar --sin-numeros
python -m cap04.geocodificar --sin-inventario
```

La última opción, `--sin-inventario`, no consulta al inventario: usa solo el mapa de cobertura, para ver qué se sabe de una casa con la geometría sola (la cobertura, sin caja ni puertos).

1. Mira la tabla de las 20 direcciones: en qué paso se resolvió cada una (`exacta`, `normalizada`, `difusa` o `sin resolver`) y a qué identificador llegó.
2. Lee el resumen «Cuántas se resuelven en cada paso».
3. Mira la tabla de cobertura: para cada dirección resuelta, el barrio que dice el polígono, el estado de cobertura y, si hay red, la caja y los puertos libres que respondió el inventario.
4. Mira los cuatro puntos del navegador al final (latitud y longitud, sin texto): uno de ellos cae entre Las Acacias y Los Robles.
5. Repite con `--umbral 80` y con `--sin-numeros`, y compara cuántas resuelve y cuántas se equivoca (la línea «resueltas con una dirección equivocada»).

**Qué observar:** con el texto tal cual se resuelven solo 3 de las 20; al normalizar, 8; con la coincidencia difusa (umbral 88), 11. Las 9 que quedan sin resolver no se adivinan: la persona tiene que elegir de la lista. Bajar el umbral a 80 resuelve 15 y sigue sin equivocarse, porque los números tienen que coincidir; pero con `--sin-numeros` el mismo script resuelve más y **se equivoca de casa en 3 direcciones** (4 si además usas `--umbral 80`, comprobado); por ejemplo, la casa 241, que no existe en esa manzana, se vuelve la 210. De las 11 resueltas con el umbral por omisión, 6 tienen red; las de Los Robles y Villa Sol (4) dan «no» y la de El Mirador, «todavía no». Los cuatro puntos del navegador caen en Las Acacias, entre barrios («fuera del mapa»), en Los Robles y en El Mirador: el hueco entre barrios es la lección de la siguiente sección.

Si quieres ver a Nominatim de verdad, `python -m cap04.geocodificar --nominatim "Plaza Mayor, Madrid"` hace **una sola consulta** con una dirección pública real. Las reglas del servicio son estrictas: como máximo una petición por segundo, un agente de usuario que identifique tu aplicación, atribución a OpenStreetMap, sin cargas masivas y guardando lo ya consultado. Además, su política **prohíbe implementar el autocompletado sobre su API** (por eso el autocompletado de esta sección sale de la lista del operador) y pide no enviarle datos personales: la dirección de un cliente de verdad no debe viajar a un servicio público. Las direcciones del curso, en cualquier caso, están en un lugar que no existe: sus coordenadas caerían en el mar.

## El mapa de cobertura: zonas con red, en construcción y sin red

Con la dirección convertida en un punto, falta saber si el punto está dentro de donde hay red. Para eso el operador dibuja un **mapa de cobertura** (*coverage map*): una capa de **polígonos** (*polygons*, figuras cerradas definidas por sus esquinas) en un **sistema de información geográfica** o **GIS** (*Geographic Information System*, la herramienta que guarda y dibuja capas de mapa). QGIS (de código abierto) y las herramientas de gestión de planta externa del mercado, como OZMap, son ejemplos. La pregunta que se hace es de geometría: **¿el punto está dentro del polígono?** (*point in polygon*). En Python lo responde la biblioteca `shapely`, y en la web los polígonos suelen viajar en el formato **GeoJSON**.

En Fibra Ejemplo hay tres estados de cobertura, los mismos que devuelve el inventario:

- **`si`**: Las Acacias, con sus 32 manzanas de 16 casas y la central Norte.
- **`en_construccion`**: El Mirador, al sur, cuya red está tendiéndose.
- **`no`**: Los Robles (20 manzanas), el barrio vecino que Fibra Ejemplo planea construir, y Villa Sol.

*Diagrama: **El mapa de cobertura de Fibra Ejemplo.** Al centro, Las Acacias, 32 manzanas en cuatro filas de ocho, rodeadas por un polígono punteado: tiene red. Al este, Los Robles, 20 manzanas en gris: sin red. Al norte, Villa Sol, 6 manzanas, sin red. Al sur, El Mirador, 4 manzanas con borde punteado rojo: en construcción. Tres puntos de ejemplo que entrega el navegador: el 1, dentro del polígono con red; el 2, en el hueco entre dos barrios (fuera del mapa, así que «no»); el 3, dentro de Los Robles (también «no»). Abajo, los tres estados de cobertura.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-diagrama-3))

Tres cuidados con el mapa. Primero, **el mapa dice dónde, no si cabe uno más**: una casa dentro del polígono puede estar en una caja llena, y eso solo lo sabe el inventario (siguiente sección). Segundo, **el polígono es una simplificación**: aquí es el cierre convexo de las casas con red, con unos diez metros de margen, pero un mapa real sigue las calles y los tendidos. Tercero, **un punto fuera de todo polígono es un «no»**, no un error: la persona vive en un hueco, o escribió mal y el punto cayó en otro lado.

## La consulta al inventario de red por API

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

Dentro del polígono con red, el CRM pregunta al **inventario de red** (*network inventory*), el sistema del operador que sabe qué equipos hay, cómo se conectan y cuántos puertos quedan libres. Ese sistema pertenece al OSS (*Operations Support Systems*, sistemas de soporte de la operación), no al CRM: el CRM no copia la red, **la consulta**. El diálogo se hace por API, con una petición **HTTP** (*HyperText Transfer Protocol*, el idioma con el que hablan navegadores y APIs) `GET` y una respuesta en **JSON** (un formato de texto con campos y valores). El detalle de cómo se diseñan estas APIs está en el curso [Backend y APIs](https://aaramirez.github.io/backend/).

Para la casa de Carmen, el CRM pregunta `GET /factibilidad/DIR-ACA-14-214` y el inventario responde (el campo `texto` es la dirección legible; los demás son los que importan):

```
{"direccion_id": "DIR-ACA-14-214", "texto": "Los Sauces, manzana 14, casa 214, Las Acacias", "zona": "ACA-1", "cobertura": "si", "nap": "NAP-ACA-14", "puertos_libres": 9}
```

Los campos que importan son tres. **`cobertura`**: `si`, `no` o `en_construccion`. **`nap`**: la caja de acceso (*Network Access Point*, una caja pequeña en la calle donde la fibra se reparte a unas pocas casas). En Las Acacias hay una por manzana, con 16 puertos. **`puertos_libres`**: cuántos de esos 16 puertos no tienen un cliente. Para Clara, en Los Robles, la respuesta es `"cobertura": "no", "nap": null, "puertos_libres": 0`: no hay caja a la que conectarla.

El CRM guarda en la oportunidad una versión resumida, un solo campo `factibilidad` con tres valores, con una regla que cabe en tres líneas:

```
valor = "si" if cobertura == "si" and puertos_libres > 0 else ("todavia_no" if cobertura == "en_construccion" else "no")
```

Fíjate en dos detalles. Primero, que hay red pero **cero puertos libres** da «no»: es un «no» por capacidad, no por cobertura, y conviene guardar el motivo aparte (lo verás en la sección de los «no»). Segundo, que `todavia_no` es también el valor con que nace una oportunidad nueva hasta que alguien consulta, de modo que se lee junto con la dirección y la fecha de la consulta.

Dos propiedades de esta consulta importan para el diseño:

- **Una consulta no es una reserva.** Dos vendedores pueden consultar a la vez, ver «1 puerto libre» y prometerlo los dos. Quién se queda con el puerto se decide al **reservar**, y eso es del OSS: está en el capítulo [Factibilidad, reserva y asignación](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html) del curso OSS y, en el mapa de sistemas del operador, en [Inventario y factibilidad](https://aaramirez.github.io/arquitectura-de-sistemas-telco/05-inventario-y-factibilidad.html). Cuando una venta se gana, la reserva falla si el puerto ya no está: ese tropiezo es el pedido atascado del [capítulo 7](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html).
- **Una consulta puede fallar.** Si el inventario no responde, el CRM no debe decir «no»: debe decir «no pude verificar» y reintentar. En el proyecto, `POST /oportunidades/{id}/factibilidad` devuelve 502 cuando el inventario no contesta y 404 si la dirección no existe.

La factibilidad es además un **criterio de salida** del embudo: el CRM no deja pasar una oportunidad a «Factibilidad confirmada» ni a «Propuesta» si la factibilidad no es `si`. Lo verás con el código en la práctica de abajo. Los criterios de etapa se estudian a fondo en el [capítulo 6](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html).

### Práctica (en la terminal): Pregúntale a la red y mira cómo el CRM frena una venta imposible

Con el inventario y el CRM levantados, preguntas por tres casas y sigues dos oportunidades: `OP-10412`, el prospecto de Carmen en una casa con red, y la de Clara, que no tiene red. `OP-10412` es el duplicado que el CRM nunca fusionó con la compra de Carmen (`OP-10413`, ya ganada): aquí solo sirve como ejemplo de un prospecto en una dirección que sí tiene fibra. Necesitas tres terminales con el entorno virtual activado, desde la carpeta `crm-ejemplo`. Ya cargaste los datos con `python -m crm.cargar`; si repites esta práctica, vuelve a cargarlos, porque cambia la base. Primero, el inventario y el CRM (el CRM busca al inventario en `INVENTARIO_URL`; con los puertos por omisión no hace falta definirla):

```
python -m servicios.inventario
python -m crm.api
```

Ahora, en la tercera terminal, las consultas. En Windows, `curl` en PowerShell es otro programa: usa `curl.exe`.

```
# Windows (PowerShell)
curl.exe http://127.0.0.1:8101/factibilidad/DIR-ACA-14-214
curl.exe http://127.0.0.1:8101/factibilidad/DIR-ROB-03-045
curl.exe http://127.0.0.1:8101/factibilidad/DIR-MIR-03-030
curl.exe http://127.0.0.1:8101/equipos
curl.exe "http://127.0.0.1:8101/citas?zona=ACA-1&dias=3"

# macOS y Linux
curl http://127.0.0.1:8101/factibilidad/DIR-ACA-14-214
curl http://127.0.0.1:8101/factibilidad/DIR-ROB-03-045
curl http://127.0.0.1:8101/factibilidad/DIR-MIR-03-030
curl http://127.0.0.1:8101/equipos
curl "http://127.0.0.1:8101/citas?zona=ACA-1&dias=3"
```

Después, el CRM. El script `cap04/vender.py` consulta la factibilidad de una oportunidad y trata de llevarla a «Propuesta», paso por paso:

```
python -m cap04.vender OP-10412 --usuario tadeo
python -m cap04.vender OP-10937 --usuario octavio
python -m cap04.vender OP-10937 --usuario tadeo
```

**Qué observar:** la caja de Carmen, `NAP-ACA-14`, tiene 9 puertos libres; Los Robles responde `cobertura: no` sin caja, y El Mirador `en_construccion`. En `/equipos` hay **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo que recibe la fibra en la casa) y decodificadores en bodega; en `/citas` hay franjas libres a partir del 1 de diciembre de 2026, de lunes a sábado. Con `OP-10412` (recuerda: el duplicado de una clienta que ya compró, usado solo para ver el camino completo), el CRM responde 200 en los cuatro pasos y la oportunidad llega a «Propuesta». Con `OP-10937` (Clara), consulta la factibilidad (`no`), pasa a «Calificado» y se **detiene con un 422** y el motivo: «No se pasa a «Factibilidad confirmada» sin factibilidad confirmada: la dirección debe tener cobertura.» Y con el vendedor equivocado (`tadeo`, de Las Acacias, no `octavio`, de Los Robles), el CRM contesta que esa oportunidad no existe en su zona: quien vende solo ve lo suyo.

## Disponibilidad de equipos en el ERP y de citas en la agenda de campo

Que la red llegue no basta: hay que tener **con qué** instalar y **cuándo**. Son dos consultas más, a otros dos sistemas.

**Equipos.** El stock de ONT (el equipo que se instala en la casa y recibe la fibra), decodificadores de televisión y puntos de acceso de Wi-Fi en malla es del **ERP** (*Enterprise Resource Planning*, el sistema que lleva el inventario, el pedido y la factura de la empresa; su curso es [«ERP: el sistema que lleva la empresa»](https://aaramirez.github.io/sistemas-erp/temario.html)). El CRM pregunta, no guarda existencias. En el proyecto, el simulador del inventario hace también de ERP y de agenda de campo, para no levantar más servicios: ahí viven `GET /equipos` y `GET /citas`. La primera responde, por ejemplo, 38 ONT A-210, 24 B-310, 6 C-120, 31 decodificadores y 17 puntos de acceso de malla. Un producto con televisión necesita decodificador; con malla, dos puntos de acceso, y si falta uno de esos equipos, el servicio de internet se puede instalar pero la televisión espera.

**Citas.** La **agenda de campo** (el sistema que sabe qué técnicos tienen turno y en qué franja; el detalle está en el curso de [Gestión de servicio en campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/02-tipos-de-orden.html)) responde con franjas libres por zona: `GET /citas?zona=ACA-1` devuelve, para cada día hábil, las horas disponibles, por ejemplo el martes 1 de diciembre de 2026 a las 9, 11, 14 y 16 horas. Las franjas son de lunes a sábado: el domingo no se instala. Con eso el vendedor puede decir «el martes a las 9» en vez de «pronto».

Los sistemas de gestión llaman a esto **disponible para prometer** (*available to promise*, ATP): lo que hay hoy, menos lo ya comprometido, y que se puede ofrecer con una fecha. El CRM lo muestra, pero la existencia real se descuenta cuando el pedido llega al ERP, no al consultar. Por eso, igual que con el puerto, la respuesta es una foto de un momento: se vuelve a consultar al cerrar la venta.

*Diagrama: **La consulta completa de factibilidad y disponibilidad.** Cinco participantes: el vendedor (o la web), el CRM, el inventario de red del OSS, el ERP y la agenda de campo. ① El vendedor elige `DIR-ACA-14-214` de la lista. ② El CRM pregunta al inventario `GET /factibilidad/DIR-ACA-14-214`. ③ Responde cobertura «si», caja `NAP-ACA-14` y 9 puertos libres. ④ El CRM pregunta al ERP por los equipos. ⑤ El ERP responde con las existencias de ONT y decodificadores. ⑥ El CRM pregunta a la agenda por las citas de la zona `ACA-1`. ⑦ La agenda responde con las franjas libres del martes 1 de diciembre. ⑧ El CRM responde «sí» al vendedor y guarda la factibilidad. A la derecha, las tres preguntas que resuelve la consulta: si llega, si hay con qué y si hay cuándo. Abajo, un recordatorio: una consulta no reserva nada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-diagrama-4))

> **Laboratorio interactivo: ¿Llega la fibra?**
>
> Escribe una dirección de Las Acacias (o elige un ejemplo, o toca una casa en el mapa) y avanza paso por paso: el texto se normaliza, se elige de la lista, se mira la zona, se pregunta por el puerto de la caja, por los equipos en bodega y por las citas. Prueba una dirección de Los Robles o de El Mirador y mira cómo el «no» corta el recorrido, y mueve el deslizador de las ventas ya reservadas hasta llenar la caja. Es el mapa de Las Acacias con Los Robles al este, con las casas de `datos/direcciones.csv`.
>
> Las 932 casas y sus coordenadas son las de `datos/direcciones.csv` del proyecto; los puertos libres salen de `datos/cuentas.csv` (16 puertos por caja, menos los clientes activos); la bodega y las citas son las del simulador `servicios/inventario.py` (citas desde el 1 de diciembre de 2026). La consulta real la hace el simulador: aquí se repite en el navegador con los mismos datos.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-lab-1

## Qué ve el vendedor y qué ve el cliente en la web

La respuesta del inventario es una sola, pero a cada persona se le muestra una versión distinta, según lo que necesita para decidir.

**El vendedor** (Tadeo, Berta, Andrés en la tienda, Octavio en Los Robles) necesita el detalle para cotizar y prometer: la caja, los puertos libres, los equipos y la primera cita. Y debe poder iniciar la acción siguiente, ya sea «Cotizar» o «Anotar en la lista de espera». En el CRM, además, **ve solo su zona**: Octavio ve Los Robles, Villa Sol y El Mirador; Tadeo, las manzanas 1 a 16; Berta, las 17 a 32. Es el permiso por zona que se estudia en el [capítulo 20](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html).

**El cliente en la web** (Carmen frente a la página `/cobertura`) necesita la conclusión y el siguiente paso: «Llega la fibra, elige tu plan» o «Todavía no llegamos, déjanos tus datos». No necesita saber que la caja se llama `NAP-ACA-14` ni que le quedan 9 puertos: ese dato es interno, puede cambiar mientras la persona lee y, mostrado, puede convertirse en una promesa («me dijeron que había 9») o en información para la competencia sobre dónde está lleno el servicio.

*Diagrama: **La misma consulta, dos pantallas.** Una tabla de tres filas, una por cada respuesta del inventario («sí», «no» y «todavía no»), y tres columnas. En la primera, el JSON que responde el inventario. En la segunda, lo que ve el vendedor en el CRM: con «sí», la caja `NAP-ACA-14`, los 9 puertos libres, los equipos y la cita, con el botón «Cotizar»; con «no» o «todavía no», la zona, el motivo y el botón «Anotar en la lista de espera». En la tercera, lo que ve el cliente en la web: con «sí», que llega la fibra y que elija su plan; con «no», que todavía no llegan y que deje sus datos; con «todavía no», que se está construyendo la red y que se le avisará.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-diagrama-5))

> **Laboratorio interactivo: La misma consulta, dos pantallas**
>
> Elige una de las tres respuestas (la de Carmen en Las Acacias, la de Clara en Los Robles o la de El Mirador) y mira, lado a lado, la ficha del vendedor y la página del cliente. Marca «avísame» como cliente y mira qué queda guardado en el CRM; intenta pasar la oportunidad de «Calificado» a «Factibilidad confirmada» y mira cuándo el CRM lo rechaza; y enciende el detalle interno en la web para ver por qué no conviene mostrarlo.
>
> Los tres casos son del proyecto: Carmen y su dirección `DIR-ACA-14-214` (9 puertos libres en la caja), Clara y `DIR-ROB-03-045` (lista de espera `LE-0089`) y una casa de El Mirador, `DIR-MIR-03-030`. La oportunidad de Carmen, `OP-10412`, es el prospecto duplicado que el CRM nunca fusionó con su compra (`OP-10413`, ganada): aquí sirve de ejemplo de un prospecto con red. Se supone que ya está en «Calificado». El rechazo al pasar a «Factibilidad confirmada» es el mismo mensaje que devuelve `PUT /oportunidades/{id}/etapa` con el código 422.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-lab-2

## Cuando la respuesta es «no» o «todavía no»: no perder al prospecto

Un «no» a secas es la peor respuesta posible: el interesado se va y el operador pierde dos cosas, la venta de hoy y un dato valioso, **dónde hay demanda**. La regla de este capítulo es que **un «no» también se guarda**, y se guarda con tres cosas:

1. **El motivo.** Hay cuatro, y cada uno tiene un dueño y una acción distinta: *sin red* (la zona no tiene fibra: va a la lista de espera de la zona), *sin puerto* (hay red pero la caja está llena: aviso a la planta para ampliarla), *sin equipo* (se vende y se avisa la espera) y *sin cita* (se vende y se ofrece la semana siguiente).
2. **La zona y la dirección**, con su identificador, para poder contarlos después: cuántos interesados hay en Los Robles es una pregunta que solo se contesta si cada «no» quedó guardado con su dirección.
3. **El permiso de avisar.** Sin permiso, no hay a quién escribirle cuando llegue la red. Se le pide en ese momento, con el canal y el propósito explícitos; cómo se registra y cómo se respeta está en el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html).

La **lista de espera** (*waitlist*) del [capítulo 5](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html) guarda justo eso: la dirección, el plan de interés y el permiso de avisar. En los datos del curso hay 148 anotados, 112 de ellos en Los Robles. Uno es Clara Vargas, anotada el 14 de octubre de 2026 con la oportunidad `OP-10937` y la anotación `LE-0089`. También el primer contacto de Carmen es un caso de esto: Las Acacias se encendió en noviembre de 2025, y cuando Carmen consultó la cobertura el sábado 15, la red del barrio recién se estaba estrenando, así que lo que quedó fue su correo y un «avísame cuando pueda contratar». De esa demanda salió la venta del 3 de diciembre, `OP-10413`, que la web no unió a este prospecto (`OP-10412`), por lo que el prospecto sigue «Nuevo».

*Diagrama: **Lo que se guarda con un «no».** Una oportunidad de Los Robles, `OP-10937`, con su factibilidad en «no» y a su lado tres recuadros: el motivo (sin red en la zona), la zona (`ROB`, con la dirección `DIR-ROB-03-045`) y el permiso de avisar (sí/no). Del permiso en «sí» sale una flecha hacia la lista de espera (`LE-0089`) y, más adelante, hacia la campaña que avisa cuando llega la red. Con el permiso en «no», el prospecto se queda en el CRM pero sin anotación en la lista: no hay a quién avisarle.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html#04-diagrama-6))

## En cualquier empresa: hay stock, hay técnico, llegamos a esa ciudad

La factibilidad no es de las telecomunicaciones: toda empresa que vende algo que hay que entregar o instalar se hace las mismas tres preguntas.

| Empresa | ¿Llegamos? | ¿Hay con qué? | ¿Hay cuándo? |
|---|---|---|---|
| Paneles solares | ¿Instalamos en esa ciudad? ¿El techo es apto? | ¿Hay paneles e inversor en bodega? | ¿Hay cuadrilla esta semana? |
| Seguros | ¿Aseguramos ese tipo de riesgo en esa zona? | ¿Hay un producto y un agente habilitados? | ¿Cuándo empieza la cobertura? |
| Cursos | ¿Hay sede o modalidad para esa ciudad? | ¿Hay cupo en el grupo? | ¿Cuándo es la próxima cohorte? |
| Muebles | ¿Hay ruta de entrega a esa dirección? | ¿Hay stock del modelo y del color? | ¿Cuándo sale el camión? |

En todas, el CRM no es dueño de la respuesta: la pregunta a quien sí lo es, la muestra y guarda lo que contestó, con el motivo cuando es un «no».

> **Un caso real.** Un operador de fibra hasta la casa (**FTTH**, *Fiber To The Home*) de la región mostraba en su web un mapa de cobertura por barrios. Los vendedores cotizaban a cualquiera que estuviera dentro del mapa, y varias instalaciones se cancelaban en el último momento porque la caja de la manzana no tenía puertos libres. Cuando el operador conectó el formulario al inventario de red y exigió la consulta de la caja antes de pasar a la cotización, esas cancelaciones se volvieron «no» tempranos con su motivo, y la planta empezó a recibir una lista de cajas llenas para ampliar. La lección: el mapa decía dónde llegaba la red, no dónde cabía un cliente más.

Lo que te llevas: **no se promete lo que no se puede entregar: la factibilidad se consulta antes de cotizar, y un «no» también se guarda.**

### Pruébate

- **¿Qué cuatro preguntas hace el CRM antes de cotizar, y en qué orden?**
  Respuesta: Si hay red en la zona, si hay puerto libre en la caja, si hay equipos en bodega y si hay cita de instalación. Se hacen en ese orden, y cada «no» corta el recorrido con su consecuencia.
- **¿Por qué se guarda el identificador de la dirección y no el texto que escribió la persona?**
  Respuesta: Porque el texto no se puede comparar ni consultar: «Los Sauces, mz. 14, c 214» y «los sauces manzana 14 casa 214» son la misma casa pero cadenas distintas. El identificador (`DIR-ACA-14-214`) permite preguntarle a la red, dibujar la casa en el mapa y detectar dos prospectos en la misma dirección.
- **¿Por qué la coincidencia difusa exige que los números de manzana y de casa sean iguales?**
  Respuesta: Porque un error de una letra se perdona sin riesgo, pero un error de un dígito apunta a otra casa, con otra caja y otra familia: sin la regla, el script resolvió la casa 241 (que no existe en esa manzana) como la 210.
- **La casa de un cliente cae dentro del polígono con red. ¿Se le puede vender seguro?**
  Respuesta: No todavía. El mapa dice dónde llega la red, no si la caja tiene un puerto libre; eso lo dice el inventario, y además una consulta no reserva nada: el puerto se asegura al reservar.
- **¿Por qué la web no muestra al cliente la caja ni los puertos libres, aunque el CRM los conozca?**
  Respuesta: Porque son datos internos que cambian en minutos, pueden convertirse en una promesa que no se cumple y dicen a la competencia dónde está lleno el servicio. Al cliente le basta la conclusión y el siguiente paso.
- **¿Qué se guarda cuando la respuesta es «no» y para qué?**
  Respuesta: El motivo, la zona con la dirección y el permiso de avisar. Con eso el interesado entra a la lista de espera, la demanda se puede contar por zona y se le puede avisar cuando llegue la red.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distancia de Levenshtein y cómo mide cuánto se parecen dos textos?
   Pista: busca «distancia de edición Levenshtein» y mira cómo se pasa de «Sauses» a «Sauces».
2. ¿Qué es el cierre convexo (*convex hull*) de un conjunto de puntos y por qué sirve para dibujar un polígono de cobertura aproximado?
   Pista: busca «convex hull ejemplo con una banda elástica».
3. ¿Qué es la licencia ODbL de los datos de OpenStreetMap y qué obliga a hacer a quien los usa?
   Pista: busca «ODbL attribution share-alike OpenStreetMap».
4. ¿Qué diferencia hay entre geocodificar (dirección a coordenadas) y geocodificar de forma inversa, y para qué sirve la segunda?
   Pista: busca «reverse geocoding».
5. ¿Qué significan «WGS 84» y «grados decimales», y por qué un punto con latitud y longitud no es lo mismo que un punto en metros?
   Pista: busca «WGS 84 EPSG:4326».

### Para saber más

- [Factibilidad, reserva y asignación de recursos, capítulo 5 del curso OSS](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html) · lectura
- [Inventario y factibilidad, capítulo 5 del curso de Arquitectura de sistemas](https://aaramirez.github.io/arquitectura-de-sistemas-telco/05-inventario-y-factibilidad.html) · lectura
- [Política de uso de Nominatim (OpenStreetMap)](https://operations.osmfoundation.org/policies/nominatim/) · referencia
- [Shapely: manual de geometrías en Python](https://shapely.readthedocs.io/en/stable/manual.html) · referencia
- [Formato GeoJSON (RFC 7946, Request for Comments: documento de estándares de Internet)](https://datatracker.ietf.org/doc/html/rfc7946) · referencia
