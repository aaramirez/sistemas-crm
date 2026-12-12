---
titulo: "Demanda sin cobertura y nuevos despliegues"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 05 de 21"
url: https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Demanda sin cobertura y nuevos despliegues

*Cuando la respuesta a «¿llega la fibra?» es «todavía no», la persona no se pierde: se anota con su dirección y su permiso. Este capítulo muestra cómo esa lista se convierte en un mapa de calor, en una preventa y en un argumento para decidir dónde construir, y qué hace el CRM el día en que llega la red.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html.

Hasta ahora, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) de Fibra Ejemplo respondía «sí» y vendía. Pero el [capítulo 04](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html) dejó una pregunta abierta: ¿qué se hace con la gente a la que la respuesta es «no» o «todavía no»? Si el CRM solo sabe vender, cada una de esas consultas es una venta perdida y además un dato tirado: alguien dijo, con su dirección en la mano, «yo quiero esto». Este capítulo trata de ese dato. Un prospecto sin cobertura se guarda con su dirección y su permiso, se junta con los vecinos en un mapa, ayuda a decidir dónde construir y, el día en que llega la fibra, se convierte en la primera campaña de ventas.

## La fila antes de abrir la tienda

> **Imagínalo así.** Imagina una panadería nueva que todavía está en obra. Un sábado, a las siete de la mañana, ya hay gente parada frente a la puerta cerrada. Un dueño distraído los deja ir y no vuelve a pensar en ellos. Uno atento sale con una libreta: anota el nombre, qué pan quiere y si puede avisarle por teléfono. Cuando abre la puerta tiene una lista de clientes, sabe de qué calle vienen y cuántos panes hornear la primera mañana. Si además la fila apareció en la esquina de una calle donde pensaba abrir una segunda panadería, ya sabe cuál calle conviene. La lista de espera de un proveedor de internet hace lo mismo con direcciones en vez de calles.

La diferencia entre el dueño distraído y el atento no es la libreta: es que el segundo guardó **tres datos**. Quién es (para poder avisarle), dónde está (para saber dónde construir) y si le gusta que le avisen (para poder escribirle sin molestarlo). Sin cualquiera de los tres, la fila es ruido. Con los tres, es **demanda sin cobertura** (*unserved demand*): ventas que existen y todavía no se pueden entregar.

En Fibra Ejemplo, Las Acacias tiene red desde noviembre de 2025. Los Robles, el barrio vecino al este, no: la empresa planea construirlo y todavía no lo hizo. Villa Sol, al norte, tampoco tiene red; El Mirador, al sur, está en construcción. Las tres zonas aparecen en el mapa del [laboratorio del capítulo 04](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html) y son las que alimentan la lista de este capítulo.

*En otra empresa se ve igual: una instaladora de paneles solares que todavía no llega a una ciudad, un seguro que aún no se vende en una provincia, un curso que se llenó, un mueble que no hay en bodega. En todos, quien pregunta y no puede comprar es demanda que se guarda o se pierde.*

## La lista de espera

La **lista de espera** (*waitlist*) es la tabla donde el CRM guarda a quien pidió el servicio en una dirección que todavía no se puede atender. No es un campo suelto ni una nota en un correo: es un registro con campos fijos, ligado a la oportunidad que le dio origen. En el proyecto del curso se llama `lista_espera`, y cada anotación guarda:

| Campo | Para qué sirve | Ejemplo (Clara Vargas, Los Robles) |
|---|---|---|
| `espera_id` y `op_id` | identificar la anotación y ligarla a la oportunidad de origen | `LE-0089`, `OP-10937` |
| `contacto_id` | la persona, para escribirle | `C-000944` |
| `direccion_id`, `barrio`, `zona`, `manzana`, `lat`, `lon` | dónde está: sirve para el mapa | `DIR-ROB-03-045`, Los Robles, manzana 3 |
| `plan_interes` | qué quiere comprar, para estimar el ingreso | Hogar 500 |
| `permiso_avisar` | si dijo que sí a que le avisen | sí |
| `anotada` y `estado` | cuándo se anotó y en qué punto va | 14 de octubre, 19:42; `esperando` |

Clara Vargas vive en la calle Nogal, en Los Robles. Consultó la cobertura en la web, el inventario de red (parte del **OSS**, *Operations Support Systems*, sistemas de soporte de la operación) respondió «no» ([figura 1](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-1)), y el formulario le ofreció «Avísame cuando pueda contratar». Marcó la casilla. Eso es todo lo que pasó de su lado; del lado del CRM, la anotación quedó con su plan de interés y con la oportunidad `OP-10937` todavía en la etapa «Nuevo».

*Diagrama: **El camino de un «no» que se guarda.** Cuatro participantes: Clara Vargas en la web, el CRM, el inventario de red del OSS y la planificación de red. ① Clara escribe su dirección. ② El CRM le pregunta al inventario si llega la fibra a `DIR-ROB-03-045`. ③ El inventario responde que la cobertura es «no». ④ El CRM le dice a Clara que todavía no hay red y le ofrece avisarle. ⑤ Clara acepta y marca el permiso. ⑥ El CRM guarda la anotación `LE-0089` con la oportunidad, el plan, el permiso y la fecha. ⑦ Cada semana, el CRM resume la demanda por zona para planificación de red. A la derecha, lo que queda guardado y lo que no: una anotación no reserva ningún puerto ni promete una fecha.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-1))

Tres detalles de diseño que parecen pequeños y no lo son:

- **El permiso es un dato, no un adorno.** La casilla «avísame» es el permiso de escribirle sobre este tema, y se guarda con su fecha. El [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) explica cómo se registra un permiso por canal y por propósito; aquí basta saber que quien no marcó la casilla se anota igual (sirve para el mapa), pero no recibirá ningún mensaje.
- **La anotación no promete nada.** No dice «te instalamos en marzo» ni reserva un puerto. Solo dice «esta persona, en esta casa, quiere este plan». Prometer una fecha sin tener la obra aprobada es la manera más rápida de enojar a un cliente.
- **La oportunidad sigue viva.** Que la factibilidad sea «no» no cierra la oportunidad como perdida: queda abierta con su factibilidad, y el CRM la saca de la lista cuando llega la red. Las reglas del embudo, incluido qué pasa con estas oportunidades en el pronóstico, están en el [capítulo 06](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html).

El proyecto de código tiene 148 anotaciones: 112 en Los Robles, 18 en Villa Sol y 18 en El Mirador. De las 148, 124 dieron permiso de avisarles y 24 no. Es un número que conviene recordar, porque cada paso del capítulo lo va a recortar. (Esos 124 son los permisos al anotarse; más adelante, en «Medir la preventa», se ve que un permiso al anotarse no basta para autorizar cada envío.)

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.* La práctica siguiente lee la tabla `lista_espera` de la base del proyecto y la resume. Necesitas Python 3.11 o más nuevo y el proyecto `crm-ejemplo` con su entorno virtual activado; el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) explica cómo instalarlo y el `README.md` del proyecto dice cómo cargar los datos. Los comandos van desde la raíz del proyecto.

### Práctica (en la terminal): Mira la lista de espera como la ve el CRM

Vas a cargar la base del proyecto y a resumir la tabla `lista_espera`: cuántos esperan en cada barrio, cuántos dieron permiso, qué planes piden, cuándo se anotaron y cuánto ingreso mensual sumarían.

```
python -m crm.cargar
python -m cap05.lista_de_espera
python -m cap05.lista_de_espera --clara
```

El programa une la lista con las oportunidades y con las direcciones por su identificador, y calcula el ingreso con los precios de la ficha del curso (Hogar 200 US$30, Hogar 500 US$45 y Hogar 1000 US$65, impuesto incluido). Una parte de la salida:

```
Anotadas: 148; con permiso de avisar: 124

Por plan de interés (solo con permiso):
Hogar 500     66
Hogar 200     38
Hogar 1000    20

Ingreso mensual que sumarían si todos contrataran (US$, con permiso):
El Mirador     695.0
Los Robles    4085.0
Villa Sol      630.0

Llegaron por la campaña robles-preventa-2026-10: 43
```

1. Compara las filas por barrio y estado con las 148 anotadas: ¿cuántas están en `preventa_reservada`?
2. Mira la tabla de anotadas por mes y busca cuándo cambia el ritmo.
3. Corre `--clara` y compara su fila con la tabla de este capítulo.

**Qué observar:** hasta septiembre se anotaban unas 8 personas al mes (74 en nueve meses); en octubre fueron 41 y en noviembre 33. El salto coincide con la campaña `robles-preventa-2026-10`, que empezó el 5 de octubre: 43 de las 148 anotaciones llegaron por ella. Los Robles reúne 94 interesados con permiso y US$4.085 al mes si todos contrataran; es una cota superior, no un pronóstico. Las 10 anotaciones en `preventa_reservada` son marcas de que la persona confirmó, no ventas.

## El mapa de calor: dónde se juntan los que esperan

Un listado de 124 nombres dice poco. Dibujado, dice dónde construir. Un **mapa de calor** (*heat map*) pinta cada interesado en su lugar y colorea más fuerte donde hay más. Con la lista de espera, la pregunta es concreta: ¿hay un lugar donde los interesados se juntan lo bastante como para justificar una obra?

Mirar el mapa a ojo funciona con 124 puntos y falla con 12.000. Por eso se usa un algoritmo que lo hace igual cada vez. El más usado para puntos en un mapa se llama **DBSCAN** (*Density-Based Spatial Clustering of Applications with Noise*, agrupamiento espacial por densidad con ruido), propuesto por Ester y otros en 1996. La idea cabe en una frase: un punto es parte de un grupo si tiene suficientes vecinos cerca. Dos números mandan:

- el **radio** (*eps*): hasta dónde se considera «cerca». Para Las Acacias, una manzana mide unos 105 metros de ancho; un radio de 100 metros es «la manzana de al lado».
- el **mínimo** (*min_samples*): cuántos puntos tiene que haber dentro del radio, contando al propio, para que el punto sea el **núcleo** (*core point*) de un grupo.

Quien no cae en ningún grupo es **ruido** (*noise*): una persona aislada, sin vecinos interesados. No es un error; es información. Un punto que está en el radio de un núcleo, sin ser núcleo él mismo, es un **borde** (*border point*) y se une al grupo ([figura 2](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-2)).

*Diagrama: **Cómo agrupa DBSCAN.** Un mismo conjunto de puntos agrupado con dos radios. A la izquierda, con el radio chico, hay dos grupos separados (uno azul y uno verde) y tres puntos sueltos, que son el ruido. A la derecha, con un radio mayor, un punto del medio conecta a los dos grupos y todo se junta en uno solo; quedan dos puntos sueltos. La línea punteada es el radio alrededor de un punto núcleo. La moraleja: el radio no es un detalle técnico, decide cuántas zonas ve el negocio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-2))

El radio importa más de lo que parece. Con los interesados con permiso de la lista (124), estos son los resultados reales del proyecto:

| Radio y mínimo | Grupos (interesados) | Sin grupo |
|---|---|---|
| 60 m, mínimo 10 | 39, 19 y 18, todos en Los Robles | 48 |
| 100 m, mínimo 8 | Los Robles 89, El Mirador 16, Villa Sol 8 | 11 |
| 150 m, mínimo 8 | Los Robles 94, El Mirador 16, Villa Sol 11 | 3 |

Con 60 metros, Los Robles se parte en tres núcleos: el barrio parece pequeño. Con 100 metros, es una sola zona de 89. Con 150, ya no hay casi ruido, y Villa Sol pasa de 8 a 11 porque se le pegan vecinos más lejanos. No hay un radio «correcto»: hay uno **razonable** para la pregunta. Aquí la pregunta es «¿en qué zona se justifica una obra?», y una obra cubre varias manzanas, así que 100 metros es una buena elección.

> **Laboratorio interactivo: El mapa de calor de la espera**
>
> Los 148 interesados de la lista de espera sobre las manzanas de Las Acacias y sus barrios vecinos. Mueve el radio de agrupación y el mínimo para formar un grupo (los dos números de arriba) y mira cómo se parten o se juntan las zonas. El tercer control, el umbral de preventa, se explica en la sección siguiente: déjalo en 40 por ahora. Anota interesados nuevos con el botón o tocando una casa del mapa, y mira cómo una manzana pasa de fría a caliente.
>
> Los 148 interesados son los de `datos/lista_espera.csv` (Los Robles 112, Villa Sol 18, El Mirador 18); 124 dieron permiso de avisarles. Con radio 100 m y mínimo 8 es el resultado de `python -m cap05.mapa_de_calor`. Los que anotes aquí son del laboratorio y no existen en el proyecto: tocar una casa del mapa también anota a un interesado en ella.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-lab-1

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio de arriba.* En Python, la agrupación son tres líneas. `DBSCAN` de `scikit-learn` (una biblioteca de Python con algoritmos de aprendizaje automático) acepta la distancia **haversine**, la de la superficie de una esfera, que pide los puntos en radianes y el radio como fracción del radio de la Tierra:

```
coordenadas = np.radians(puntos[["lat", "lon"]].to_numpy())
grupo = DBSCAN(eps=radio_m / 6_371_000, min_samples=minimo, metric="haversine").fit_predict(coordenadas)
puntos = puntos.assign(grupo=grupo)      # -1 es el ruido
```

El mapa se dibuja con `folium`, una biblioteca que arma mapas web. Las coordenadas del proyecto son inventadas (un punto cerca de la latitud 0,01 y la longitud 0,02 no es ningún barrio real), así que el mapa no lleva fondo de calles: se pide `tiles=None` y quedan solo los puntos y el calor.

### Práctica (en la terminal): Agrupa a los interesados y dibuja el mapa de calor

Vas a correr DBSCAN sobre la lista de espera, cambiar el radio y el mínimo, y escribir un mapa que se abre en el navegador. Los resultados deben coincidir con el laboratorio de arriba.

```
python -m cap05.mapa_de_calor
python -m cap05.mapa_de_calor --radio 60 --minimo 10
python -m cap05.mapa_de_calor --barrido
python -m cap05.mapa_de_calor --todas
```

La primera línea usa los valores del curso (radio de 100 metros, mínimo de 8 y umbral de preventa de 40) y escribe `cap05/salida/mapa_de_calor.html`; ábrelo en el navegador (necesita internet, porque `folium` carga sus bibliotecas de una **CDN**, *Content Delivery Network*, red de entrega de contenido). Esta es la salida de la primera:

```
Lista de espera: 148 anotadas, 124 con permiso de avisar. Se agrupan 124.

Radio 100 m, mínimo 8, umbral de preventa 40:

 grupo     barrio  interesados  manzanas  pasa
     0 Los Robles           89        13  True
     1 El Mirador           16         4 False
     2  Villa Sol            8         3 False

Sin grupo (ruido): 11 interesados.
```

1. Corre la segunda línea (radio 60, mínimo 10) y mira cómo cambian las zonas y cuántas pasan.
2. Corre el barrido: es la tabla de varios radios y mínimos de una vez.
3. Corre `--todas` para incluir a quien no dio permiso y compara el total del grupo de Los Robles.

**Qué observar:** con radio 100 y mínimo 8, Los Robles reúne 89 interesados en 13 manzanas y es la única zona que pasa el umbral de 40. Con radio 60 y mínimo 10, el grupo mayor tiene 39: le falta uno, y ninguna zona pasa. Con el radio de 40 metros y mínimo 8 no se forma ningún grupo: las 124 personas quedan sueltas. Con `--todas` (148 personas) Los Robles sube a 109 con el mismo radio. El mismo conjunto de datos da una zona, tres o ninguna según dos números; por eso esos números se escriben y se discuten, no se esconden.

La densidad también se mide por manzana, sin algoritmo: contar cuántos interesados hay en cada una. Con el radio de 100 metros, las manzanas con más gente dentro de un grupo son la 19 (11 interesados), la 2, la 8, la 13 y la 18 (10 cada una), todas de Los Robles. Esas son las manzanas que aparecen «calientes» en el laboratorio, y a las que una obra por etapas llegaría primero.

## Preventa por zona: cuántos justifican construir

Un grupo grande no es todavía una decisión. Para que sirva hace falta un número que se fije antes de mirar el mapa: el **umbral de preventa** (*pre-sale threshold*), la cantidad de interesados con permiso que tiene que haber en una zona para que Fibra Ejemplo la considere candidata a construir. En este curso el umbral es de **40 interesados con permiso de avisarles, dentro de un mismo grupo** (radio de 100 metros, mínimo de 8).

¿Por qué 40 y no 30 o 60? Porque se deriva de algo concreto, no se inventa. Cada puerto **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabit) de la central Norte atiende a 64 casas; en Las Acacias, el primer año se instaló en el 40 % de las casas, o sea, unas 26 por puerto. Si se supone que de cada 100 anotados contratan 60 cuando llega la red (un **supuesto**, no un dato), 40 anotados dan unos 24 clientes: más o menos lo que un puerto lleva el primer año. El umbral dice «aquí ya hay para llenar un puerto». Es una decisión del negocio, no una ley: otra empresa con otros costos usaría otro.

La **preventa** (*pre-sale*) va un paso más allá de la lista: es pedirle a quien se anotó un compromiso pequeño a cambio de la prioridad. En el proyecto, ese compromiso es el estado `preventa_reservada`: la persona confirmó su plan y su dirección en la campaña `robles-preventa-2026-10` y queda adelante en la fila. Hay 10 en ese estado, 8 en Los Robles. El proyecto solo guarda la marca; una empresa de verdad podría pedir además un pago pequeño reembolsable, y eso cambia mucho la calidad de la señal. Alguien que pone US$10 es un interesado mucho más seguro que alguien que marcó una casilla.

El compromiso tiene dos caras. De la empresa hacia el cliente: avisar primero y no prometer una fecha. Del cliente hacia la empresa: mantener su interés y su permiso. Por eso la preventa se escribe en términos de **prioridad**, no de reserva de un puerto: el inventario de red es el que asigna puertos, y solo cuando la fibra existe (la reserva y la asignación están en el capítulo [«Factibilidad, reserva y asignación» del curso OSS](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html)).

*Diagrama: **De 148 anotadas a una zona candidata.** Un embudo de cinco pasos con lo que queda en cada uno. ① 148 anotadas en la lista de espera. ② 124 con permiso de avisarles; se descartan 24. ③ 113 dentro de un grupo de radio 100 metros y mínimo 8; 11 quedan sueltas. ④ Tres grupos: Los Robles con 89, El Mirador con 16 y Villa Sol con 8. ⑤ Con el umbral de 40 pasa solo Los Robles. A la derecha, qué dato filtra cada paso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-3))

## Del CRM a la decisión de desplegar

El CRM no decide dónde se construye. Lo decide la planificación de la red, que sabe lo que cuesta pasar la fibra por una calle, dónde está la ruta y cuánta capacidad queda en la central (el diseño de la planta externa está en el curso [GPON](https://aaramirez.github.io/gpon/temario.html) y la parte de inventario, en el capítulo [«Inventario físico» de OSS](https://aaramirez.github.io/oss/03-inventario-fisico.html)). Lo que el CRM aporta es la mitad de la cuenta: **cuánta gente quiere comprar, dónde está y cuánto pagaría**.

Por eso la entrega de datos de comercial a planificación es un resumen, no una lista de personas: por zona, los interesados con permiso, el plan de cada uno, el ingreso mensual que sumarían y la tendencia (cuántos se anotaron esta semana). Un ejemplo con el costo como **supuesto**, no como dato del proyecto ([figura 4](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-4)):

- Los Robles tiene 300 casas. Si pasar la fibra por una casa costara US$300, la obra sería de US$90.000.
- Si Los Robles se parece a Las Acacias, el primer año contrataría el 40 % de las casas: 120 clientes.
- El precio medio de lo que piden los 94 anotados con permiso es US$43,46 (US$4.085 en total, dividido entre 94). Con 120 clientes, el ingreso es de US$5.215 al mes.
- Recuperar la obra tardaría unos 17 meses, sin contar el margen ni los costos de operar.

(Se usan los 94 anotados con permiso de toda la zona y no los 89 del grupo de DBSCAN con radio de 100 metros: el grupo sirve para decidir si la zona pasa el umbral, y la cuenta de ingresos y de penetración mira a todos los que se anotaron en el barrio, incluidos los 5 que quedaron sueltos; con un radio de 150 metros el grupo ya tiene los 94.) Los 94 anotados con permiso son el 31 % de las casas de Los Robles. No son 120 clientes, pero es un buen indicio de que el 40 % no es un sueño. Ese es el verdadero valor de la lista: **convierte una suposición («creemos que a la gente le interesa») en evidencia con dirección**.

*Diagrama: **La demanda y el costo, cada uno con su dueño.** A la izquierda, barras de interesados con permiso por zona: Los Robles 94, El Mirador 16 y Villa Sol 14, con una línea punteada en el umbral de 40; solo Los Robles la cruza. A la derecha, el costo de construir con supuestos de ejemplo: 300 casas a US$300 cada una, US$90.000. Debajo, la cuenta: 120 clientes a US$43,46 de promedio dan US$5.215 al mes y la obra se recupera en unos 17 meses, sin margen. La demanda la pone el CRM; el costo, planificación de red.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-4))

Dos cuidados con ese resumen. Primero, **contar personas, no llamadas**: una persona que consultó cinco veces es un interesado, no cinco; por eso la lista de espera cuelga de la persona y de la oportunidad, y la deduplicación del [capítulo 02](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) cuenta. Segundo, **no confundir interés con permiso**: los 24 interesados sin permiso cuentan para el mapa (dicen dónde hay demanda) pero no para la lista de personas a quienes se escribe.

El mapa de calor también sirve a otras áreas: la segmentación geográfica del [capítulo 11](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html) usa el mismo mapa para armar territorios de vendedores, y el vendedor puerta a puerta (Octavio Montalbán cubre Los Robles, Villa Sol y El Mirador) sabe a qué manzanas ir cuando llegue la red.

## La zona se habilita: la campaña que sale sola

Pasan los meses, la obra termina y el inventario de red marca la zona como «con cobertura». Si ese momento depende de que alguien se acuerde de la lista, la lista no sirve. La idea es que **la habilitación de la zona dispare la campaña**: el inventario avisa («zona habilitada») y el CRM actúa solo ([figura 5](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-5)).

*Diagrama: **Cuando llega la red.** Cinco participantes: el inventario de red, el CRM, WhatsApp, Clara Vargas y la agenda de campo. ① El inventario marca Los Robles como zona con cobertura. ② El CRM busca la lista de espera de la zona, deja solo a quien dio permiso y la ordena. ③ El CRM manda la primera oleada de mensajes con una plantilla aprobada. ④ El mensaje llega a Clara: «ya llegó la fibra». ⑤ Ella responde y se abre la ventana de 24 horas. ⑥ El CRM le pregunta a la agenda de campo qué citas hay libres. ⑦ Se confirma la cita, la factibilidad de la oportunidad pasa de «no» a «sí» y la anotación sale de la lista. A la derecha, qué pasa con quien espera su turno.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-diagrama-5))

Hay tres decisiones, y las tres se pueden equivocar.

**A quién se le escribe primero.** Con 94 personas esperando no se les escribe a todas el mismo lunes: las cuadrillas no instalan 94 casas en una semana. La lista se ordena con una regla clara y publicada: primero quienes tienen `preventa_reservada` (el compromiso se premia), después por fecha de anotación (quien llegó primero, primero), y como criterio alternativo por plan más alto. La regla se elige por negocio, no por azar, y se explica a la gente que se anotó.

**Por qué canal y con qué permiso.** Cada contacto tiene su canal preferido: de los 124 con permiso, 70 prefieren WhatsApp, 24 correo, 12 **SMS** (*Short Message Service*, servicio de mensajes cortos) y 18 una llamada. Si el canal es WhatsApp, a la fecha de este curso un negocio que escribe primero fuera de la ventana de 24 horas debe usar una **plantilla** (*message template*) aprobada de antemano, y la ventana solo se abre cuando la persona responde ([guía de Meta](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-messages)). El [capítulo 12](https://aaramirez.github.io/sistemas-crm/12-los-canales.html) explica las reglas de cada canal. Y una advertencia: «avísame cuando pueda contratar» es permiso para **avisar que llegó**, no para mandar ofertas; una oferta o un descuento exige el consentimiento de marketing del canal ([capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html)).

**Cuántos y cuándo.** Si se escribe a más gente de la que se puede instalar, las citas se desbordan y quien espera se enfría. Si se escribe a pocos, la agenda se queda vacía. Por eso la campaña se manda en **oleadas** (*waves*): la primera es del tamaño de la capacidad de instalación dividida por la tasa de respuesta esperada. Con 30 instalaciones posibles en la semana y una respuesta supuesta del 35 %, la primera oleada es de unas 86 personas. Después se mide cuántos respondieron y se ajusta la segunda. Los números del laboratorio son supuestos; la tasa real se mide con la primera oleada (ver la sección siguiente).

También entra el orden de atención en el terreno: la agenda de instalaciones se arma por **manzana**, no por la fecha de anotación, para que una cuadrilla haga varias casas seguidas en la misma calle. Es un equilibrio entre justicia (quien llegó primero) y eficiencia (que la cuadrilla no cruce el barrio): en la práctica se mezcla, y se le explica a la gente.

> **Laboratorio interactivo: Llega la red**
>
> Habilita Los Robles, Villa Sol o El Mirador y mira la campaña que se dispara: elige el orden de atención, el tamaño de la primera oleada, la capacidad de las cuadrillas y la tasa de respuesta (los dos últimos son supuestos). Avanza día a día y mira cuántas citas se piden frente a las que caben. Desactiva el permiso y mira lo que pasa cuando se le escribe a quien no lo dio.
>
> La lista, los planes, las fechas de anotación, los canales preferidos y las reservas de preventa son los de `datos/lista_espera.csv` y `datos/contactos.csv`. Las instalaciones de la semana y el porcentaje que responde son **supuestos** del laboratorio: en los datos todavía no hay una zona habilitada, así que no hay una tasa medida. El lunes de ejemplo es el 14 de diciembre de 2026.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html#05-lab-2

## Medir la preventa

La preventa es una apuesta, y como toda apuesta se mide. Con honestidad, hay que decir hasta dónde llegan los datos del proyecto: **todavía no hay una zona habilitada**, así que no hay una conversión real que reportar. Lo que sí hay son 10 anotaciones en `preventa_reservada` y 148 en total. El resto de esta sección dice cómo se medirá cuando llegue la red.

Una cautela sobre los «124 con permiso»: son quienes marcaron la casilla al anotarse. Lo que cuenta cada vez que se escribe es el permiso vigente del canal en ese momento: el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) revisa los 124 envíos de la campaña `robles-preventa-2026-10` (del 5 de octubre al 26 de noviembre) y encuentra que 25 salieron sin un permiso válido. La lista dice a quién se puede avisar; cada envío se comprueba contra el registro de permisos.

| Indicador | Qué responde | Cómo se calcula |
|---|---|---|
| Respuesta a la oleada | ¿cuántos de los avisados piden cita? | citas pedidas ÷ mensajes de la oleada |
| De cita a instalación | ¿cuántas citas terminan en servicio activo? | instalados ÷ citas agendadas |
| Conversión de la lista (*conversion*) | ¿cuántos anotados se vuelven clientes? | clientes activos de la zona que estaban en la lista ÷ anotados con permiso, a 30 y a 90 días |
| Tiempo hasta instalar | ¿cuánto espera quien dijo sí? | días entre la habilitación y la activación |
| Penetración de la zona (*penetration*) | ¿se cumple el 40 % del primer año? | clientes de la zona ÷ casas de la zona |

Dos cosas separan una medición buena de una que engaña. La primera es la **frescura**: una lista de espera envejece. Alguien que se anotó en enero y recibe el mensaje en diciembre tal vez ya contrató con otro; conviene medir la conversión por mes de anotación y no esperar la misma cifra de enero que de noviembre. La segunda es **qué se compara**: la conversión de la lista se compara con la de un prospecto normal de Las Acacias (cuya tasa de cierre de ventas nuevas es del 27,6 %, [capítulo 06](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html)), no con cero. Y para saber si la campaña de aviso *causó* la compra, o si esas personas iban a comprar de todos modos, hace falta un grupo de control, que es tema de los capítulos [13](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html) y [17](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html).

Si la zona se habilita y la conversión sale baja, no siempre es culpa de la campaña: puede ser el precio de la competencia, la espera demasiado larga o una instalación difícil. Por eso el seguimiento llega hasta el motivo de pérdida de cada anotado, y esos motivos alimentan el análisis de pérdidas del embudo.

> **Un caso real.** Un operador de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región decidía qué barrio construir según las llamadas que recibía de cada uno. Un barrio parecía el primero de la fila hasta que el área comercial contó **personas únicas con dirección**: casi todas las llamadas eran de unas pocas personas que insistían. Otro barrio, con menos llamadas, tenía el triple de interesados distintos, juntos en pocas manzanas. El orden de las obras cambió. La lección: la demanda se cuenta por personas y por lugar, y se cuenta antes de construir, no después.

Lo que te llevas: **un «todavía no» es demanda: guardada con dirección y permiso, decide dónde crecer y se convierte en venta el día que llega la red.**

### Pruébate

- **¿Qué tres datos hacen que una lista de espera sirva y no sea solo ruido?**
  Respuesta: Quién es (para poder avisarle), dónde está (para ubicarlo en el mapa y decidir dónde construir) y si dio permiso de que le avisen (para poder escribirle sin molestarlo).
- **¿Por qué una anotación en la lista de espera no reserva un puerto ni promete una fecha?**
  Respuesta: Porque el inventario de red asigna puertos solo cuando la fibra existe; prometer una fecha sin obra aprobada genera enojo. La anotación solo dice «esta persona, en esta casa, quiere este plan».
- **En DBSCAN, ¿qué hace el radio y qué pasa si se achica demasiado?**
  Respuesta: Define qué tan «cerca» se considera para ser vecino; si se achica, las zonas se parten en grupos pequeños y muchos puntos quedan como ruido, de modo que ninguna zona alcanza el umbral. En el proyecto, con radio de 60 metros y mínimo 10, el grupo mayor tiene 39 y ninguna zona pasa el umbral de 40.
- **¿Por qué el umbral de preventa es de 40 interesados con permiso?**
  Respuesta: Es una decisión de negocio derivada de la capacidad de un puerto: un puerto GPON atiende 64 casas y, con el 40 % del primer año, unas 26; si contrata el 60 % de los anotados (un supuesto), 40 anotados dan unos 24 clientes.
- **¿Qué diferencia hay entre estar en la lista con permiso y sin permiso?**
  Respuesta: Las dos cuentan para el mapa, porque dicen dónde hay demanda, pero solo a quien dio permiso se le escribe cuando llega la red.
- **¿Por qué la primera oleada de mensajes no incluye a toda la lista?**
  Respuesta: Porque las cuadrillas no instalan toda la lista en una semana; se escribe a tantas personas como la capacidad dividida por la tasa de respuesta esperada, para no desbordar las citas ni dejar la agenda vacía.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué no basta el teorema de Pitágoras sobre la latitud y la longitud para medir la distancia entre dos casas, y cuánto se equivoca?
   Pista: busca «equirectangular approximation versus haversine error».
2. ¿En qué se diferencian DBSCAN y HDBSCAN, y cuándo conviene el segundo?
   Pista: busca «HDBSCAN versus DBSCAN varying density».
3. ¿Qué es una estimación de densidad por núcleo (*kernel density estimation*) y cómo se relaciona con un mapa de calor?
   Pista: busca «kernel density estimation heat map».
4. ¿Por qué los mapas web usan la proyección Web Mercator y qué deforma?
   Pista: busca «Web Mercator projection distortion».
5. ¿Cuántos metros mide un grado de latitud y cuántos un grado de longitud, y por qué el segundo cambia con la latitud?
   Pista: busca «length of a degree of latitude and longitude».

### Para saber más

- [DBSCAN en scikit-learn](https://scikit-learn.org/stable/modules/clustering.html#dbscan) · referencia
- [DBSCAN (artículo de Wikipedia)](https://en.wikipedia.org/wiki/DBSCAN) · lectura
- [folium: mapas con Python](https://python-visualization.github.io/folium/latest/) · referencia
- [Factibilidad, reserva y asignación, capítulo 5 del curso OSS](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html) · lectura
