---
titulo: "Segmentación: agrupar a los clientes para tratarlos distinto"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 11 de 21"
url: https://aaramirez.github.io/sistemas-crm/11-segmentacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Segmentación: agrupar a los clientes para tratarlos distinto

*Fibra Ejemplo tiene 233 cuentas y una sola oferta: si le escribe lo mismo a todas, a casi todas les sobra el mensaje. Este capítulo muestra cómo se agrupa a los clientes por dónde viven, qué pagan, cómo usan el servicio y en qué momento de su vida con la empresa están, cómo se guarda cada grupo en el CRM y qué grupos encuentra un algoritmo que nadie había pensado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/11-segmentacion.html.

El [capítulo anterior](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html) terminó con una marca: la cuenta 48341, la de Sara Echeverría, tiene la etiqueta `reincidente`. Una marca así es el comienzo de un segmento: un grupo de clientes que comparte algo y a los que se les trata distinto por eso. Este capítulo trata de cómo se arman esos grupos y de cómo se evita el error opuesto, que es tener tantos que nadie los usa.

Mariana Lozano, la jefa de marketing de Fibra Ejemplo, quiere el jueves 3 de diciembre de 2026 una lista para la próxima campaña de televisión. Pide «los clientes que no tienen televisión». Ciro Bermúdez, el gerente comercial, pide «los de Hogar 200 que más usan internet, para subirlos a 500». Lucía, de soporte, pide «los que ya reclamaron por Wi-Fi lento y no tienen malla». Son tres listas distintas, salen de la misma tabla de clientes y las tres se piden con la misma frase: «dame un segmento». Lo que une a las tres es que cada una responde a una decisión: a quién le escribo, a quién llamo, a quién le ofrezco qué.

## La analogía del sastre

> **Imagínalo así.** Un sastre no corta un traje distinto para cada cliente que entra, porque no le alcanzaría la vida, ni corta una sola talla para todos, porque a casi nadie le quedaría bien. Hace tallas: pequeña, mediana, grande, alta. Con pocas tallas, la mayoría sale con un traje que le queda. Un segmento es una talla: no describe a nadie en particular, describe a un grupo lo bastante parecido como para tratarlo igual. Si el sastre tuviera cuarenta tallas, no podría tener cuarenta telas en bodega; si tuviera una, todo el mundo se quejaría. El arte está en el número, y en que cada talla tenga una tela, un precio y alguien que la venda.

De ahí sale la prueba que usarás todo el capítulo: **un segmento vale si alguien lo trata distinto.** Si dos grupos reciben el mismo mensaje por el mismo canal con la misma oferta, son un solo grupo con dos nombres.

## Qué es un segmento en un CRM

Un **segmento** (*segment*) es un conjunto de clientes definido por una regla, con un nombre y un uso. En el CRM del curso, el proyecto `crm-ejemplo`, un segmento es literalmente eso: una condición guardada. El CRM trae ocho, que se ven con `GET /segmentos`:

| Segmento | Condición | Clientes |
|---|---|---|
| `activos` | `baja IS NULL` | 201 |
| `solo_internet` | activos sin televisión | 141 |
| `hogar_200` | activos con Hogar 200 | 95 |
| `morosos` | suspendidos por una factura vencida | 14 |
| `en_riesgo` | con señales de abandono | 33 |
| `bajas_recuperables` | dados de baja por competencia, precio o mala calidad | 24 |
| `nuevos` | con menos de 90 días | 39 |
| `empresas` | cuentas de empresa activas | 2 |

Fíjate en lo que no es un segmento: no es una persona, no es una etiqueta que alguien pegó a mano y no es un archivo. Es una consulta con nombre. Cuando se pide `solo_internet`, el CRM vuelve a ejecutar la consulta y cuenta cuántos clientes cumplen hoy. Esa es la diferencia, que veremos más abajo, entre un segmento dinámico y una lista congelada.

Hay cinco familias de criterios para armar uno. Se suelen combinar.

## Geográfica: dónde vive

Es la más simple y, para un operador de fibra, la más cargada de sentido, porque la red es física. Fibra Ejemplo tiene 512 casas en Las Acacias, repartidas en 32 manzanas y dos zonas de la red, `ACA-1` (manzanas 1 a 16) y `ACA-2` (manzanas 17 a 32). Los clientes con servicio son 85 en `ACA-1` y 116 en `ACA-2`. Esa diferencia ya dice algo: la zona `ACA-2` tiene más clientes, y también más casos de reincidencia, como se vio en el capítulo anterior.

La segmentación geográfica sirve para tres cosas:

- **Territorios de venta.** El vendedor de calle recibe manzanas, no una lista de nombres. Con el mapa del [capítulo 04](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html) se ve qué casas ya tienen cliente y a cuáles se podría ir a tocar la puerta.
- **Efecto vecino.** Una campaña de referidos funciona mejor en una manzana donde ya hay clientes contentos: la oferta llega con alguien conocido.
- **Mensajes de red.** Si hay un mantenimiento en la zona `ACA-1`, avisar solo a esa zona evita que 116 clientes de la otra se preocupen sin razón.

El criterio geográfico tiene un cuidado: una dirección no es un cliente. En una casa puede vivir una persona y en otra, cuatro; la geografía agrupa casas, y el resto de los criterios agrupa personas.

## Demográfica y firmográfica: quién es

La **segmentación demográfica** agrupa a las personas por rasgos como el tamaño del hogar, el tipo de vivienda o el rango de edad. Un hogar con cinco dispositivos conectados necesita otra cosa que una persona sola. En un CRM de hogares, estos datos suelen ser pocos y pobres: el cliente no los dio al contratar y pedirlos después es caro. Por eso se **infieren**: el número de dispositivos que se ven en la red sirve de aproximación del tamaño del hogar, y es más honesto que preguntarle.

Para empresas se habla de **segmentación firmográfica** (*firmographic segmentation*): rubro, tamaño, número de sedes. Fibra Ejemplo tiene dos cuentas de empresa, la Farmacia Las Acacias (Hogar 500, activa) y el Colegio Los Álamos (Hogar 1000, en riesgo). Dos cuentas no son un segmento de mercado, pero sí son un segmento de **trato**: un colegio con una caída del servicio en plena clase no se atiende en la misma cola que una casa. Por eso `empresas` existe aunque sea pequeño: la prueba del sastre se cumple, porque alguien lo trata distinto.

## Por valor y por comportamiento

La **segmentación por valor** agrupa a los clientes según cuánto dejan: lo que pagan por mes, cuánto llevan y cuánto se espera que dejen en total. Ese último número, el valor del cliente en el tiempo (*customer lifetime value*), y la forma de calcularlo con el **RFM** (*Recency, Frequency, Monetary*: recencia, frecuencia y monto) están en el capítulo [«Conocer al cliente»](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html). Aquí basta saber que el CRM guarda el resultado en un campo de la cuenta: `clv`, y que el segmento lo puede usar como cualquier otro campo.

La **segmentación por comportamiento** agrupa por lo que el cliente hace: cuánto consume, a qué horas, cuántos dispositivos conecta, si reclama, si paga a tiempo, si responde a los correos. Es la más útil y la más difícil, porque exige datos de uso medidos. El proyecto del curso tiene el consumo mensual de cada hogar en `datos/uso.csv`: gigas al mes, horas de mayor consumo y dispositivos conectados. Con eso aparecen dos grupos que la geografía no ve: los hogares que usan 200 GB al mes y los que usan 1.700.

Un ejemplo de por qué importa. El segmento «gran consumo en Hogar 200» tiene 12 clientes con un promedio de más de 1.000 GB en los últimos tres meses. Esos 12 pagan el plan más chico y lo usan como si fuera el más grande: son los candidatos naturales a la campaña «Sube a 500». Pero la campaña real no los usó: el jueves 12 de noviembre de 2026 el mensaje se mandó a todo `hogar_200` (92 participantes, como cuenta el [capítulo 13](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html)), un público casi ocho veces más grande que el de gran consumo. El segmento de gran consumo es el que se debió usar. Elena Paredes, de la manzana 1, lo muestra: usaba cerca de 700 GB al mes, un uso medio y no de gran consumo, recibió el WhatsApp del jueves 12 y pasó de 200 a 500 el domingo 15 de noviembre de 2026 a las 20:30. Ella compró, pero no es del segmento que se buscaba.

*Diagrama: **Cinco maneras de cortar a los clientes.** Un rectángulo central, «cuenta», rodeado de cinco bloques: geográfica (zona ACA-1 o ACA-2, manzana), demográfica y firmográfica (hogar o empresa), por valor (lo que paga al mes y su valor total), por comportamiento (gigas, horas de mayor consumo y dispositivos) y por ciclo de vida (nuevo, activo, en riesgo, suspendido, baja, recuperado). De cada bloque sale una flecha a una columna de «para qué sirve»: territorios y mensajes de red, trato diferenciado, prioridad de atención, ofertas de venta y retención, y el momento de cada mensaje.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html#11-diagrama-1))

## Por ciclo de vida

El **ciclo de vida del cliente** (*customer lifecycle*) es el camino que recorre desde que es prospecto hasta que se va o se queda para siempre. En el CRM del curso, cada cuenta tiene un `estado_ciclo` con seis valores:

| Estado | Qué significa | En los datos |
|---|---|---|
| `nuevo` | Se instaló hace menos de 90 días | 39 |
| `activo` | Cliente estable | 114 |
| `en_riesgo` | Con señales de abandono (el [capítulo 19](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html) las puntúa) | 33 |
| `suspendido` | Servicio cortado por una factura vencida | 14 |
| `recuperado` | Estaba dado de baja y volvió | 1 |
| `baja` | Se fue | 32 |

El prospecto no aparece en esta tabla porque todavía no es cuenta: vive en los capítulos de [prospectos](https://aaramirez.github.io/sistemas-crm/03-prospectos.html) y de [oportunidades](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html).

Lo valioso de esta segmentación es que **cada estado pide algo distinto**. Al nuevo se le da la bienvenida y se verifica que todo funcione; al activo se le ofrece una mejora; al en riesgo se le llama antes de que se vaya; al suspendido solo se le habla de ponerse al día (nada de ofrecerle televisión mientras debe); al dado de baja se le deja en paz un tiempo y después se le ofrece volver. La regla del estado la fija el negocio, y el CRM la aplica todos los días sobre todas las cuentas.

El estado de ciclo de vida es el mejor ejemplo de un criterio que cambia solo. Nadie edita a un cliente de «nuevo» a «activo»: pasa cuando se cumplen 90 días desde su alta, y el segmento `nuevos` se actualiza.

## Estáticos y dinámicos

Hay dos maneras de guardar un segmento.

Un segmento **estático** es una lista: se ejecuta la consulta una vez, se guardan los 141 nombres que salieron y esa lista no cambia. Sirve cuando necesitas congelar algo: «los clientes a los que se les mandó la campaña del 12 de noviembre», para medir después qué pasó con ellos. Si mañana se instala otro cliente sin televisión, no aparece, porque la lista ya está escrita.

Un segmento **dinámico** es una consulta guardada: no guarda nombres, guarda la regla. Cada vez que se usa, se ejecuta de nuevo. Sirve para todo lo que debe reflejar el presente: el tablero de `en_riesgo` de hoy, los `nuevos` a los que toca llamar esta semana, la lista de morosos que el agente de cobranza abre al empezar el día.

La regla práctica es corta: **un segmento que alimenta una decisión de hoy es dinámico; un segmento que sirve para medir una decisión pasada es estático.** Una campaña usa los dos: arma la lista con la consulta dinámica el día del envío, la congela para saber a quién se le mandó y la compara con el grupo de control (el [capítulo 13](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html) lo usa así).

*Diagrama: **Un segmento dinámico y uno estático.** Arriba, la base de clientes con una consulta guardada, «sin televisión y con servicio». Ejecutada el lunes da 141 cuentas; ejecutada el viernes, con dos instalaciones y una baja entre medias, da 142. Abajo, la lista congelada del lunes sigue con las mismas 141: no vio ni la instalación ni la baja. A la derecha, qué usa cada uno: la consulta alimenta el tablero y el envío de hoy, la lista congelada es el padrón para medir la campaña después.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html#11-diagrama-2))

## El laboratorio: arma un segmento

> **Laboratorio interactivo: Arma un segmento**
>
> Combina filtros (zona, plan, televisión, malla, estado de ciclo de vida, antigüedad, uso medio y si reclamó por Wi-Fi lento) sobre las 233 cuentas de Las Acacias. El mapa muestra las casas que entran, el número dice cuántos clientes son y la consulta de abajo es la que el CRM guardaría. Prueba los cinco ejemplos y después arma uno tuyo.
>
> Las 233 cuentas de `datos/cuentas.csv` al 30 de noviembre de 2026 sobre las 512 casas de Las Acacias (`datos/casas_acacias.csv`). El uso es el promedio de los últimos tres meses de `datos/uso.csv`. Los segmentos del CRM (`GET /segmentos`) son exactamente esto: una condición con nombre.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/11-segmentacion.html#11-lab-1

Dos cosas conviene mirar al jugar. La primera: cuando agregas filtros, el segmento se achica, y hay un punto en que ya no sirve (con menos de diez clientes no se justifica una campaña). La segunda: los filtros combinan con «y», nunca con «o» sin querer; un error clásico es pedir «sin televisión y con televisión» y que no salga nadie.

## Segmentos que encuentra un algoritmo

Hasta aquí, todos los segmentos los pensó una persona: alguien dijo «los que no tienen televisión» y escribió la regla. Pero hay grupos que nadie piensa porque están mezclados en varias columnas a la vez. Un **algoritmo de agrupamiento** (*clustering*) los busca solo: recibe las columnas de cada cliente y devuelve grupos de clientes parecidos entre sí y distintos de los demás.

Las técnicas se explican a fondo en «Aprendizaje automático». Aquí se usa la más conocida, **k-means**, y hace falta saber tres cosas:

1. **Tú le dices cuántos grupos (k).** El algoritmo no descubre cuántos hay: parte de un número que pones tú.
2. **Mide distancias.** Cada cliente es un punto en el espacio de sus columnas; el algoritmo pone k centros, asigna cada cliente al centro más cercano, mueve cada centro al promedio de sus clientes y repite hasta que nada cambia.
3. **Las columnas hay que ponerlas en la misma escala.** Si una columna va de 60 a 2.000 (gigas) y otra de 0 a 7 (horas), la de los gigas manda sobre todo y la otra no cuenta. Antes de agrupar se **estandariza** cada columna: se le resta su promedio y se divide por su desviación, y todas quedan con la misma importancia.

*Diagrama: **Los pasos de k-means.** Cuatro cuadros en fila sobre los mismos puntos, cada uno con dos ejes (gigas al mes y lo que paga). Uno: se eligen tres centros de partida. Dos: cada punto se pinta del color del centro más cercano. Tres: cada centro se mueve al promedio de su color. Cuatro: se repite la asignación; si ningún punto cambia de color, el algoritmo termina. Debajo, la nota que decide la calidad: la estandarización previa y el número k lo pone quien analiza.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html#11-diagrama-3))

### Qué sale con los hogares de Las Acacias

Con las cuatro columnas del proyecto (gigas al mes, horas de mayor consumo, dispositivos y lo que paga al mes) sobre los 199 hogares activos, k-means con k = 4 devuelve esto:

| Grupo | Hogares | Gigas al mes | Horas pico | Dispositivos | Pago mensual | Nombre |
|---|---|---|---|---|---|---|
| 1 | 83 | 205 | 1,3 | 4,8 | US$36,90 | Hogares tranquilos |
| 2 | 35 | 237 | 1,4 | 4,7 | US$59,50 | Paquete, poco uso |
| 3 | 51 | 735 | 4,0 | 8,9 | US$46,90 | Uso medio |
| 4 | 30 | 1.678 | 5,6 | 14,1 | US$48,20 | Gran consumo |

Los nombres los pones tú, mirando los promedios, y esa es la parte que no hace el algoritmo. Y aquí está la lección del capítulo: **el algoritmo separó a los hogares sobre todo por cómo usan el servicio (tres niveles: unos 200, 700 y 1.700 GB al mes) y partió el de menor uso por lo que pagan, y no es lo mismo: lo primero es un segmento de comportamiento y lo segundo, de producto.**

- **Gran consumo** (30 hogares): usan ocho veces lo que usan los tranquilos y conectan 14 dispositivos, y pagan unos US$48 al mes. Es el grupo que ventas quería y que nadie había armado con una regla. Pero el algoritmo no ve el plan: 12 de los 30 tienen Hogar 200 y son los candidatos a «Sube a 500»; 14 tienen Hogar 500 y 4, Hogar 1000, y a esos no se les ofrece subir sino atención prioritaria, porque son clientes que más duele perder.
- **Uso medio** (51): unos 735 GB y 9 dispositivos. Es un grupo claro y estable, pero su uso no justifica por sí solo cambiar de plan. Elena Paredes, con unos 700 GB, es de este grupo.
- **Paquete, poco uso** (35): usan poco, como los tranquilos, pero pagan US$22 más al mes por televisión, telefonía o malla que casi no aprovechan. Es una hipótesis que hay que probar, pero lo razonable es revisarles el plan en vez de venderles más.
- **Hogares tranquilos** (83): el grupo más grande, con uso bajo y el pago más bajo. Si se les trata igual que a todos, nadie se queja, y ese es justamente el trato que les corresponde.

Con k = 5 el grupo de poco uso con extras casi no cambia (34 hogares) y aparece uno nuevo de solo 9 hogares, con unos 944 GB y el pago más alto (US$74): demasiado chico para que alguien lo trate distinto. Cuando agregas grupos, la suma de distancias al centro baja siempre (350,5; 234,2; 162,6; 126,2 y 103,8 para k de 2 a 6), y eso no dice nada sobre si el nuevo grupo le sirve a alguien. **El número de grupos lo decide el negocio, no la matemática.**

Un cuidado que sí es de la matemática: k-means empieza con centros elegidos al azar y puede quedarse en un mal arreglo. Con un solo arranque fijo (el primer hogar y el más lejano), k = 4 da una suma de 284,6, peor que la de k = 3 (234,2): agregar un grupo no puede empeorar el mejor arreglo, así que ese resultado es un mal mínimo local. Por eso se prueban varios arranques y se guarda el mejor, como hace el script de la práctica y como puedes ver en el laboratorio.

*Diagrama: **Los cuatro grupos de Las Acacias.** Un gráfico de puntos con los 199 hogares activos: gigas al mes en el eje horizontal y pago mensual en el vertical. Se ven cuatro nubes: a la izquierda, los 83 hogares tranquilos (poco uso, el pago más bajo) y, más arriba, los 35 de paquete con poco uso, que pagan más; en el centro, los 51 de uso medio (unos 735 GB); y a la derecha, dispersos, los 30 de gran consumo (más de 1.000 GB). Cada nube lleva su nombre y, en la leyenda, la acción que le toca: dejar en paz, revisar el plan, seguir su evolución, y para el gran consumo subir de plan (a los de Hogar 200) o cuidar (a los de Hogar 500 y 1000).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html#11-diagrama-4))

> **Laboratorio interactivo: Grupos que salen solos**
>
> Mueve el número de grupos (de 2 a 6) de un k-means sobre uso y gasto, cambia los ejes para mirar los hogares desde otra columna y ponle nombre a cada grupo. Cambia también el arranque: con «Un solo arranque» verás un mal arreglo, y con «Mejor de 10 arranques» el que usa el script. El laboratorio avisa cuando dos grupos se separan por lo que pagan y no por cómo usan, y cuando aparecen grupos tan pequeños que nadie los va a tratar distinto.
>
> 199 hogares activos de `datos/`: gigas al mes, horas de mayor consumo y dispositivos (promedio de los últimos tres meses) y lo que pagan al mes. Cada columna se estandariza (media 0, desviación 1) antes de agrupar. Con «Mejor de 10 arranques» el laboratorio prueba diez arranques con semillas fijas y se queda con el de menor suma de distancias, como `KMeans(n_init=10, random_state=0)`: sale lo mismo que con `python -m cap11.segmentos --k N`. Con «Un solo arranque» empieza siempre del primer hogar y del más lejano, y con k = 4 cae en un arreglo peor que el de k = 3.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/11-segmentacion.html#11-lab-2

## El ciclo de vida se mueve solo

Los segmentos de ciclo de vida cambian sin que nadie los toque. Un cliente `nuevo` deja de serlo a los 90 días; un `activo` puede pasar a `en_riesgo`; un `suspendido` paga y vuelve o se da de baja; un `baja` puede ser recuperado por una campaña. Mirar la foto de hoy sirve para decidir hoy; mirar el movimiento sirve para decidir qué reforzar.

> **Laboratorio interactivo: El ciclo de vida**
>
> Avanza el reloj hasta seis meses desde el 30 de noviembre de 2026 y mira cómo los clientes cambian de segmento solos. Cambia las reglas (cuántos días dura «nuevo», qué parte de los activos se pone en riesgo, cuántos en riesgo se dan de baja, cuántos suspendidos pagan) y activa la campaña de recuperación. Los porcentajes son supuestos del laboratorio: lo que enseña es el mecanismo, no una predicción.
>
> Parten las 233 cuentas de `datos/cuentas.csv` al 30 de noviembre de 2026. Los porcentajes son supuestos de este laboratorio, no medidas del proyecto: sirven para ver el mecanismo. Cada cuenta tiene un número fijo que decide si le toca moverse, así que la misma cuenta se mueve igual cada vez que repites la simulación.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/11-segmentacion.html#11-lab-3

Lo que debe quedar es que un segmento de ciclo de vida es un **flujo** y no solo una foto. El tamaño del grupo `en_riesgo` importa menos que cuántos entran y cuántos salen cada mes. Si entran más de los que salen, el CRM debería haber actuado antes; ese es el camino hacia los puntajes del [capítulo 19](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html).

## Usar los segmentos

Un segmento que nadie usa es una tabla más. En Fibra Ejemplo, los segmentos del capítulo se usan en tres lugares.

**En ventas.** Tadeo (zona `ACA-1`) y Berta (zona `ACA-2`), los vendedores de calle, reciben territorios y metas armados con segmentos: la manzana 32 de `ACA-2`, con 16 casas, tiene 11 con cliente, 5 sin cliente y 4 de esos clientes en el grupo de gran consumo, o los `nuevos` que hay que visitar para que recomienden a un vecino. El segmento convierte «vende más» en una lista con nombres.

**En campañas.** Cada campaña de [«Campañas y recorridos»](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html) parte de un segmento: «Sube a 500» debió salir de `gran consumo en Hogar 200` (y salió de todo `hogar_200`), la campaña de televisión sale de `solo_internet`, y la de recuperación, de bajas y morosos: sus 37 participantes de octubre eran 22 bajas, 14 suspendidos y 1 recuperado. La campaña le suma tres cosas al segmento: una oferta, una secuencia de canales y un grupo de control.

**En servicio.** El segmento cambia la prioridad y el guion. Por ejemplo, a los `empresas` se les podría subir la prioridad del caso (el **SLA**, *Service Level Agreement*, acuerdo de nivel de servicio, depende de la prioridad); los `en_riesgo` aparecen en la ficha con una cinta («este cliente puede irse; resuelve a la primera»); los `morosos` llevan una nota («si llama por el servicio, ofrece el plan de pago antes que cualquier otra cosa»). En el [capítulo 09](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html) viste el reloj del SLA; aquí se ve quién puede cambiar la prioridad que lo fija.

La práctica de este capítulo cierra el círculo: el segmento que encuentra el algoritmo se **escribe de vuelta en el CRM**, en el campo `segmento` de cada cuenta, y desde ahí lo puede usar cualquier pantalla, regla o campaña.

### Práctica (en la terminal): Agrupa con scikit-learn y guarda el segmento en el CRM

Vas a agrupar con `KMeans` de `scikit-learn` los 199 hogares activos de Fibra Ejemplo, describir cada grupo con `pandas` y escribir el nombre del grupo en el campo `segmento` de cada cuenta por la **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) del CRM. El proyecto `crm-ejemplo` y sus comandos de arranque están en el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html). Los comandos van desde la carpeta `crm-ejemplo`, con el entorno virtual activado y los datos cargados con `python -m crm.cargar`.

```
python -m cap11.segmentos
python -m cap11.segmentos --k 4
python -m cap11.segmentos --k 5
```

La primera línea imprime los ocho segmentos guardados con su número de clientes, y la tabla de los grupos que encuentra el algoritmo (con k = 4 por omisión; la segunda es lo mismo, dicho explícitamente). k-means empieza desde centros elegidos al azar y puede quedarse en un mal arreglo, así que `KMeans` prueba diez arranques (`n_init=10`) y guarda el de menor suma de distancias; la semilla fija (`random_state=0`) hace que el resultado sea el mismo en cada corrida y el mismo que muestra el laboratorio. El corazón del script es corto:

```
z = (datos - datos.mean()) / datos.std(ddof=0)                  # cada columna con media 0 y desviación 1
modelo = KMeans(n_clusters=k, n_init=10, random_state=0).fit(z)  # diez arranques con semilla fija: se queda con el mejor
```

1. Corre con `--k 4` y compara la tabla con la del capítulo: los tamaños (83, 35, 51 y 30) y los promedios deben ser los mismos.
2. Corre con `--k 5` y mira qué grupo cambia. ¿Le agrega algo al negocio?
3. Para escribir los segmentos en el CRM, abre otra terminal, activa el entorno y levanta la API con `python -m crm.api`. Después corre con `--escribir`, que hace un `PATCH /cuentas/{id}/campos` con `segmento` por cada hogar (como el usuario `victoria`, de marketing), y consulta una cuenta con `GET /cuentas/48002`.

**Qué observar:** con k = 4 salen 83, 35, 51 y 30 hogares, con los nombres `hogares_tranquilos`, `paquete_poco_uso`, `uso_medio` y `gran_consumo`, que el script escribe en el campo `segmento` (a Elena le toca `uso_medio`). Tres grupos se separan por cuánto usan (205, 735 y 1.678 GB) y el cuarto se parte del de menor uso por lo que pagan (US$36,90 contra US$59,50): eso es un segmento de producto, no de comportamiento. Con k = 5 aparece un grupo de solo 9 hogares: en cuanto el negocio pregunta «¿qué le digo a estos?», no hay una respuesta clara, y entonces el grupo es un artefacto del algoritmo. El número de grupos es el que le sirve al negocio, no el que baja más la suma de distancias.

> **Un caso real.** Un operador FTTH de la región armó sus segmentos con un algoritmo y los presentó con orgullo: once grupos, con nombres como «Fibra familiar premium». A los dos meses nadie los usaba, porque ventas no sabía qué decirle a cada uno y servicio no tenía una cola distinta para ninguno. El operador volvió a empezar con otro orden: primero listó las cinco decisiones que ya tomaba (a quién llamar, a quién ofrecer mejora, a quién retener, a quién dejar en paz, a quién escalar) y después pidió un grupo para cada decisión. Terminó con cuatro segmentos, tres escritos por una persona y uno encontrado por el algoritmo. Los cuatro se usan todos los días.

> **En la práctica.** En cualquier empresa con clientes pasa lo mismo. Un banco separa a sus clientes por saldo, uso de la tarjeta y antigüedad; una empresa de seguros, por tipo de póliza y años sin siniestros; una tienda de ropa, por frecuencia y monto de compra. El algoritmo cambia, la regla es la misma: **cada segmento nace de una decisión que ya se toma.** Si no hay una acción distinta para el grupo, no hay segmento, hay un reporte.

Lo que te llevas: **un segmento es una consulta guardada con un nombre y un uso; si nadie lo trata distinto, no es un segmento.**

### Pruébate

- **¿Qué es un segmento en el CRM del curso?**
  Respuesta: Una condición guardada con un nombre y un uso. No guarda personas: guarda la regla, y cada vez que se usa el CRM cuenta quién la cumple hoy.
- **¿Cuál es la diferencia entre un segmento estático y uno dinámico, y cuándo usas cada uno?**
  Respuesta: El estático es una lista congelada y sirve para medir una decisión pasada, por ejemplo a quién se le mandó una campaña. El dinámico es la consulta, se recalcula y sirve para decidir hoy, como el tablero de clientes en riesgo.
- **¿Por qué se estandarizan las columnas antes de usar k-means?**
  Respuesta: Porque el algoritmo mide distancias: una columna con números grandes, como los gigas, manda sobre otra con números chicos, como las horas pico. Estandarizar deja todas con la misma importancia.
- **Un algoritmo separó dos grupos que usan casi igual el servicio pero uno paga unos US$37 y el otro unos US$60. ¿Qué tipo de segmento es?**
  Respuesta: Es un segmento de producto (tiene o no tiene extras), no de comportamiento. Sirve si alguien lo trata distinto, pero hay que llamarlo por lo que es.
- **Con k = 5 aparece un grupo más que baja la suma de distancias. ¿Es mejor que k = 4?**
  Respuesta: No necesariamente. La suma baja siempre al agregar grupos. Es mejor solo si el negocio sabe qué hacer distinto con el grupo nuevo; si no, es un artefacto.
- **¿Por qué hay que probar varios arranques de k-means y qué pasa con la suma de distancias si se usa uno solo?**
  Respuesta: Porque k-means puede quedarse en un mal arreglo según dónde se pongan los primeros centros: con un solo arranque fijo, k = 4 dio una suma peor que la de k = 3 (284,6 contra 234,2). El mejor de diez arranques baja siempre al agregar grupos.
- **¿Por qué un cliente suspendido por mora no debería recibir una oferta de televisión?**
  Respuesta: Porque su segmento de ciclo de vida pide otra acción: ponerse al día. Ofrecerle algo nuevo mientras debe confunde al cliente y ensucia la medición de la campaña.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se dibuja el método del codo (*elbow method*) y qué otros métodos hay para elegir k?
   Pista: busca «elbow method k-means».
2. ¿Qué es el coeficiente de silueta (*silhouette score*) y qué dice de un grupo?
   Pista: busca «silhouette score scikit-learn».
3. ¿Qué segmentos clásicos produce el análisis RFM, como «campeones» o «en riesgo», y cómo se ponen los puntos de corte de cada letra?
   Pista: busca «RFM segmentation quintiles».
4. ¿Qué diferencia hay entre k-means y un agrupamiento jerárquico, y cuándo conviene el segundo?
   Pista: busca «hierarchical clustering dendrogram».
5. ¿Qué es el sesgo de un algoritmo de segmentación cuando un grupo termina coincidiendo con una zona o un grupo de personas?
   Pista: busca «fairness in customer segmentation».

### Para saber más

- [scikit-learn: KMeans (inglés)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html) · referencia
- [scikit-learn: agrupamiento (inglés)](https://scikit-learn.org/stable/modules/clustering.html) · referencia
- [pandas: groupby (inglés)](https://pandas.pydata.org/docs/reference/groupby.html) · referencia
- [Arquitectura de sistemas de un telco: la vida del cliente](https://aaramirez.github.io/arquitectura-de-sistemas-telco/15-la-vida-del-cliente.html) · lectura
- [Cobranza, corte y reconexión: curso BSS](https://aaramirez.github.io/bss/10-cobranza.html) · lectura
