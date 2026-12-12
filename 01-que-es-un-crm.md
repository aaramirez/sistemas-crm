---
titulo: "Qué es un CRM y de qué está hecho"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 01 de 21"
url: https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un CRM y de qué está hecho

*Cuando una empresa tenía diez clientes, los conocía de memoria. Con diez mil necesita un sistema que se acuerde por ella. Este capítulo presenta el CRM, sus seis objetos y el proyecto de código que usará el resto del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html.

Este capítulo resuelve el problema de fondo de Fibra Ejemplo: la empresa vende internet por fibra en el barrio Las Acacias y, hoy, lo que sabe de cada cliente está repartido en la cabeza de sus vendedores, en una hoja de cálculo de marketing y en los correos de atención. Antes de arreglarlo hay que entender qué es un CRM y de qué está hecho.

## La libreta del tendero: conocer a cada cliente cuando son diez y cuando son diez mil

> **Imagínalo así.** En la tienda de la esquina, el tendero sabe que doña Marta lleva dos litros de leche los lunes, que el hijo de Pedro paga siempre «el viernes» y que a la señora del quinto piso no se le puede fiar. No necesita ningún sistema: tiene la libreta de fiados y la memoria. Cuando el negocio crece y entran tres empleados, la libreta ya no alcanza, porque lo que sabe uno no lo sabe el otro. Un CRM es esa libreta, hecha para que la usen cien personas a la vez y para que no se pierda cuando alguien renuncia.

**CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) es el sistema donde una empresa guarda **quién es** cada cliente o interesado, **qué se habló** con él, **qué se le ofreció** y **qué falta resolver**. Lo importante no es el programa sino la idea: que la memoria de la relación pertenezca a la empresa y no a una persona.

El problema aparece por tamaño. Con diez clientes, la memoria alcanza. Con cien, una hoja de cálculo todavía sirve si una sola persona la llena. Con mil, y varias personas hablando con el mismo cliente por canales distintos, empiezan las preguntas que nadie sabe contestar: ¿ya le escribió alguien?, ¿qué se le prometió?, ¿es la misma Carmen que llamó la semana pasada?

*Diagrama: **Cuándo alcanza la memoria y cuándo no.** Cuatro columnas según el número de clientes: diez, cien, mil y diez mil. Debajo de cada una, qué usa la empresa para recordar (la cabeza del tendero, una libreta, una hoja de cálculo compartida, un CRM) y qué pregunta empieza a quedar sin respuesta: «¿cómo se llama el hijo?», «¿qué le debo?», «¿quién le escribió ayer?», «¿cuántos clientes se van cada mes y por qué?». La flecha de abajo marca que el salto no es de comodidad: a partir del tercer escalón, varias personas atienden al mismo cliente y nadie ve la historia completa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html#01-diagrama-1))

## Las tres caras del CRM: vender, hacer marketing y atender

Un CRM sirve a tres áreas que antes trabajaban cada una con su propia lista:

- **Ventas:** a quién llamar hoy, en qué paso va cada negocio y cuánto se espera vender este mes.
- **Marketing:** quiénes son los interesados, de qué anuncio vinieron y a quién enviarle qué mensaje.
- **Atención al cliente:** quién es la persona que llama, qué problemas tuvo antes y cuánto lleva esperando.

Los analistas suelen clasificar lo que hace un CRM en tres tipos, que conviene reconocer porque los proveedores los usan para describir sus productos:

- **CRM operativo** (*operational CRM*): el que se usa todos los días para trabajar. Registra la llamada, mueve el negocio de etapa, abre el caso. Es el corazón.
- **CRM analítico** (*analytical CRM*): el que mira lo guardado para sacar conclusiones. ¿Qué canal trae los clientes que más duran?, ¿quiénes están por irse? Los capítulos de medición y de puntajes del curso son de esta cara.
- **CRM colaborativo** (*collaborative CRM*): el que hace que las áreas compartan lo que saben del cliente: que ventas vea el reclamo abierto antes de ofrecerle una mejora, y que atención vea qué se le prometió al vender.

*Diagrama: **Una matriz de tres por tres.** Las columnas son las áreas (ventas, marketing, atención) y las filas, los tres tipos de CRM (operativo, analítico, colaborativo). En cada casilla, un ejemplo de Fibra Ejemplo: Andrés mueve una oportunidad a «Propuesta» (ventas, operativo); Mariana compara el costo por prospecto de cada campaña (marketing, analítico); Lucía ve en la ficha que el cliente tiene una oferta pendiente antes de contestarle (atención, colaborativo). La casilla del centro, marketing operativo, es la lista de interesados a la que se le manda un correo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html#01-diagrama-2))

## Historia y mercado: del Rolodex a Siebel y a la nube

La idea es vieja y la tecnología fue cambiando de lugar:

- **1956: el Rolodex.** Un fichero giratorio de tarjetas, inventado en Nueva York, que se volvió el símbolo del vendedor que «tiene sus contactos». Su virtud era que cada tarjeta se podía sacar y consultar; su límite, que solo la leía quien tenía el fichero.
- **1987: ACT!.** Pat Sullivan y Mike Muhney lanzan una agenda de contactos para computadora personal: el Rolodex hecho programa.
- **1993: Siebel Systems.** Tom Siebel funda una empresa que vende el primer producto de CRM completo para grandes compañías: seguimiento de ventas, marketing y servicio en un mismo sistema, instalado en servidores propios.
- **1999: Salesforce.** Marc Benioff y sus socios fundan Salesforce con una idea que entonces sonaba rara: el CRM como servicio en Internet, que se alquila por usuario y por mes y se usa desde el navegador, sin instalar nada. Su eslogan, «el fin del software», se volvió famoso.
- **2004 a 2006: la competencia crece.** SugarCRM publica el primer CRM de código abierto (2004); Oracle anuncia en 2005 la compra de Siebel por unos US$5.800 millones y la cierra en 2006; HubSpot nace en 2006 con software de marketing por Internet, al que años después le suma un CRM gratuito.
- **Después: la nube lo gana todo.** Microsoft había lanzado su CRM en 2003 y, en 2016, lo reunió con su programa de gestión de la empresa (el ERP, que se explica más abajo) bajo el nombre Dynamics 365. En 2013 aparece SuiteCRM, una bifurcación libre del código abierto de SugarCRM cuando esta dejó de publicarlo; Odoo (llamado TinyERP en 2005 y OpenERP en 2008) toma su nombre actual en 2014; y en 2023 nace Twenty, un CRM de código abierto moderno.

*Diagrama: **Setenta años de libreta a nube.** Una línea del tiempo con las fechas del texto: 1956 Rolodex, 1987 ACT!, 1993 Siebel, 1999 Salesforce, 2004 SugarCRM, 2005 y 2006 la compra de Siebel por Oracle y el nacimiento de HubSpot, 2013 SuiteCRM, 2016 Dynamics 365 y 2023 Twenty. Arriba de la línea, los productos comerciales; abajo, los de código abierto. Los colores marcan dónde vive el programa: una tarjeta en un escritorio, una computadora personal, un servidor propio, la nube.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html#01-diagrama-3))

Hoy el mercado tiene tres grupos, y aquí se nombran solo como **ejemplos públicos**, sin recomendar ninguno:

| Grupo | Ejemplos | Cómo se paga |
|---|---|---|
| Comerciales en la nube | Salesforce, HubSpot, Microsoft Dynamics 365, Zoho CRM | Por usuario y por mes |
| Código abierto | Odoo Community, SuiteCRM, Twenty | El código es libre; se paga el alojamiento y quien lo configure |
| A la medida | Un servicio propio, como el del capítulo 21 | Se paga a quien lo construye y a quien lo mantiene |

Los precios, los planes y los límites de cada producto cambian cada año. Para decidir, mira siempre la página oficial de cada uno; el capítulo 20 vuelve sobre la decisión de comprar, alquilar o construir.

## Lo que no es un CRM

Un CRM no lo hace todo, y la confusión más cara es esperar que lo haga. El CRM es dueño del **cliente comercial**: quién es, de dónde vino, qué se habló y qué se le ofreció. Otras cosas viven en otros sistemas:

- **El pedido, la factura, el inventario y la contabilidad** viven en el **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa). El curso [«ERP: el sistema que lleva la empresa»](https://aaramirez.github.io/sistemas-erp/temario.html) los explica. Cuando se gana una venta, el CRM se la entrega al ERP y ahí termina su trabajo; los estados vuelven después.
- **La red y la orden de servicio** viven en el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación). El CRM le pregunta si la fibra llega a una dirección, pero no sabe cuántos puertos tiene una caja. Está en el curso [OSS](https://aaramirez.github.io/oss/temario.html).
- **La facturación y los cobros de un operador** viven en el **BSS** (*Business Support Systems*, sistemas de soporte al negocio), y el curso [BSS](https://aaramirez.github.io/bss/03-crm.html) muestra el CRM desde adentro del operador, con la persona, el cliente, la cuenta de facturación y el servicio.

*Diagrama: **El CRM y sus vecinos.** En el centro, el CRM de Fibra Ejemplo con lo que es suyo: cuentas, contactos, prospectos, oportunidades, actividades y casos. A la izquierda, de donde vienen los interesados: la web, los anuncios, WhatsApp y las tiendas. A la derecha, los sistemas a los que les entrega o les pregunta: el ERP (pedido, factura, saldo, inventario), el OSS (factibilidad, orden de servicio) y la fuerza de campo (la visita). Cada flecha lleva una etiqueta con el dato que viaja. La frontera entre el CRM, resaltado, y los tres sistemas de la derecha es la de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html#01-diagrama-4))

Una regla práctica: **si el dato dice cuánto se debe, cuánto cuesta o dónde está la fibra, no es del CRM; si dice quién es, qué se habló y qué se le ofreció, sí.** El mapa completo de sistemas de un operador está en [Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/03-canales-y-crm.html), donde el CRM es dueño del cliente, los prospectos, la demanda sin cobertura, los casos y las interacciones.

Fuera de un operador pasa igual. En una empresa de paneles solares el CRM sabe quién pidió la cotización; el ERP, qué paneles hay en bodega y cuánto se facturó. En una aseguradora, el CRM sabe quién preguntó por un seguro de auto; la póliza vive en el sistema de pólizas.

## Cuenta y contacto: la organización y las personas que hablan por ella

Los dos objetos más básicos de cualquier CRM son:

- La **cuenta** (*account*): la organización o el hogar al que se le vende. Es la que tiene un plan, una dirección y una historia de pagos. En Fibra Ejemplo, la cuenta 48214 es la casa 214 de Las Acacias.
- El **contacto** (*contact*): una persona que habla por una cuenta. Carmen Díaz es la contacto de la cuenta 48214; en una empresa, una misma cuenta tiene muchos: el dueño, la contadora, el encargado de sistemas.

La relación entre ambos es de **uno a muchos**: una cuenta tiene varios contactos, y cada contacto pertenece, a lo sumo, a una cuenta. Esto importa más de lo que parece:

- En un **hogar** casi siempre hay un solo contacto, y cuenta y persona parecen lo mismo. Pero ya aparece el caso de la hija que llama para pedir un cambio de plan o del esposo que contesta cuando se instala: son dos personas de la misma cuenta.
- En una **empresa**, la distinción es obligatoria. La Farmacia Las Acacias es una cuenta; quien contrata, quien paga y quien llama cuando falla Internet pueden ser tres personas distintas. La Torre Acacias, un edificio con cuarenta departamentos, tiene todavía más: la junta de condominio, la constructora y el administrador.

Un contacto puede existir **sin cuenta todavía**: es la persona que preguntó, pero no compró. En los datos del curso, 964 de los 1.199 contactos son así.

## Prospecto, oportunidad, actividad y caso: el interés, el negocio, lo que se hizo y lo que hay que resolver

Los otros cuatro objetos cuentan la historia que ocurre alrededor de la cuenta y el contacto:

- El **prospecto** (*lead*): una persona que mostró interés, pero todavía nadie sabe si se le puede vender ni si quiere comprar. Dejó su correo en la web o preguntó por WhatsApp.
- La **oportunidad** (*opportunity*): un negocio concreto, con un producto, un monto y una etapa. Cuando se confirma que el prospecto tiene interés real y que se le puede vender, se vuelve oportunidad. Termina en **ganada** o **perdida**.
- La **actividad** (*activity*): algo que se hizo: una llamada, un mensaje, una visita, un cambio de etapa. Las actividades ordenadas por fecha forman la historia del cliente.
- El **caso** (*case*, a veces *ticket*): algo que hay que resolver. El cliente dice que no tiene internet y, mientras no se resuelva, el caso está abierto.

**Seis objetos, cinco tablas.** Prospecto y oportunidad se cuentan como dos objetos porque son dos momentos distintos del mismo interés, pero casi todos los CRM los guardan como **un solo registro con un tipo**. Odoo lo hace con la tabla `crm.lead`, que tiene un campo que dice si el registro es `lead` u `opportunity`; en el proyecto de este curso la tabla `oportunidades` tiene una columna `tipo` con `prospecto` u `oportunidad`. Cuando el prospecto se califica, el registro no se copia: solo cambia su tipo, y conserva toda su historia, el origen del anuncio incluido.

*Diagrama: **Los seis objetos y cómo se unen.** Cinco cajas: cuenta, contacto, prospecto y oportunidad (una caja partida en dos con la etiqueta «mismo registro, otro tipo»), actividad y caso. Las líneas llevan su cardinalidad: una cuenta tiene muchos contactos (1 a N); un contacto tiene muchos prospectos u oportunidades; una oportunidad ganada crea una cuenta (si es nueva) o se cuelga de la que ya existe; una cuenta tiene muchos casos; y una actividad cuelga de un contacto, de una cuenta o de una oportunidad. A la derecha, con tipografía chica, el ejemplo de Carmen: la cuenta 48214, su contacto, su oportunidad ganada de Hogar 500 + Voz y su caso de la luz roja.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html#01-diagrama-5))

Un ejemplo con los datos del curso. Carmen deja su correo en la web: nace un **contacto** (`C-000001`) y un **prospecto** (`OP-10412`). En un CRM que la reconoce, un vendedor la califica y el prospecto se vuelve **oportunidad**; cuando ella contrata, la oportunidad queda **ganada** y nace una **cuenta**, la 48214. En nuestros datos pasó otra cosa: la web no la reconoció al comprar, nació una oportunidad nueva, `OP-10413` (ganada, con el contacto `C-000003`), y `OP-10412` se quedó en «Nuevo» sin fusionarse; el [capítulo 2](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) explica por qué. Cada llamada o mensaje queda como **actividad**. Meses después, la luz de su equipo se pone roja y escribe por WhatsApp: se abre el **caso** `CS-20465`. Cinco objetos, una sola persona.

Ahora arma tú el modelo y mira qué preguntas del negocio se vuelven posibles.

> **Laboratorio interactivo: Arma el modelo**
>
> Cinco objetos y ocho relaciones posibles entre ellos. Activa las relaciones una por una con las casillas y mira en el diagrama cómo se dibujan las líneas. A la derecha hay diez preguntas de negocio de Fibra Ejemplo: se encienden cuando el modelo tiene el camino que hace falta para contestarlas. Prueba a dejar el modelo sin la relación entre oportunidad y contacto y mira cuáles de las diez dejan de poder contestarse.
>
> Las líneas punteadas son relaciones posibles; las gruesas, las que tu modelo tiene. Una pregunta se contesta cuando existe algún camino de relaciones entre los objetos que nombra.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html#01-lab-2

## Campos personalizados, objetos propios y el costo de crear demasiados

Ningún CRM viene con los campos justos para una empresa. Fibra Ejemplo necesita saber la **manzana**, la **caja NAP** (*Network Access Point*, la caja pequeña de la calle donde la fibra se reparte a unas pocas casas), si el cliente tiene **televisión** y desde qué **campaña** llegó. Por eso todos permiten agregar:

- **Campos personalizados** (*custom fields*): una columna más en un objeto. En Odoo, los que crea un usuario llevan el prefijo `x_`; en Salesforce, el sufijo `__c`.
- **Objetos propios** (*custom objects*): una tabla más. Un proveedor de fibra puede agregar el objeto «Dirección» o «Instalación»; una empresa de seguros, «Póliza».

Es una buena idea con un costo que se subestima. Cada campo nuevo es:

- **Algo que alguien tiene que llenar.** Si el vendedor ve cuarenta campos obligatorios, llena basura para poder guardar, y los reportes se llenan de «N/A».
- **Algo que alguien tiene que mantener.** Cuando se cambia el catálogo de planes, hay que revisar todos los campos que lo mencionan.
- **Algo que complica los cambios de versión** y la migración a otro sistema.

Una regla práctica que usan los administradores: **un campo se crea cuando hay una decisión que depende de él.** Si nadie va a filtrar, puntuar, enrutar o medir con ese dato, no vale la pena pedirlo. Cómo se diseñan las tablas y sus relaciones a fondo está en el curso [Bases de datos](https://aaramirez.github.io/bases-de-datos/); el capítulo 20 vuelve sobre el gobierno de los campos.

Y aplica en cualquier empresa: una tienda de muebles agregará «material» y «medida del espacio»; una escuela, «nivel» y «horario»; una empresa de paneles solares, «consumo mensual en kWh» y «tipo de techo». El modelo base es el mismo y lo propio se agrega encima.

## Fibra Ejemplo: un proveedor que vende con hojas de cálculo y pierde clientes entre correos y mensajes

Para el resto del curso, Fibra Ejemplo es un proveedor de internet por fibra con unos cien mil clientes en tres ciudades, que acaba de encender Las Acacias: un barrio de 512 casas. Hoy vende así:

- **Marketing** (Mariana Lozano) tiene una hoja con los correos que dejó la gente en la web y los anuncios.
- **Las tiendas** (Andrés) anotan en un cuaderno a quien pregunta por los planes.
- **Contacto Uno**, el centro de contacto que atiende las llamadas, tiene su propio sistema de llamadas, y sus agentes (Lucía, entre ellos) anotan cada contacto sin ver lo que marketing o ventas ya hablaron.
- **Ventas** lleva sus negocios en la cabeza y en un chat de WhatsApp.

Nada de esto es raro: es como empieza casi cualquier empresa. El costo se ve en un caso que repetiremos todo el curso.

> **Laboratorio interactivo: Un día en Fibra Ejemplo sin CRM**
>
> Carmen, una vecina de Las Acacias, pregunta tres veces por tres canales: un formulario de la web (llegó de un anuncio), una llamada y la compra en la web. Avanza paso a paso con «Siguiente». En cada paso verás quién la atiende, qué sabe y qué anota. Con el interruptor «Sin CRM / Con CRM» repite el recorrido y compara cuántas fichas quedan y qué se pierde en cada una. En «Con CRM» decides tú, canal por canal, si se busca antes de crear la ficha, y ves cómo el CRM solo no evita los duplicados.
>
> Los datos del recorrido de Carmen son los del proyecto del curso. Cambia de modo en cualquier paso: el recorrido se mantiene. En «Con CRM» decides tú si cada canal busca antes de crear.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html#01-lab-1

La primera vez que Carmen deja su correo, nace una ficha. Cuando llama, quien contesta no la ve (el correo estaba en otro sistema y esta vez solo tiene el celular), y nace otra. Cuando compra, el sistema no la reconoce y nace una tercera. Para la empresa son tres personas distintas; para ella, una sola que está esperando. Cuando un cliente descubre que le preguntan por tercera vez lo mismo, no se queja del sistema: se va con quien lo conozca. Por qué ocurre aun con un CRM, y cómo se evita, es el tema del [capítulo 2](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html).

> **En la práctica.** Si trabajas en ventas, pregúntate dónde vive hoy tu lista de negocios y qué pasa con ella el día que te vas de vacaciones. Si trabajas en marketing, mira cuántos de los interesados que consiguió una campaña llegaron a una persona que supiera de dónde venían. En atención, cuántas veces al día preguntas «¿ya había hablado con nosotros?». En finanzas, cuánto de lo que se factura vuelve a las personas que lo vendieron. Las respuestas dicen si tu empresa ya necesita un CRM y qué parte del curso te toca más de cerca.

### El proyecto del curso: crm-ejemplo

Para que los conceptos se puedan tocar, el curso trae un CRM pequeño de verdad, `crm-ejemplo`, escrito en Python con **FastAPI** (un marco para escribir **APIs**, *Application Programming Interface*: las puertas por las que un programa le pide cosas a otro) y **SQLite** (una base de datos de un solo archivo). Sirve para entender qué hay dentro de los CRM comerciales: su modelo imita al de Odoo, con prospecto y oportunidad como un solo registro. Tiene cuatro partes:

- `datos/`: un año inventado de Fibra Ejemplo, de noviembre de 2025 a la fecha de corte, el 30 de noviembre de 2026, con 233 cuentas, 1.199 contactos, 1.198 oportunidades, 6.480 actividades y 607 casos.
- `crm/`: el CRM pequeño (el capítulo 21 lo explica entero).
- `servicios/`: simuladores del inventario de red, del ERP y de WhatsApp.
- `capNN/`: la solución de la práctica de cada capítulo.

No necesita Docker ni cuentas; todo corre en tu computadora. **Este es el único capítulo que explica cómo instalarlo**: los demás se apoyan en estos pasos y en el `README.md` del proyecto. Las secciones con código llevan al inicio una nota para quien no programa; esta práctica la puedes leer y mirar su salida sin escribir nada.

### Práctica (en la terminal): Instala crm-ejemplo y lee su modelo

Vas a descargar el proyecto, cargar sus datos en una base y mirar los seis objetos tal como están guardados. Necesitas Python 3.11 o más nuevo. Descarga `https://aaramirez.github.io/sistemas-crm/crm-ejemplo.zip`, descomprímelo y abre una terminal en la carpeta `crm-ejemplo`. *Esta sección tiene código; si no programas, lee los pasos y la salida y salta al laboratorio.*

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
```

Con el entorno activado, instala las dependencias, carga los datos en la base (`crm.db`) y mira el resumen:

```
python -m pip install -r requirements.txt
python -m crm.cargar
python -m crm.resumen
python -m cap01.modelo
python -m cap01.modelo 48214
```

1. `crm.cargar` crea `crm.db` con los **CSV** (*Comma-Separated Values*, archivos de texto con una fila por registro y los valores separados por comas) de `datos/`; `crm.resumen` imprime los conteos y las cifras principales.
2. `cap01.modelo` cuenta los objetos y separa los registros por su tipo.
3. `cap01.modelo 48214` muestra todo lo que el CRM sabe de la cuenta de Carmen: contactos, oportunidades, casos y actividades.
4. Abre `crm/esquema.sql` en un editor y busca la tabla `oportunidades`: la columna `tipo` y la columna `etapa`.

La salida de `cap01.modelo` es esta:

```
Los objetos del CRM y cuántos registros tiene cada uno
  cuenta                      233  la organización a la que se le vende: un hogar o una empresa
  contacto                   1199  una persona que habla por una cuenta (o aún por ninguna)
  prospecto u oportunidad    1198  el interés y el negocio: un solo registro con un tipo
  actividad                  6480  lo que se hizo: una llamada, un mensaje, un cambio de etapa
  caso                        607  lo que hay que resolver: un reclamo o una solicitud

Prospecto y oportunidad son la misma tabla, con un tipo distinto:
  tipo = oportunidad    704 registros
  tipo = prospecto      494 registros

Contactos sin cuenta: 964 (prospectos y fichas sueltas que todavía no compraron)
```

**Qué observar:** que prospecto y oportunidad son el mismo registro con un tipo distinto, como `crm.lead` en Odoo (puedes comprobarlo con su API externa (la interfaz que ofrece para que otros programas lo lean y lo modifiquen; está documentada en `https://www.odoo.com/documentation/18.0/developer/reference/external_api.html`), en un Odoo propio; este curso no lo instala). Que hay 964 contactos sin cuenta: gente que preguntó y no compró. Y que de Carmen el CRM solo muestra **una** ficha con cuenta y un solo contacto (`C-000003`): las otras dos, `C-000001` y `C-000002`, existen sueltas. El capítulo siguiente trata de ellas.

Para levantar el CRM como servicio (lo piden los capítulos siguientes) abre otra terminal con el entorno activado y escribe `python -m crm.api`: queda escuchando en el puerto 8100, y su documentación interactiva está en `http://127.0.0.1:8100/docs`. El `README.md` del proyecto explica los demás servicios y la cabecera `X-Usuario` que identifica quién llama.

> **Un caso real.** Un operador de fibra hasta la casa (**FTTH**, *Fiber To The Home*) de la región tenía los prospectos en la hoja de marketing, las ventas en la cabeza de cuatro vendedores y los reclamos en el sistema del centro de contacto. Un vendedor renunció a mitad de año y se llevó la lista de su zona en su teléfono. Cuando la empresa quiso llamar a los clientes que había dejado pendientes, descubrió que no sabía cuántos eran. Al implantar un CRM, lo primero que hicieron no fue automatizar nada: fue pasar las listas a un solo lugar, con un dueño para cada registro y con la fuente de cada interesado anotada. Recién después de seis meses pudieron decir cuántos prospectos entraban por cada canal.

Lo que te llevas: **un CRM es la memoria de la relación con cada cliente, hecha de seis objetos y sus relaciones; el dinero, las cosas y la red viven en otros sistemas.**

### Pruébate

- **¿Cuáles son los seis objetos de un CRM?**
  Respuesta: Cuenta, contacto, prospecto, oportunidad, actividad y caso. Prospecto y oportunidad suelen guardarse en un solo registro con un tipo.
- **¿Qué diferencia hay entre una cuenta y un contacto?**
  Respuesta: La cuenta es la organización u hogar al que se le vende; el contacto, la persona que habla por ella. Una cuenta tiene muchos contactos.
- **¿Cuándo un prospecto se vuelve oportunidad?**
  Respuesta: Cuando se confirma que tiene interés real y que se le puede vender; el registro es el mismo y conserva su historia.
- **¿Por qué la factura de un cliente no es un dato del CRM?**
  Respuesta: Porque el dinero (el pedido, la factura, el saldo) es del ERP y de la facturación; el CRM es dueño de quién es el cliente y de lo que se habló con él.
- **¿Qué distingue a un CRM operativo de uno analítico?**
  Respuesta: El operativo se usa para trabajar cada día (registrar, mover de etapa, abrir casos); el analítico mira lo guardado para sacar conclusiones, como qué canal trae mejores clientes.
- **¿Cuándo conviene crear un campo personalizado?**
  Respuesta: Cuando hay una decisión que depende de él; un campo que nadie usa para filtrar, puntuar o medir solo cuesta trabajo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una API y por qué un CRM la expone para que otros sistemas lo consulten?
   Pista: busca «qué es una API REST».
2. ¿Qué significa que un software sea «de código abierto» y qué diferencia hay entre las licencias LGPL y AGPL?
   Pista: busca «LGPL frente a AGPL».
3. ¿Qué son una llave primaria y una llave foránea, y cómo permiten que cada contacto apunte a su cuenta?
   Pista: busca «llave primaria y llave foránea explicadas».
4. ¿Qué es un *tenant* (inquilino) en un CRM en la nube y por qué dos empresas clientes del mismo proveedor no ven los datos de la otra?
   Pista: busca «multitenancy explicado».
5. ¿Qué es una colisión de nombres entre dos personas distintas y por qué es peligroso unir fichas solo por el nombre?
   Pista: busca «homónimos en bases de datos de clientes».

### Para saber más

- [Customer relationship management (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Customer_relationship_management) · lectura
- [El CRM dentro del BSS de un operador, capítulo 3 del curso BSS](https://aaramirez.github.io/bss/03-crm.html) · lectura
- [Canales y CRM, capítulo 3 de Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/03-canales-y-crm.html) · lectura
- [API externa de Odoo 18 (documentación oficial, inglés)](https://www.odoo.com/documentation/18.0/developer/reference/external_api.html) · documentación
- [Twenty, el CRM de código abierto (documentación)](https://docs.twenty.com) · documentación
