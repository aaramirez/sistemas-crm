---
titulo: "Órdenes de campo, garantía y reincidencias"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 10 de 21"
url: https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Órdenes de campo, garantía y reincidencias

*Cuando un caso necesita que alguien vaya a la casa, el CRM no manda a nadie: pide la visita, sigue su estado y avisa al cliente. Este capítulo muestra qué ve y qué decide el CRM en ese camino, cómo sabe si la visita está en garantía y cómo detecta al cliente al que la misma falla le vuelve a pasar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html.

El [capítulo anterior](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html) dejó a Lucía con un caso abierto y un reloj de SLA corriendo. Este resuelve lo que pasa cuando el caso no se arregla por teléfono: hace falta una visita, y el CRM de Fibra Ejemplo tiene que pedirla, seguirla, avisar al cliente y, después, acordarse de si la falla vuelve.

El miércoles 21 de octubre de 2026, a las 7:31, Carmen Díaz (cuenta 48214) escribe por WhatsApp: la luz de su **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de su casa) está roja. Su mensaje abre el caso `CS-20465`; el asistente automático (*bot*) le pide reiniciar el equipo, Lucía le responde a las 7:48 y, como no basta, a las 7:50 pide una visita. El **FSM** (*Field Service Management*, gestión del servicio en campo), el sistema de la fuerza de campo, crea la orden y se la asigna a Raúl. Cada sistema le pone su propio número a esa orden: en el CRM es `OT-61384` y en el sistema de campo es `OT-30165`; es la misma visita. Raúl encuentra un **latiguillo** (*patch cord*, el cable corto que une la roseta de la pared con el equipo) pisado bajo el sillón, lo cambia y cierra la orden a las 11:55; a las 12:20, cuando Carmen confirma que ya tiene internet, el caso se resuelve. En ningún momento el CRM mandó a nadie, pero en todo momento supo dónde estaba el caso: avisó a Carmen de la cita y del cierre y dejó cada paso en su línea de tiempo.

Meses antes, la casa 333 había pasado por algo parecido, con un final distinto: la visita no le costó nada al cliente, y se le cobró a quien instaló. Lo que separa los dos finales es un dato que el CRM guarda y la fuerza de campo no necesita: **cuándo y quién instaló**. De eso trata la mitad de este capítulo. La otra mitad trata de un número que el CRM calcula mejor que nadie, porque tiene la historia completa del cliente: cuántos clientes vuelven a tener la misma falla.

## La analogía del taller mecánico

> **Imagínalo así.** Llevas el auto a un taller grande. En la recepción te atiende una persona que anota qué ruido hace, te pregunta tu teléfono, te dice cuánto tardará y, cuando el auto está listo, te avisa. No toca el auto. En el fondo, los mecánicos hacen el trabajo, con sus herramientas, sus turnos y su bodega de repuestos, y la recepción no sabe cómo se cambian unas pastillas. Pero la recepción sabe algo que el taller no anota: que este es el tercer reclamo de este mismo auto este mes, y que a este dueño hay que llamarlo antes de que lo llame él. La recepción es el sistema de atención al cliente. El taller es la fuerza de campo.

Esa división no es un detalle de diseño: es lo que evita que dos sistemas intenten ser dueños de lo mismo. El taller sabe de técnicos, rutas, materiales y horarios; la recepción sabe de personas, promesas e historia. Cuando se mezclan, el CRM termina con una pantalla de despacho que nadie usa y el FSM con un campo de «tono de voz del cliente» que nadie llena.

## Del caso a la orden: seis tipos de visita

Una **orden de trabajo** (*work order*) es la instrucción de ir a un lugar a hacer algo concreto. Las del proyecto del curso, `crm-ejemplo`, llevan los seis tipos que usa Fibra Ejemplo. En los datos hay 431 órdenes:

| Tipo | Qué es | Órdenes | De dónde nace |
|---|---|---|---|
| `instalacion` | Poner el servicio en una casa nueva | 233 | La venta ganada ([capítulo 07](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html)), no un caso |
| `reparacion` | Arreglar una falla que no está cubierta por garantía | 62 | Un caso de «sin internet» o «Wi-Fi lento» |
| `reparacion_garantia` | El mismo trabajo, con otro responsable del costo | 43 | Un caso, con la garantía confirmada |
| `cambio_equipo` | Reemplazar la ONT (o el decodificador) | 36 | Un caso en que la reparación no alcanza |
| `retiro` | Recoger los equipos de quien se dio de baja | 32 | La baja de la cuenta, no un caso |
| `traslado` | Mover el servicio a otra dirección | 25 | Un caso de mudanza |

Fíjate en la primera fila: la instalación nace de una venta, no de un reclamo, y el retiro, de la baja de la cuenta. Las otras cuatro nacen de un caso. Solo 166 de las 431 órdenes están enlazadas a un caso (`caso_id`); las 265 restantes son las instalaciones y los retiros. Esa columna es el vínculo que más va a importar en este capítulo: sin ella no se puede preguntar «¿qué visita resolvió este reclamo?».

Todas las órdenes de reparación del proyecto, de garantía o no, dejan en `causa` lo que el técnico encontró: `ont_falla`, `conector_sucio`, `latiguillo`, `corte_fibra`. Esa causa la escribe el técnico al cerrar, y es la llave de casi todo lo que sigue. Los nombres son los cortos del CRM: la causa `latiguillo` es la que el técnico cierra en el sistema de campo como `CASA-LATIGUILLO-DANADO` (daño en la casa, del cliente o de terceros), como el de Carmen. Para simplificar, el CRM del proyecto la trata como una causa de instalación; en una operación real habría que separar el latiguillo mal fijado por quien instaló del dañado en la casa, porque solo el primero es garantía de mano de obra. Los tipos de orden y sus reglas están a fondo en [Gestión de servicio en campo, tipos de orden](https://aaramirez.github.io/gestion-de-servicio-en-campo/02-tipos-de-orden.html).

## Quién es dueño de qué

Una pregunta simple ordena todo el capítulo: ¿qué sistema puede cambiar este dato?

- **La orden y el despacho** (quién va, cuándo, con qué ruta y qué material) viven en la fuerza de campo y, para las órdenes de servicio de la red, en el **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones: la red, la activación y las órdenes de servicio). Están a fondo en [Gestión de servicio en campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/) y en el capítulo [«Fuerza de campo»](https://aaramirez.github.io/oss/09-fuerza-de-campo.html) de OSS.
- **El ticket técnico** (*trouble ticket*, el registro de una falla de la red que se sigue hasta repararla), el de la falla cuando una alarma agrupa a muchos clientes, vive en el **NMS** (*Network Management System*, sistema de gestión de la red; [curso NMS](https://aaramirez.github.io/nms/)).
- **El caso y la relación con el cliente** viven en el CRM: quién reclamó, por qué canal, qué se le prometió, cuándo se le avisó y qué estado de ánimo tiene su historia.

Lo que sigue de este capítulo es lo que el CRM guarda y calcula **desde su lado**: el caso, el estado de la orden que le llega, la fecha de instalación para decidir la garantía y el indicador de reincidencia. Fuera del CRM quedan el cálculo de rutas, el despacho y el reclamo al fabricante. La [integración entre el CRM y el FSM](https://aaramirez.github.io/gestion-de-servicio-en-campo/16-integraciones.html) se cuenta del otro lado.

*Diagrama: **Quién es dueño de qué.** Tres sistemas en fila, de izquierda a derecha, cada uno con sus datos: el CRM (el caso, el cliente, el aviso y la historia), el FSM, la fuerza de campo y el OSS (la orden, el técnico, la agenda y el material) y el NMS (el ticket técnico y las alarmas). Dos flechas unen el CRM con el FSM: «pide la visita» hacia el FSM y «estado de la orden» de vuelta. Debajo del CRM, la regla: el CRM guarda el vínculo entre el caso y la orden, no la orden entera. Una franja inferior muestra a Carmen y el caso `CS-20465` cruzando los tres.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-diagrama-1))

## El estado vuelve al CRM y se vuelve aviso

Que el CRM no sea dueño de la orden no significa que no deba conocerla. Cada vez que la orden cambia de estado, el FSM lo publica, y el CRM lo guarda como una actividad en la [línea de tiempo del cliente](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html) y decide si avisar. Los estados que cuentan son pocos: **agendada**, **técnico en camino**, **en sitio**, **cerrada** y **fallida**.

El CRM hace tres cosas con cada estado:

1. **Lo registra.** La línea de tiempo de Carmen tiene: «orden agendada», «técnico en camino» y «orden cerrada, causa: latiguillo». Cualquier agente que la abra ve la historia sin llamar al taller.
2. **Actualiza el caso.** Una orden cerrada con éxito no cierra el caso: el caso se resuelve cuando el cliente confirma, o cuando pasan unas horas sin nueva queja. Una orden **fallida** (el técnico fue y no pudo, o nadie abrió la puerta) devuelve el caso a la cola y puede generar otra orden. En los datos del proyecto hay 6 órdenes fallidas.
3. **Avisa.** La cita y el «técnico en camino» son mensajes de utilidad, y el CRM elige el canal que el cliente prefiere (el [capítulo 12](https://aaramirez.github.io/sistemas-crm/12-los-canales.html) explica cómo). La regla que más se rompe: avisar una sola vez cada estado, aunque el FSM repita el evento. Es la misma **idempotencia** (*idempotency*: repetir la misma operación no cambia el resultado) del [capítulo 07](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html).

*Diagrama: **Los estados de una orden y lo que hace el CRM con cada uno.** Tres participantes: el FSM, el CRM y la clienta. ① El FSM publica «agendada»; el CRM la registra en la línea de tiempo. ② El CRM le avisa la cita a la clienta. ③ «Técnico en camino»: el CRM registra y avisa una sola vez. ④ «En sitio»: solo lo registra. ⑤ «Cerrada», con la causa: la registra y avisa, pero el caso todavía no se resuelve. ⑥ La clienta confirma que ya funciona y el CRM resuelve el caso. Si en cambio la orden queda «fallida», el CRM devuelve el caso a la cola y puede pedir otra orden.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-diagrama-6))

*Diagrama: **El caso de Carmen, de la luz roja al caso resuelto.** Seis participantes: Carmen, el asistente automático, Lucía, el CRM, el FSM y Raúl. El tiempo corre hacia abajo. ① A las 7:31, Carmen escribe por WhatsApp que su ONT tiene la luz roja y el CRM abre el caso `CS-20465`. ② El asistente le pide reiniciar el equipo. ③ A las 7:48, Lucía responde y prueba por el chat; no basta. ④ A las 7:50, el CRM pide una visita al FSM con el caso, la dirección y el síntoma. ⑤ El FSM crea la orden y se la asigna a Raúl: es la `OT-30165` en el FSM y la `OT-61384` en el CRM. ⑥ El CRM avisa la cita a Carmen y la registra en su línea de tiempo. ⑦ A las 11:55, Raúl cambia el latiguillo y cierra con la causa. ⑧ El FSM manda el estado «cerrada»; el CRM lo registra y avisa a Carmen. ⑨ A las 12:20, Carmen confirma que ya tiene internet y el CRM resuelve el caso. A la derecha, quién es dueño de cada tramo: el CRM del caso y del aviso, el FSM de la orden.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-diagrama-2))

## La garantía: cuándo y quién instaló

*Esta sección tiene código; si no programas, lee los párrafos y salta al laboratorio.*

La **garantía** (*warranty*) es la promesa de que, si algo falla por culpa de quien lo hizo o de quien lo fabricó, el costo no lo paga el cliente. En un operador hay dos:

- **La de la mano de obra** (*workmanship warranty*) cubre lo que quedó mal instalado: un conector sucio, un latiguillo mal fijado, un empalme flojo. La da quien hizo el trabajo, y si el instalador es un contratista como Cuadrillas del Valle, es el contratista quien paga la visita.
- **La del equipo** (*equipment warranty*) cubre la falla del aparato, la ONT que deja de encender. La da el fabricante, y el operador reclama el cambio con un proceso de devolución, el **RMA** (*Return Merchandise Authorization*, autorización de devolución de mercancía), que se cuenta en [Gestión de servicio en campo, garantías y RMA](https://aaramirez.github.io/gestion-de-servicio-en-campo/12-garantias-y-rma.html).

Los plazos son un acuerdo comercial: cada operador y cada contrato negocian los suyos. En el proyecto del curso se usan **60 días desde la instalación** para las causas de instalación (conector, latiguillo, empalme, configuración) y **12 meses** para el equipo (la ONT). El curso de campo usa otros plazos, de 30 y 365 días, porque son otro ejemplo con otro contrato: lo que no cambia es la estructura, y aquí la que importa es la del CRM.

**El CRM decide con tres datos.** No tiene que preguntarle al cliente nada: le bastan la fecha de instalación (la fecha de alta de la cuenta, que el CRM ya guarda), la causa que dice el técnico al cerrar y quién instaló. Las reglas del proyecto caben en una función:

```
CAUSAS_DE_INSTALACION = {"conector_sucio", "latiguillo", "empalme", "configuracion"}   # 60 días
CAUSAS_DE_EQUIPO = {"ont_falla"}                                                          # 12 meses

def en_garantia(causa, instalada, fecha_caso):
    dias = (fecha_caso - instalada).days
    if causa in CAUSAS_DE_INSTALACION:
        return 0 <= dias <= 60
    return causa in CAUSAS_DE_EQUIPO and 0 <= dias <= 365
```

La garantía se decide **dos veces**. Al abrir el caso, el CRM solo conoce la fecha y quién instaló: puede marcar «posible garantía» y darle prioridad. La causa llega al cerrar la orden, y es entonces cuando se confirma o se descarta. El ejemplo del curso es la casa 333: Humberto Ochoa contrató Hogar 500 y la instaló Hugo, de Cuadrillas del Valle, el 21 de marzo de 2026. El 10 de abril, a los 20 días de la instalación, el CRM registró el caso `CS-20071` por una falla de servicio. Con una instalación de 20 días y un técnico de contratista, el CRM marcó posible garantía de mano de obra; al cerrar, la causa fue `conector_sucio` y se confirmó: la orden del caso `CS-20071` quedó como `reparacion_garantia`, sin costo para el cliente y con el cargo para el contratista.

Lo que cambia en el CRM cuando hay garantía es poco pero visible: el tipo de orden, el costo para el cliente (cero, y nadie debe facturárselo por error), la prioridad (una falla que el cliente no causó y que llega a las pocas semanas de instalar es la peor experiencia posible) y el mensaje que recibe, que dice que la visita no tiene costo. Lo que no cambia es el trabajo en la casa.

*Diagrama: **El árbol de la garantía en el CRM.** Arriba, el caso con su orden cerrada y tres datos: la fecha de instalación, quién instaló y la causa. De la causa salen cuatro ramas. `ont_falla` (el equipo): si pasaron 365 días o menos desde la instalación, garantía del equipo y el operador reclama el cambio al fabricante; si no, la absorbe el operador. `conector_sucio`, `latiguillo`, `empalme` y `configuracion` (la instalación): si pasaron 60 días o menos, garantía de mano de obra, y si instaló un contratista se le carga a él; si instaló un técnico propio, la absorbe el operador y cuenta en su calidad; si pasaron más de 60 días, no hay garantía. Causas del cliente (`energia_cliente`, `router_cliente`): sin garantía; el CRM decide si cobra. Causas de la red (`corte_fibra`, `caida_tarjeta_olt`): sin garantía, y si la falla es masiva ni siquiera cuenta como reincidencia. Cada rama termina en una caja: el tipo de orden, quién paga y el aviso al cliente. Una nota abajo aclara que el latiguillo pisado de Carmen se cierra en campo como `CASA-LATIGUILLO-DANADO` (daño en la casa) y que el CRM lo guarda como `latiguillo`, una causa de instalación.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-diagrama-3))

> **Laboratorio interactivo: ¿Está en garantía?**
>
> Elige uno de los casos de Fibra Ejemplo: la casa 333, la luz roja de Carmen, una cuenta que pasó el plazo por nueve días, una ONT que falla, la ONT de Elena a los 376 días y un router propio del cliente. Mueve los días desde la instalación, cambia la causa o quién instaló, y mira qué tipo de orden crea el CRM, quién paga la visita, qué ve el cliente y qué aviso recibe.
>
> Reglas del proyecto `crm-ejemplo` (`crm/reglas.py`): 60 días desde la instalación para las causas de instalación (conector, latiguillo, empalme, configuración) y 365 días para la ONT, con el último día incluido. Los cuatro primeros casos salen de `datos/`; el de Elena y el del router propio son preguntas de «¿y si?» que no están en los datos. La causa `latiguillo` del CRM es la que el técnico cierra en el sistema de campo como `CASA-LATIGUILLO-DANADO` (daño en la casa): el CRM del proyecto la trata como causa de instalación para simplificar.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-lab-1

### Práctica (en la terminal): ¿Estaba en garantía? La regla contra lo que dicen las órdenes

Vas a aplicar la regla `en_garantia` del proyecto a las 141 órdenes de reparación, de garantía y de cambio de equipo que tienen causa, y a comparar el resultado con la columna `garantia` de cada orden. Necesitas el proyecto `crm-ejemplo`, con el entorno virtual activado y los datos cargados con `python -m crm.cargar`; el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) explica la instalación y el `README.md` del proyecto tiene los comandos. Los comandos van desde la carpeta `crm-ejemplo`.

```
python -m cap10.garantia
python -m cap10.garantia 48333
python -m cap10.garantia 48214
```

1. Mira cuántas órdenes confirma la regla y si hay desacuerdos con la columna `garantia`.
2. Mira las reparaciones que pasaron el plazo de 60 días por pocos días, la lista corta del final.
3. Abre la cuenta 48333 (la casa 333) y la 48214 (Carmen): compara los días desde la instalación con el plazo y la fecha de vencimiento.

**Qué observar:** de las 141 órdenes con causa, la regla confirma 79 garantías y 62 reparaciones sin garantía, y no hay ningún desacuerdo con la columna `garantia`: el dato y la regla dicen lo mismo, que es justo lo que hay que comprobar antes de confiar en un cálculo. La casa 333 cae en el día 20, dentro de los 60, y su orden `OT-61115` es `reparacion_garantia`; la luz roja de Carmen cae en el día 320, fuera del plazo, y su orden `OT-61384` (la `OT-30165` del sistema de campo) es una `reparacion` común. La lista corta muestra el caso incómodo: la cuenta 48341 tuvo una falla de conector a los 69 días, nueve después del último día de garantía, y nadie le cobró al instalador. Un plazo es una frontera, y cerca de ella hay clientes que se sienten engañados. Si tus datos fueran otros, el número de garantías cambiaría, pero la lógica sería esta.

> **Un caso real.** Un operador FTTH de la región descubrió que sus agentes marcaban «garantía» a mano, de memoria, y que casi todas las visitas que caían a los 60 días justos terminaban cobradas al cliente o al contratista según quién atendiera. Pasó la decisión al CRM: el sistema calcula el plazo con la fecha de instalación y deja una nota visible con el último día cubierto. Las disputas con el contratista bajaron porque la fecha dejó de ser una opinión, y el CRM empezó a avisar con un día de anticipación cuando una garantía estaba por vencer. La regla no cambió; lo que cambió fue quién la aplica.

## Reincidencias: la misma falla que vuelve

Cuando una visita no arregla el problema, el cliente vuelve a llamar. La **reincidencia** (*repeat*) es el indicador que cuenta esas vueltas, y tiene tres versiones que conviene separar:

- **Reincidencia de reparación.** Una falla que se reparó y vuelve a aparecer en la misma casa.
- **Falla temprana de instalación** (*early life failure*). Una instalación que falla a las pocas semanas.
- **Llamadas repetidas.** El cliente que llama tres veces por lo mismo, haya o no una visita.

**No es un sistema aparte.** No existe un módulo de reincidencias que se compre. Es un indicador calculado sobre el historial de casos, órdenes y llamadas, que el CRM ya tiene. Por eso es el CRM quien mejor lo calcula desde la mirada del cliente: la fuerza de campo ve órdenes, y para ella la reincidencia dice si el trabajo aguantó ([Gestión de servicio en campo, reincidencias](https://aaramirez.github.io/gestion-de-servicio-en-campo/13-reincidencias.html), con sus propias cifras, de otra base de datos). El CRM ve **clientes**, y para él dice quién está teniendo una mala experiencia.

El cliente se entera de una reincidencia mucho antes que cualquier tablero: es el que dice «es la tercera vez que me pasa». Esa frase cuesta clientes, y la historia de Fibra Ejemplo lo muestra: de las 94 cuentas que tuvieron un caso con visita, 21 están dadas de baja y 21 en riesgo, un 45 %. Entre las 18 cuentas con una reincidencia a 30 días, el 67 % (12 de 18) se dio de baja o está en riesgo. No prueba que la reincidencia causó la baja, pero sí que es una señal que el CRM no debería dejar pasar.

## Cómo se calcula: ventana, criterio y cortes

La reincidencia es una definición antes que un número. Cuatro decisiones la fijan, y se escriben **antes** de medir:

1. **El origen.** El caso de partida: aquí, un caso con visita de campo, resuelto, y que **no** fue una falla masiva. Las fallas masivas se excluyen porque no son culpa de nadie en la casa: la caída de la tarjeta 5 del domingo 1 de noviembre de 2026 abrió 41 casos masivos, y cualquier cliente que había recibido una visita en octubre habría parecido reincidente. El [curso de campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/13-reincidencias.html) cuenta el mismo problema con las órdenes.
2. **La ventana.** Cuántos días después del cierre del origen cuenta una vuelta: 7, 15 o 30 días. Se cuenta **desde la resolución** del caso de origen, porque es cuando se le dijo al cliente «quedó funcionando». Y la ventana tiene que **madurar**: un caso resuelto hace tres días no ha tenido 30 días para volver, y contarlo como «no reincidió» baja la tasa de forma falsa. Más abajo se mide la diferencia.
3. **El criterio.** Qué vuelta cuenta. **Misma causa**: el nuevo caso tiene la misma causa que el de origen (la que mejor apunta al trabajo). **Cualquier causa**: cualquier caso técnico nuevo de esa cuenta (sin internet, Wi-Fi lento, televisión), que mide más la mala experiencia que la calidad del arreglo.
4. **A quién se le carga.** Al técnico que cerró el caso de origen, por zona de la cuenta y por modelo de ONT. No al que vino a arreglar la vuelta, que muchas veces es el más experimentado.

Una cosa más: **una sola vuelta por origen**. Si después de una visita la cuenta abrió dos casos más, el origen reincidió una vez, no dos.

*Diagrama: **La ventana se cuenta desde el cierre del caso de origen.** Una línea de tiempo de 40 días. El caso de origen se abre el día 0 y se resuelve el día 2, y de ahí parten dos franjas, de 7 y de 30 días. Cuatro casos posteriores de la misma cuenta, marcados por el día en que se abrieron: el día 6 con la misma causa (entra en las dos ventanas), el día 13 con otra causa técnica (entra solo en 30 y solo cuenta con el criterio «cualquier causa»), el día 25 con la misma causa (entra solo en 30) y el día 40 (no entra en ninguna: es una falla nueva). Un caso masivo del día 10, tachado: no cuenta nunca. Debajo, una regla: la ventana empieza en la resolución, no en la apertura.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-diagrama-4))

Con esas cuatro decisiones, el cálculo es un cruce de dos tablas: cada caso de origen contra los casos posteriores de la misma cuenta. En el proyecto del curso, a 7 días y con la misma causa, vuelven **13 de 160** casos con visita (8,1 %); a 30 días, **23 de 160** (14,4 %). Con el criterio de cualquier causa técnica, las cifras suben a 23 de 160 (14,4 %) a 7 días y a 55 de 160 (34,4 %) a 30: la definición cambia el número más que cualquier mejora del servicio. Lo mismo pasa con el ranking: a 7 días Hugo, de la contratista, tiene 7 de 21 casos (33,3 %), el peor; a 30 días tiene 9 de 21 y sigue primero, pero Ernesto pasa del puesto 4 al 2, y Raúl y Camila cambian de puesto.

Esas cifras cuentan los 160 orígenes tal como están, y no cumplen la regla de la ventana madura: con el corte de los datos en el 30 de noviembre de 2026, 19 de los 160 casos se resolvieron hace menos de 30 días, 10 hace menos de 15 y 4 hace menos de 7, y no han tenido tiempo de reincidir. Aplicar la regla es una opción del script, `--solo-maduras`, que mide cada ventana solo con los orígenes cuya ventana ya terminó. A 30 días la tasa pasa de 23 de 160 (14,4 %) a **21 de 141 (14,9 %)**, y con cualquier causa técnica, de 55 de 160 (34,4 %) a 51 de 141 (36,2 %); a 7 días, 13 de 156 (8,3 %). La diferencia es pequeña porque pocos casos son recientes, pero siempre va hacia arriba, y sería mayor con un corte más cercano a las visitas. Por omisión el curso deja las cifras sin filtrar, porque son las que se publican arriba; en un tablero real, mide con las maduras.

Un corte importa mucho: el **modelo de equipo**. A 30 días, las ONT C-120 vuelven en el 24,0 % de los casos con visita y las B-310, en el 3,1 %. Si los mismos técnicos tienen el doble de reincidencia con un modelo, el problema es el equipo, no las personas. Es el aviso que le toca al CRM dar a compras y a campo.

> **Laboratorio interactivo: La tasa de reincidencia**
>
> Los 160 casos con visita de Fibra Ejemplo. Mueve la ventana (7, 15 o 30 días) y el criterio (misma causa o cualquier causa técnica), y mira cómo cambian la tasa, el ranking de técnicos y los cortes por zona y por modelo de ONT. Enciende «contar las fallas masivas» y mira cuántas vueltas falsas aparecen. Abajo, las cuentas que reinciden y su estado: cuántas ya se dieron de baja o están en riesgo.
>
> Los 160 casos con visita de campo de `datos/casos.csv` y `datos/ordenes.csv`, sin fallas masivas (salvo que enciendas la casilla). Las flechas comparan cada puesto con el de 7 días y misma causa: ▲ sube (reincide más) y ▼ baja. Es el mismo cálculo de `python -m cap10.reincidencias`; «Solo ventanas maduras» equivale a su opción `--solo-maduras` (a 30 días, 21 de 141 en vez de 23 de 160).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-lab-2

### Práctica (en la terminal): Calcula la reincidencia con pandas y márcala en el CRM

Vas a calcular la reincidencia a 7, 15 y 30 días con los dos criterios, por técnico, por zona y por equipo, con `pandas`, y a escribir el indicador `reincidente` en la ficha de cada cuenta por la API del CRM. Los datos y los comandos de arranque son los del proyecto `crm-ejemplo` (instalación en el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html)). Los comandos van desde la carpeta `crm-ejemplo`, con el entorno virtual activado y los datos cargados con `python -m crm.cargar`.

```
python -m cap10.reincidencias
python -m cap10.reincidencias --ventana 7
python -m cap10.reincidencias --ventana 30
python -m cap10.reincidencias --solo-maduras
```

El script escribe su definición al principio del archivo: el origen es un caso con visita, resuelto y sin falla masiva; vuelve si la misma cuenta abre otro caso hasta N días después del cierre; se carga al técnico que cerró el origen. La parte central es un cruce de cada origen con los casos posteriores de la misma cuenta:

```
pares = origen[["caso_id", "cuenta_id", "cierre", "causa"]].merge(siguientes, on="cuenta_id")
pares = pares[(pares.caso_nuevo != pares.caso_id) & (pares.abierto_nuevo >= pares.cierre)
              & (pares.abierto_nuevo <= pares.cierre + pd.Timedelta(days=ventana))]
return origen.caso_id.isin(pares.caso_id)          # una sola vuelta por origen
```

1. Mira la tabla de las tres ventanas con los dos criterios: cuánto sube cada una.
2. Compara, en la salida de `--ventana 7` y de `--ventana 30`, las columnas `puesto` y la del otro corte: ¿quién cambia de puesto?
3. Mira la tasa por zona y por modelo de ONT.
4. Compara la salida de `--solo-maduras` con la primera: cuántos orígenes se quitan en cada ventana y cuánto sube la tasa.
5. Para escribir el indicador en el CRM, abre otra terminal, activa el entorno y levanta la API con `python -m crm.api`. Después, en la primera terminal, corre con `--marcar`, que escribe `reincidente = 1` en cada cuenta por la API (como el usuario `lucia`, de soporte), y mira la ficha de una de ellas:

```
# Windows (PowerShell)
python -m cap10.reincidencias --ventana 30 --marcar
curl.exe http://127.0.0.1:8100/cuentas/48341 -H "X-Usuario: lucia"

# macOS y Linux
python -m cap10.reincidencias --ventana 30 --marcar
curl http://127.0.0.1:8100/cuentas/48341 -H "X-Usuario: lucia"
```

**Qué observar:** a 7 días y con la misma causa vuelven 13 de 160 (8,1 %); a 30 días, 23 de 160 (14,4 %), y con cualquier causa técnica, el 14,4 % a 7 días y el 34,4 % a 30. Hugo (T07) encabeza la lista con 7 de 21 a 7 días y 9 de 21 a 30; Ramón (T08) pasa de 3 de 38 a 5 de 38 y Raúl, de 1 de 43 a 5 de 43: la ventana de 7 días mira el arreglo que no sirvió, y la de 30 suma las fallas más lentas, que ya no son tan claramente del técnico. Por zona, `ACA-2` vuelve más (15 contra 8 a 30 días), y por equipo, las ONT C-120 reinciden el 24 % frente al 3,1 % de las B-310. La última línea de `--marcar` deja 18 cuentas con `reincidente = 1`, y la ficha de la cuenta 48341 lo muestra. Con `--solo-maduras`, a 30 días vuelven 21 de 141 (14,9 %): se quitan los 19 casos recientes y la tasa sube. En un CRM real, esa marca dispararía la alerta que se cuenta en la sección siguiente.

## Qué hace el CRM con la reincidencia

Calcular un indicador no cambia nada; lo que lo hace valer es lo que el CRM hace con él. Hay cuatro respuestas, de menor a mayor, y se guardan como reglas, no como decisiones de cada agente:

1. **Alerta en la ficha.** El campo `reincidente = 1` aparece como una cinta visible en la ficha del cliente ([capítulo 02](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) y [capítulo 18](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html)): «tuvo otra falla igual en los últimos 30 días». El agente que atiende lo ve antes de contestar y no pregunta lo que ya se sabe.
2. **Prioridad y escalamiento.** El caso nuevo de un cliente reincidente sube de prioridad, y si la falla vuelve por tercera vez, escala a la supervisora de la cola (Mónica, en Contacto Uno) y pide una visita con un técnico senior y una revisión del equipo, no la misma reparación otra vez. Es lo que el [curso de campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/16-integraciones.html) llama «el CRM decide cómo y si avisar».
3. **Compensación.** El cliente que tuvo dos visitas por lo mismo recibe un gesto, por ejemplo un crédito proporcional a los días sin servicio, antes de que lo pida. Cuánto y a quién es una decisión comercial, y por eso la toma el CRM, no el taller.
4. **Entrada al puntaje de abandono.** El indicador es una variable del [riesgo de abandono](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html) (*churn*): junto con los reclamos repetidos, el Wi-Fi malo y el fin de la permanencia, dice cuánto riesgo tiene cada cliente de irse. Ese puntaje dispara los recorridos de retención del [capítulo 13](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html) y lo usa el [capítulo 19](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html).

*Diagrama: **De la reincidencia a la acción.** Cinco participantes: la fuente de datos (casos y órdenes), el cálculo de reincidencia, el CRM, el agente y la campaña de retención. ① Se cierra una orden y el caso se resuelve. ② El cálculo cruza casos y órdenes de la cuenta y, si encuentra otra falla igual dentro de la ventana, marca `reincidente = 1`. ③ El CRM muestra la cinta de alerta en la ficha y sube la prioridad del próximo caso. ④ El agente atiende sabiendo la historia y, a la tercera vez, escala. ⑤ El CRM ofrece una compensación y suma el dato al puntaje de riesgo de abandono. ⑥ Si el puntaje supera el umbral, entra al recorrido de retención. Abajo, la ventana: la marca se quita sola cuando pasan 30 días sin otra falla.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html#10-diagrama-5))

Un último cuidado: **las alertas se apagan.** Una marca de reincidente que nunca se quita termina siendo una etiqueta de por vida para un cliente que tuvo mala suerte un mes. La regla del ejemplo es sencilla: la marca vale mientras la ventana siga abierta o el último caso esté sin resolver, y se quita sola. Y el indicador mide una mala experiencia, no una conducta del cliente: nunca debería usarse para negarle algo.

> **En la práctica.** En cualquier empresa que entrega un servicio en casa del cliente, la misma lógica aplica: una empresa de paneles solares cuenta las visitas de revisión que vuelven a la misma instalación, una aseguradora cuenta los siniestros que reabren el mismo reclamo y una tienda de muebles, las entregas que se repiten por una pieza dañada. En todas, el origen es una visita, la ventana la fija el contrato y el criterio, la causa. Y en todas, lo que se compra no es el indicador, sino la costumbre de escribir su definición antes de medir.

Lo que te llevas: **la reincidencia no se compra: se calcula sobre la historia que el CRM ya tiene, y cada cliente reincidente es un aviso de abandono.**

### Pruébate

- **¿Quién es dueño de la orden de trabajo y quién del caso?**
  Respuesta: La orden y el despacho son de la fuerza de campo y el OSS; el caso, el aviso y la relación con el cliente son del CRM. El CRM guarda el vínculo entre el caso y la orden y sigue el estado, sin ser dueño de la orden.
- **¿Con qué tres datos decide el CRM si una visita está en garantía?**
  Respuesta: La fecha de instalación, la causa que escribe el técnico al cerrar la orden y quién instaló. La causa llega al cerrar, así que la garantía se decide dos veces: «posible» al abrir y confirmada al cerrar.
- **Con las reglas del proyecto, ¿está en garantía un conector sucio a los 61 días de instalar? ¿Y una ONT que falla a los 300 días?**
  Respuesta: El conector no: el plazo de las causas de instalación es de 60 días, y el día 61 ya pasó. La ONT sí: el plazo del equipo es de 12 meses (365 días).
- **¿Desde cuándo se cuenta la ventana de una reincidencia y por qué?**
  Respuesta: Desde la resolución del caso de origen, porque es cuando se le dijo al cliente que quedó funcionando; si se contara desde la apertura, un caso que tardó cuatro días en resolverse tendría cuatro días menos de ventana.
- **¿Por qué no se cuentan las fallas masivas como reincidencias?**
  Respuesta: Porque no son culpa de la visita anterior: una caída de tarjeta de la OLT, como la del domingo 1 de noviembre de 2026, deja sin servicio a muchas casas, y todas parecerían reincidentes.
- **Un técnico tiene 6 casos y 0 reincidencias, y otro 21 casos y 7 reincidencias. ¿Qué precaución se necesita antes de compararlos?**
  Respuesta: Mirar el número de casos de cada uno: con tan pocos casos una vuelta más o menos cambia mucho la tasa. Hay que exigir un mínimo para el ranking o mirar un período más largo, y comparar también la mezcla de casos que recibió cada uno.
- **¿Qué hace el CRM con un cliente reincidente?**
  Respuesta: Muestra una alerta en la ficha, sube la prioridad y escala a la tercera vez, ofrece una compensación y suma el dato al puntaje de riesgo de abandono.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un intervalo de confianza para una proporción y cómo cambia una tasa de 7 en 21 frente a una de 70 en 210?
   Pista: busca «intervalo de Wilson para proporciones».
2. ¿Qué es la curva de la bañera y qué dice sobre cuándo fallan más los equipos recién instalados?
   Pista: busca «curva de la bañera confiabilidad».
3. ¿Qué es la paradoja de Simpson y cómo podría hacer que un técnico parezca peor en el total y mejor en cada zona?
   Pista: busca «paradoja de Simpson ejemplo».
4. ¿Qué es una tasa de contacto repetido (*repeat contact rate*) en un centro de atención y en qué se parece a la reincidencia?
   Pista: busca «repeat contact rate call center».
5. ¿Qué es una unión por el instante más cercano en `pandas` (`merge_asof`) y cómo serviría para buscar el siguiente caso de cada cuenta?
   Pista: busca «pandas merge_asof direction forward».

### Para saber más

- [Gestión de servicio en campo: garantías y RMA](https://aaramirez.github.io/gestion-de-servicio-en-campo/12-garantias-y-rma.html) · lectura
- [Gestión de servicio en campo: reincidencias](https://aaramirez.github.io/gestion-de-servicio-en-campo/13-reincidencias.html) · lectura
- [Gestión de servicio en campo: integraciones](https://aaramirez.github.io/gestion-de-servicio-en-campo/16-integraciones.html) · lectura
- [OSS: la orden de servicio](https://aaramirez.github.io/oss/06-orden-de-servicio.html) · lectura
- [pandas: merge (inglés)](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html) · referencia
