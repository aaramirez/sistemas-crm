---
titulo: "Gestión de prospectos: captar, puntuar, rutear y nutrir"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 03 de 21"
url: https://aaramirez.github.io/sistemas-crm/03-prospectos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gestión de prospectos: captar, puntuar, rutear y nutrir

*Un prospecto es alguien que levantó la mano. Lo que pasa en las horas siguientes decide si se convierte en cliente: que entre una sola vez, con su fuente, que se sepa si vale la pena llamarlo, que le toque a alguien y que ese alguien llame a tiempo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/03-prospectos.html.

En los capítulos anteriores vimos de qué está hecho un CRM y cómo se evita que una persona exista tres veces. Ahora seguimos el camino de quien todavía no es cliente: el **prospecto** (*lead*), el interesado que dejó un dato y espera algo a cambio. En Fibra Ejemplo llegan todos los días desde el formulario de la web, los anuncios, WhatsApp, las llamadas, los volantes y la tienda, y casi todo lo que sigue depende de qué se haga con ellos en las primeras horas.

## La analogía de la pesca: echar la red, separar lo que sirve y devolver lo demás

> **Imagínalo así.** Un pescador echa la red, y en ella caen peces de todos los tamaños, algas y alguna bota. Lo primero que hace es separar: los grandes van al cajón, los pequeños vuelven al agua, y lo que no es pez, a la basura. Nadie se queja de que la red recoja de todo; lo que importa es que el pescador no pierda tiempo con las botas y que no deje morir los peces buenos esperando en cubierta. Captar prospectos es echar la red; puntuarlos es separar; ruteo es decidir a quién le toca cada pez, y nutrir es devolver al agua los pequeños para que crezcan.

Una red tiene **canales de captura**, y cada uno de ellos trae un dato distinto:

- Los **formularios web** y los **formularios nativos de las redes** (el de Facebook o el de Instagram, que se abre sin salir de la aplicación) traen nombre, correo y celular.
- **WhatsApp** y el **chat** de la web traen casi siempre solo el celular y lo que la persona escribe.
- Las **llamadas** a Contacto Uno traen un nombre dicho de viva voz y un número que el agente teclea.
- Las **ferias**, los **volantes** con código, la **tienda** y los **referidos** («me dijo mi vecina») se registran a mano, con los errores que eso trae.

Sea cual sea el canal, hay dos datos que no se negocian: la **fuente** (*source*: web, Facebook, tienda…) y la **campaña de origen** (*campaign*: «acacias-lanzamiento-2025-11», «promo-web-2025-12»). Sin ellos, el prospecto sirve para llamarlo y para nada más. Con ellos, el CRM puede responder después qué anuncio trajo a quienes terminaron comprando, que es la pregunta que paga el presupuesto de marketing. En Fibra Ejemplo hay además una **política de la empresa**: un prospecto sin fuente no entra, vuelve a quien lo captó para que la complete (la API del proyecto no lo exige; el laboratorio de abajo lo muestra como una regla que se puede poner o quitar). Cómo se miden los anuncios con las etiquetas **UTM** (*Urchin Tracking Module*: marcas en el enlace que dicen de qué campaña viene la visita), los píxeles y la atribución es tema de un capítulo posterior.

*Diagrama: **La puerta de entrada.** A la izquierda, seis fuentes de prospectos: formulario web, formulario de Facebook, WhatsApp, llamada, feria y referido. Todas pasan por la misma puerta de cuatro pasos: normalizar el correo y el celular, buscar si ya existe, poner la fuente y la campaña de origen y enriquecer con la zona y la factibilidad. A la derecha, tres salidas: si ya existe, se une a la ficha (200); si es nuevo, se crea la ficha y la oportunidad en «Nuevo» (201); y si no trae ni correo ni celular, se rechaza (422).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-diagrama-1))

## Enriquecimiento: completar la dirección, la zona y el tipo de vivienda

Un prospecto casi nunca llega completo. Dejó un nombre y un celular, y para decidir qué hacer con él hacen falta más datos: ¿vive en una zona con fibra?, ¿en casa o en edificio?, ¿qué plan le conviene? El **enriquecimiento** (*enrichment*) es completar esa ficha **sin preguntárselo** al interesado, con fuentes que el CRM ya tiene o que consulta:

- La **dirección** se normaliza y se enlaza con el inventario de la red: «Los Sauces, manzana 14, casa 214» pasa a ser `DIR-ACA-14-214`, y de ahí se saca la zona (`ACA-1`) y si la fibra llega.
- El **tipo de vivienda** (casa o edificio) sale de la dirección, no de preguntarle al cliente.
- Para una **empresa**, el nombre y el tamaño se completan con registros públicos o con proveedores de datos comerciales. Como ejemplos del mercado: ZoomInfo, Clearbit (hoy parte de HubSpot) y Apollo.

Hay una regla de higiene: **lo que se completa es una copia con origen**. Si la zona se calculó a partir de la dirección, se marca como calculada, para no confundirla con lo que el cliente dijo. Y hay una regla de respeto: se completa lo que hace falta para atenderlo, no todo lo que se pueda averiguar. El consentimiento para usar los datos con fines de marketing se trata en el capítulo de permisos.

En el proyecto del curso, la consulta de factibilidad de una dirección es una llamada al inventario de la red, y se explica en el [capítulo siguiente](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html).

## Deduplicación al entrar: buscar antes de crear

El capítulo 2 explicó cómo se limpian los duplicados que ya existen. Con los prospectos conviene lo contrario: **no dejarlos nacer**. Por eso, la primera pregunta que hace la puerta de entrada no es «¿qué datos trae?» sino «¿ya lo conozco?». La respuesta tiene tres posibilidades:

1. **Ya existe como prospecto o contacto.** Se une a la ficha y se registra la llegada como una actividad nueva («volvió a preguntar por el formulario de Facebook»). Que alguien insista es una señal, no un estorbo: sube su interés.
2. **Ya existe como cliente.** No es un prospecto: es un cliente que pregunta por algo más. Se le crea una **oportunidad** en su cuenta, no una ficha nueva.
3. **No existe.** Se crea un contacto y, a su lado, una oportunidad en la etapa «Nuevo» con su fuente, su campaña, su zona y su dueño.

En el proyecto, prospecto y oportunidad son **el mismo registro** con un tipo distinto: nace con tipo `prospecto` y, cuando se califica, pasa a `oportunidad` sin copiarse ni perder su historia. Convertir, entonces, no es crear algo: es cambiar de etapa.

Para buscar bien hay que **normalizar primero** (minúsculas en el correo, solo dígitos en el celular) y buscar **por correo o por celular**, no por nombre: dos personas distintas se llaman igual con mucha más frecuencia que comparten un correo. Y si no hay ni correo ni celular, la puerta **rechaza**: sin esos datos, no hay a quién llamar ni cómo saber si ya existía.

> **Laboratorio interactivo: La puerta de entrada**
>
> Ocho interesados llegan a Fibra Ejemplo en un fin de semana por seis canales: algunos ya existen con el correo en mayúsculas o el celular en otro formato, uno es cliente con cuenta, uno no trae ningún dato y uno llega sin fuente. Con las tres reglas puestas, mira cuáles se crean, cuáles se unen a una ficha y cuáles se rechazan. Después quita las reglas una por una y cuenta cuántas fichas duplicadas de Carmen, de Pamela y de Fabiola quedan al final.
>
> Las tres fichas de Carmen y su cuenta 48214 vienen del proyecto del curso. En `python -m cap03.entrada` verás los mismos casos contra la API real: 200 cuando la ficha ya existe, 201 cuando es nueva y 422 cuando no hay con qué buscar.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-lab-1

*Esta sección tiene código; si no programas, lee la salida de la práctica y sigue.*

### Práctica (en la terminal): Busca antes de crear: cuatro interesados contra el CRM

Vas a mandar al CRM del proyecto cuatro interesados que llegan por canales distintos y a mirar qué decide la puerta de entrada. Odoo hace algo equivalente cuando se crea un prospecto desde su API (interfaz de programación) externa; aquí lo haces con el CRM del proyecto, que no necesita Docker. Hace falta el proyecto instalado como se explicó en el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y la base recién cargada (`python -m crm.cargar`). Abre dos terminales con el entorno virtual activado. En la primera, levanta el CRM (queda esperando, no termina):

```
python -m crm.api
```

En la segunda, corre el programa dos veces:

```
python -m cap03.entrada
python -m cap03.entrada
```

El CRM busca cada llegada por correo o por celular, ya normalizados. El corazón del programa es esta llamada:

```
r = httpx.post(f"{crm}/contactos", json=datos, headers={"X-Usuario": "ciro"})
# 200: ya existía    201: es nuevo    422: no trae ni correo ni celular
```

La primera corrida imprime esto:

```
1. Buscar antes de crear
   web, anuncio de Google                       -> 200 YA EXISTE C-000001 Carmen Diaz
   WhatsApp, otro formato del celular           -> 200 YA EXISTE C-000002 Carmen Díaz R.
   formulario de Facebook, una persona nueva    -> 201 NUEVO C-001200 Pamela Cevallos
   llamada: dejó solo el nombre                 -> 422 Hace falta un correo o un celular.

2. Convertir al nuevo en prospecto, con fuente y campaña de origen
   OP-11199: tipo=prospecto, etapa=Nuevo, vendedor=tadeo, factibilidad=todavia_no
   intento saltar a «Propuesta» sin calificar: Desde «Nuevo» solo se pasa a «Calificado» o a «Perdida».
   pregunto al inventario: factibilidad=si, caja NAP-ACA-14, 9 puertos libres
   paso a «Calificado»: 200, etapa=Calificado, tipo=oportunidad
```

1. Mira las dos primeras llegadas: el correo venía con mayúsculas y espacios, y el celular con prefijo del país; aun así encontraron a Carmen. Fíjate en que devuelven `C-000001` y `C-000002`, no la ficha con cuenta `C-000003`: cuando **varias fichas coinciden** (aquí tres, de las que ya hablamos en el capítulo 2), la API devuelve la primera que encuentra y no las fusiona. Decidir cuál sobrevive y unirlas es trabajo de limpieza, no de la puerta.
2. Ve la tercera: es la única que crea un contacto (201) y a la que se le crea una oportunidad con su fuente y su campaña.
3. Ve la cuarta: sin correo ni celular, el CRM contesta 422 y no guarda nada.
4. El programa intenta saltar de «Nuevo» a «Propuesta» y el CRM lo impide: el prospecto tiene que pasar por «Calificado», que es cuando cambia de tipo.
5. Corre el programa por segunda vez: las cuatro llegadas dan 200 o 422 y no se crea nadie.

**Qué observar:** que **la decisión de si ya existe la toma el CRM, no el formulario**: cada canal manda lo que tiene, y la puerta es la misma. Y que la segunda corrida no cambia nada: una llegada repetida no crea fichas repetidas. Eso es lo que el laboratorio de arriba mostraba al revés, cuando la puerta no busca.

## Puntaje por perfil y por comportamiento, con caducidad; BANT y otros marcos

No todos los prospectos valen lo mismo para ventas. Para separarlos, el CRM les pone un **puntaje** (*lead scoring*): un número de 0 a 100 que dice qué tan probable y qué tan pronto va a comprar. Al que llega a un umbral se le llama **MQL** (*Marketing Qualified Lead*, prospecto calificado por marketing), y más abajo se explica qué se hace con él. Se arma con dos clases de datos:

- **Perfil** (*fit*): **quién es**. En Fibra Ejemplo, que la fibra llegue a su dirección (20 puntos), que viva en un edificio (10) y que haya dejado un correo (5) y un celular (5). Cambia poco con el tiempo.
- **Comportamiento** (*engagement*): **qué hace**. Llenó el formulario (25), llamó (20), consultó la cobertura (15), preguntó por 500 Mbps (15), miró los precios (10), abrió un correo (5). Cambia todos los días.

Los pesos no son una ley: son una **hipótesis del negocio**. Alguien decidió que llamar vale más que abrir un correo, y la manera de saber si acertó es comparar los puntajes de quienes compraron con los de quienes no (algo que se hace en el capítulo de puntajes predictivos, con aprendizaje automático).

Lo que hace útil al puntaje es la **caducidad** (*decay*). Un interesado que miró los precios hace un año no está tan interesado como uno que los miró ayer. Por eso, en el proyecto, el comportamiento **vale completo 14 días** y después **baja en línea recta hasta cero a los 60**. Sin caducidad, la lista de ventas se llena de nombres viejos: Carmen Díaz, que preguntó por Facebook hace más de un año, tiene 65 puntos sin caducidad y 25 con ella. Ese prospecto abierto, `OP-10412`, es el duplicado que el CRM nunca fusionó con su compra posterior (`OP-10413`; ver el [capítulo 2](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html)): por eso sigue «Nuevo» aunque Carmen ya es clienta.

*Diagrama: **Cómo se calcula el puntaje.** A la izquierda, el perfil: la fibra llega (20), vive en edificio (10), correo (5), celular (5). En el centro, el comportamiento: formulario (25), llamada (20), cobertura consultada (15), preguntó por 500 Mbps (15), página de precios (10), abrió un correo (5). A la derecha, una gráfica de la caducidad: el comportamiento vale completo hasta el día 14 y baja en línea recta hasta cero en el día 60. Abajo, la fórmula: puntos del perfil más puntos del comportamiento multiplicados por la caducidad, con tope de 100; desde 50 puntos es MQL.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-diagrama-2))

Además del puntaje numérico, la venta se califica con **marcos** de preguntas que se hacen en la conversación. El más conocido es **BANT**, de cuatro letras: *Budget* (¿tiene presupuesto?), *Authority* (¿decide él?), *Need* (¿lo necesita?) y *Timeline* (¿para cuándo?). Otros marcos nacieron de él, como MEDDIC (*Metrics, Economic buyer, Decision criteria, Decision process, Identify pain, Champion*: métricas, quién paga, criterios y proceso de decisión, el problema y un aliado interno), usado en ventas a empresas. En Fibra Ejemplo, BANT se traduce así: ¿cuánto paga hoy?, ¿decide quien contesta o su pareja?, ¿qué falla en su internet actual? y ¿cuándo quiere la instalación? El puntaje responde con datos que el CRM ya tiene; BANT, con lo que solo se sabe conversando. Los dos se complementan.

Ahora arma tú el puntaje y mira cómo se reordena la lista de Las Acacias.

> **Laboratorio interactivo: Arma el puntaje**
>
> Quince prospectos abiertos de Las Acacias, con sus visitas a la web reales del proyecto. Mueve los pesos del perfil y del comportamiento, apaga la caducidad, cambia los días de gracia y de caída, y sube o baja el umbral para pasar a ventas. Después elige un prospecto y súmale un hecho de hoy: que abrió un correo, que preguntó por 500 Mbps o que llamó. Mira cómo se reordena la lista y qué le pasa a Carmen cuando la caducidad no existe.
>
> Los quince prospectos y sus visitas a la web son reales del proyecto del curso (el puntaje se calcula el 30 de noviembre de 2026). Con los pesos del proyecto, la lista coincide con `python -m cap03.puntaje`. La base no trae hechos de «abrió el correo», «preguntó por 500» ni «llamó»: por eso se suman a mano.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-lab-2

## Ruteo: por turnos, por territorio, por producto, por carga y por puntaje

Un prospecto con puntaje alto no vale nada si nadie lo toma. El **ruteo** (*routing*) o **asignación** (*assignment*) decide a quién le toca. Las reglas más comunes:

- **Por turnos** (*round robin*): uno a cada vendedor, en orden, como el reparto de una baraja. Es justo y fácil de explicar, pero no mira quién está ocupado ni quién conoce la zona.
- **Por territorio**: cada vendedor atiende un barrio o una ciudad. Conoce el sitio, pero si una zona se llena, su vendedor se desborda mientras otros esperan.
- **Por producto**: quien sabe de televisión atiende las consultas de televisión; quien sabe de empresas, las empresas.
- **Por carga**: al que menos pendientes tiene. Reparte el trabajo, pero ignora zona y experiencia.
- **Por puntaje**: los mejores prospectos, al mejor vendedor, o al que queda libre primero.

Casi nunca se usa una sola. Una combinación frecuente en Fibra Ejemplo: **territorio primero** (Tadeo atiende la zona ACA-1 y Berta, la ACA-2; Octavio, los barrios sin red) y, dentro de la zona, **por turnos** entre quienes están conectados. Odoo, por ejemplo, permite definir reglas de asignación con filtros (como «probabilidad mayor o igual a 20») en cada equipo de ventas y en cada vendedor, y ejecutarlas a mano o cada cierto tiempo; HubSpot y Salesforce traen reglas equivalentes, que se configuran con pantallas.

*Diagrama: **Cuatro reglas de ruteo.** Cuatro tarjetas: por turnos (uno a cada vendedor en orden; justo y simple, pero no mira quién está ocupado); por territorio o por producto (cada vendedor su zona, por ejemplo ACA-1 para Tadeo y ACA-2 para Berta; conoce el barrio, pero una zona llena desborda a su vendedor); por carga (al que menos tiene pendiente; reparte el trabajo, pero ignora zona y experiencia); por puntaje (el que queda libre toma al de más puntos; cuida los mejores, pero el de pocos puntos espera). Abajo se anota que se combinan: territorio primero y, dentro de la zona, turnos o carga.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-diagrama-3))

Una regla de ruteo debe tener siempre un **plan para cuando no hay nadie**: un vendedor de vacaciones o desconectado, un prospecto en una zona sin dueño. Sin ese plan, el prospecto queda «sin asignar» y nadie lo ve. La salida típica es una **cola general** que revisa el jefe de ventas con una alarma, o un reparto automático al siguiente disponible pasado un tiempo.

## Velocidad de respuesta: por qué un prospecto que espera una hora ya se enfrió

Un prospecto que llena un formulario está pensando en su internet **en ese momento**. Una hora después ya volvió al trabajo, otro proveedor le contestó o se le pasó la urgencia. A esto se le llama **velocidad de respuesta** (*speed-to-lead*), y es una de las pocas ideas de ventas con respaldo en números. Un estudio publicado en 2011 por tres investigadores (Oldroyd, McElheran y Elkington), citado muchas veces por la prensa de negocios, midió que quienes contactan a un prospecto en la **primera hora** tienen cerca de siete veces más probabilidad de «calificarlo», es decir, de hablar con quien decide, que quienes esperan una hora más. Aviso de honestidad: **no pudimos leer el original; lo citamos por fuentes secundarias**, así que toma la cifra como orden de magnitud. Es un resultado de empresas de Estados Unidos con otro tipo de producto; no se puede trasladar tal cual a un proveedor de internet de barrio, pero la idea se sostiene: **el interés se enfría con el reloj**.

Para que la rapidez sea posible hay que diseñarla:

- **Aviso inmediato** al vendedor (notificación, WhatsApp interno) en cuanto entra un prospecto.
- **Ruteo automático**, para que nadie tenga que decidir a quién le toca.
- Una **respuesta automática** que reconozca el mensaje en segundos («Recibimos tu consulta, un asesor te escribe en unos minutos»), que no reemplaza a la persona pero compra tiempo.
- Un **reloj visible**: cuánto lleva cada prospecto esperando.

Y medirla, que es lo que hace la práctica siguiente con los datos del proyecto.

*Esta sección tiene código; si no programas, lee los resultados de la práctica y sigue.*

### Práctica (en la terminal): Mide el puntaje y el tiempo hasta el primer contacto

Vas a calcular el puntaje de los prospectos abiertos de Las Acacias con la misma función que usó el generador de los datos, con y sin caducidad, y a medir cuánto tardó realmente el primer contacto. Odoo tiene una puntuación predictiva (usa un modelo de probabilidad con la etapa y el equipo, y opcionalmente el país, la calidad del teléfono y del correo, la fuente y las etiquetas) y una asignación automática por reglas; aquí harás lo mismo con reglas que puedes leer. Con la base cargada y el entorno virtual activado:

```
python -m cap03.puntaje
python -m cap03.puntaje --caducidad 30
python -m cap03.puntaje --respuesta
```

El cálculo está en `crm/reglas.py` y es corto:

```
total = sum(p for clave, p in PESOS_PERFIL.items() if perfil.get(clave))
for tipo, momento in eventos:
    dias = (ahora - momento).total_seconds() / 86400
    total += PESOS_COMPORTAMIENTO.get(tipo, 0) * factor_caducidad(dias)
return min(100, round(total))
```

La primera orden imprime la lista ordenada por puntaje. Estas son las primeras líneas:

```
Prospectos abiertos de Las Acacias en las etapas Nuevo y Calificado: 101   (umbral de MQL: 50 puntos)
Con 50 puntos o más: 53 con caducidad a los 60 días; 54 si nada caducara

Los que la caducidad saca de la lista de ventas: 1. Por ejemplo:
  OP-10412 Carmen Diaz: 65 puntos si nada caducara, 25 con caducidad
```

La tercera orden mide la espera real:

```
Oportunidades: 1198. Con un primer contacto registrado: 459. Sin ninguno: 739
Horas hasta el primer contacto: la más corta 2.5, la mediana 27.1, la más larga 61.0
Contactadas en la primera hora: 0
```

1. Mira la lista: 101 prospectos abiertos, 53 por encima del umbral con la caducidad normal.
2. Compara con `--caducidad 30`: baja a 51; con una caída más rápida, menos prospectos pasan a ventas.
3. Busca a Carmen (`OP-10412`, el prospecto duplicado de una clienta que ya compró): los 40 puntos de diferencia son una visita de hace un año.
4. En la tercera orden, mira las horas por fuente: la mediana más rápida (la tienda) es de 23,8 horas y la más lenta (el correo), de 32,8.

Si ya corriste `cap03.entrada`, la base tiene un registro más y verás 1.199 oportunidades y 740 sin primer contacto.

**Qué observar:** que en estos datos **nadie fue contactado en la primera hora** y que la mediana es de 27 horas; que 739 de 1.198 oportunidades ni siquiera tienen un primer contacto registrado, y que entre las fuentes la diferencia es de unas pocas horas, mucho menos que la distancia entre una hora y un día. Los datos de práctica no permiten decir que contactar rápido mejore la conversión, porque nadie contactó rápido: lo que muestran es el problema, no la solución. Y que el tiempo se pierde en el mismo sitio en todas las fuentes: entre la entrada y el primer contacto, donde no hay aviso ni reloj.

## MQL, SQL y el acuerdo entre marketing y ventas (SLA)

Marketing y ventas se pelean por los prospectos en casi todas las empresas. Marketing dice que entregó cientos y ventas dice que eran basura; ventas dice que nadie la llamó a tiempo y marketing dice que es culpa de la pésima atención. Para dejar de pelear, se define un lenguaje común:

- **MQL** (*Marketing Qualified Lead*, prospecto calificado por marketing): el que llegó al umbral de puntaje. Marketing se lo pasa a ventas.
- **SQL** (*Sales Qualified Lead*, prospecto calificado por ventas): el que un vendedor contactó y aceptó trabajar. Es el que se convierte en oportunidad.

Y un acuerdo, el **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio), con tres plazos: cuánto tarda ventas en **tomar** un MQL, cuánto en **contactarlo** y cuánto en **devolverlo** a marketing si no lo acepta, **con un motivo** de una lista (no contesta, no hay cobertura, ya es cliente, quiere otra cosa…). Marketing se compromete a un puntaje mínimo y a una cantidad; ventas, a unos tiempos. El motivo de devolución es lo más valioso del acuerdo, porque con él marketing ajusta el puntaje y las campañas.

*Diagrama: **Del interesado a la oportunidad.** Un prospecto nuevo se puntúa. Si llega al umbral, es un MQL y pasa a ventas, que tiene un plazo para contactarlo. Si ventas lo contacta y lo acepta, es un SQL y se convierte en oportunidad. Si no llega al umbral, queda en nutrición. Si ventas no lo acepta, lo devuelve a marketing con un motivo y vuelve a nutrición, desde donde regresa cuando su puntaje sube. Abajo, los tres plazos del acuerdo: para tomarlo, para contactarlo y para devolverlo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-diagrama-4))

El reloj de la respuesta y el acuerdo se conectan: el plazo del SLA es el que la figura siguiente pone sobre la línea del tiempo del prospecto.

*Diagrama: **El reloj del prospecto.** Una línea de tiempo desde la entrada. La primera hora es la zona caliente; a las cuatro horas, en el ejemplo, vence el plazo del acuerdo; a las 24 horas el prospecto se enfría y vuelve a nutrición. Una marca a las 27,1 horas señala la mediana real de los datos del curso. Abajo, una nota: la rapidez se diseña con aviso inmediato, ruteo automático y una respuesta automática.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-diagrama-5))

Ahora prueba el acuerdo con cuarenta interesados de un fin de semana.

> **Laboratorio interactivo: Reparte y acuerda**
>
> Cuarenta interesados llegan a Fibra Ejemplo de viernes a domingo y ventas solo trabaja unas horas. Elige la regla de ruteo, el puntaje mínimo para pasar a ventas (MQL) y el plazo del acuerdo. Mira cuánto esperó cada uno, cuántos se contactaron a tiempo, cuántos se enfriaron y cuántos quedaron en nutrición por tener pocos puntos. Busca la combinación en la que ventas no se ahoga y marketing no se queda con prospectos listos. Fíjate en qué pasa con quienes llegan el sábado por la noche.
>
> Los cuarenta interesados son inventados con una semilla fija: la misma entrada da siempre el mismo resultado. En el proyecto del curso, `python -m cap03.puntaje --respuesta` mide la espera real: en esos datos, la mediana hasta el primer contacto es de unas 27 horas.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/03-prospectos.html#03-lab-3

## Nutrición y reciclaje: lo que no se compra hoy no se tira

La mayoría de los prospectos **no está lista** cuando llega. Algunos esperan a que venza su contrato con otro proveedor, otros no tienen cobertura todavía y otros solo comparaban precios. Tirarlos es tirar el gasto de captarlos. La **nutrición** (*lead nurturing*) los mantiene cerca con contactos de poco costo y de valor:

- **Contenido útil:** una guía para elegir plan, la diferencia entre 200 y 500 Mbps, cómo saber si su router es el problema.
- **Recordatorios** en momentos con sentido: cuando se acerca la fecha en que dijo que decidiría, o cuando se abre la cobertura en su zona.
- **Avisos de cobertura:** al que dejó su dirección donde todavía no llega la fibra, se le avisa cuando llega (la demanda sin cobertura se verá en un capítulo propio).

La nutrición tiene reglas: pocos mensajes (uno cada tantos días, no cada día), por el canal que aceptó (el consentimiento manda) y con una salida clara. Y tiene una condición de vuelta: cuando el puntaje sube porque el prospecto vuelve a la web, consulta la cobertura o abre el correo, **regresa a ventas como MQL**.

El **reciclaje** (*recycling*) es el mismo camino para los que ventas descartó: un «no ahora» con motivo vuelve a nutrición en lugar de perderse. Un descartado por «no hay cobertura» es un cliente futuro; uno por «ya tiene contrato» tiene fecha de regreso. Un descartado con motivo «número equivocado» es un dato malo y se limpia.

> **Un caso real.** Un operador de fibra hasta la casa (**FTTH**, *Fiber To The Home*) de la región recibía sus prospectos en una hoja que se pasaba por correo a los vendedores cada mañana. Los de la noche y el fin de semana esperaban hasta el lunes, y para entonces la mayoría ya había contratado con otro proveedor o no contestaba. El cambio no fue una herramienta nueva: fue un acuerdo escrito con un plazo de cuatro horas hábiles para el primer contacto, un aviso inmediato a quien le tocaba y un motivo obligatorio para devolver un prospecto. Los vendedores se quejaron al principio de la presión, pero en dos meses la lista de motivos mostró que casi la mitad de los descartes eran «sin cobertura», lo que movió el presupuesto de los anuncios hacia las zonas donde sí llegaba la red.

Lo que te llevas: **un prospecto entra una sola vez, con fuente, puntaje, dueño y reloj; marketing y ventas firman el mismo acuerdo.**

### Pruébate

- **¿Qué dos datos de un prospecto no se negocian en la captura y para qué sirven?**
  Respuesta: La fuente y la campaña de origen; sin ellas, no se puede saber después qué anuncio o canal trajo a los que compraron.
- **¿Por qué se busca antes de crear, y por qué por correo o celular y no por nombre?**
  Respuesta: Para no dejar nacer duplicados; dos personas distintas se llaman igual con más frecuencia de la que comparten correo o celular.
- **¿Qué diferencia hay entre el puntaje de perfil y el de comportamiento?**
  Respuesta: El perfil dice quién es (zona con cobertura, tipo de vivienda, datos dejados) y cambia poco; el comportamiento dice qué hace (visitas, formularios, llamadas) y cambia todos los días.
- **¿Para qué sirve la caducidad del puntaje?**
  Respuesta: Para que lo que alguien hizo hace mucho valga menos, y que la lista de ventas no se llene de prospectos viejos.
- **¿Qué es un MQL y qué es un SQL?**
  Respuesta: El MQL es el que marketing califica por puntaje y pasa a ventas; el SQL es el que un vendedor contactó y aceptó trabajar, y se convierte en oportunidad.
- **¿Por qué el acuerdo entre marketing y ventas exige un motivo para devolver un prospecto?**
  Respuesta: Porque el motivo permite ajustar el puntaje y las campañas, y manda al prospecto al camino correcto: nutrición, limpieza o espera.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el puntaje negativo (restar puntos) y qué señales de un prospecto conviene penalizar, como un correo desechable o una dirección sin cobertura?
   Pista: busca «negative lead scoring».
2. ¿Qué es la puntuación predictiva de prospectos y en qué se diferencia de un puntaje con pesos fijos?
   Pista: busca «predictive lead scoring» y «naive Bayes».
3. ¿Qué es el consentimiento para el correo de marketing y qué dice la ley de protección de datos de tu país?
   Pista: busca «ley de protección de datos personales» y el nombre de tu país.
4. ¿Qué es un chatbot de calificación y qué preguntas hace?
   Pista: busca «chatbot de calificación de prospectos».
5. ¿Qué es una prueba A/B y cómo servirían para saber si una respuesta automática en segundos mejora el contacto con el prospecto?
   Pista: busca «prueba A/B explicada».

### Para saber más

- [Puntuación predictiva de prospectos en Odoo CRM (inglés)](https://www.odoo.com/documentation/18.0/applications/sales/crm/track_leads/lead_scoring.html) · documentación
- [El CRM dentro del BSS (Business Support Systems, sistemas de soporte al negocio), capítulo 3 del curso BSS](https://aaramirez.github.io/bss/03-crm.html) · lectura
- [Lead scoring (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Lead_scoring) · lectura
- [Qué es un CRM, capítulo 1 de este curso](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) · lectura
