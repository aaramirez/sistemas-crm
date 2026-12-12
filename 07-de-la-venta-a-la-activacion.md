---
titulo: "De la venta a la activación: seguir el pedido desde el CRM"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 07 de 21"
url: https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De la venta a la activación: seguir el pedido desde el CRM

*En el CRM de Fibra Ejemplo la venta se ganó el miércoles a las 20:05 y Carmen llama el jueves para saber cuándo viene el técnico. Este capítulo muestra cómo el CRM entrega el pedido y se entera, hito por hito, de lo que hacen el ERP, el OSS y la cuadrilla, sin repartir nada él mismo, y cómo se lo cuenta a la clienta antes de que pregunte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html.

Andrés, el vendedor de la tienda, cierra una venta, la marca como ganada y celebra. Dos días después, la clienta llama a Contacto Uno y pregunta cuándo viene el técnico. Lucía abre el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y no sabe qué contestar: la ficha dice «Ganada» y nada más. El pedido existe, pero vive en otros sistemas, y nadie le contó al CRM cómo va. Este capítulo resuelve ese hueco del CRM de Fibra Ejemplo: después de ganar la venta, **el CRM tiene que saber en qué paso está cada pedido** y contárselo al cliente, aunque no sea él quien lo ejecuta.

Lo seguimos con el alta de Carmen Díaz. Carmen contrata *Hogar 500 + Voz* por la web el miércoles 3 de diciembre a las 20:04 y el pedido se acepta a las 20:05 (`PC-48213`). El jueves 4 llama para confirmar la visita. El viernes 5 Jorge instala de 9 a 12 y el servicio queda activo a las 11:05. En esas 39 horas casi no intervino ninguna persona de ventas: el CRM solo escuchó y avisó.

En esa historia, además del CRM, hay tres sistemas que conviene nombrar desde ya: el **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa), que lleva el pedido, la factura y el dinero; el **OSS** (*Operations Support Systems*, sistemas de soporte de la operación), que maneja la red; y la **fuerza de campo** (*field service*), que manda a la cuadrilla a la casa.

> **Imagínalo así.** Compras un libro por internet. La tienda que te lo vendió no lo empaca ni lo reparte: eso hace el almacén y el mensajero. Pero te manda un número de seguimiento y, cada vez que el paquete cambia de manos (preparado, en camino, entregado), te llega un aviso. Si llamas a la tienda, quien te atiende abre una pantalla y te dice «está en reparto, llega entre 9 y 12». La tienda no sabe repartir; sabe **dónde está tu paquete**, y por eso puede atenderte. El CRM es esa tienda.

*En otra empresa pasa lo mismo:* en una empresa de paneles solares, entre la venta y la conexión hay un permiso de la red eléctrica, una inspección y una visita; en una de seguros, la póliza emitida, una inspección y la fecha de vigencia; en una de cursos, el pago y el acceso a la plataforma. El CRM que vendió sigue sin ejecutar nada de eso, pero sabe en qué paso va cada cliente.

*Diagrama: **El paquete con número de seguimiento.** Cinco pasos de una venta ganada, de izquierda a derecha, cada uno con su color de sistema: la venta ganada (CRM), el pedido `PC-48213` (ERP), la orden de servicio y la reserva del puerto (OSS), la visita de Jorge (fuerza de campo) y la activación (OSS). Debajo de cada paso están su dueño, su momento en el calendario de Carmen y el evento que vuelve al CRM (`pedido_creado`, `orden_en_curso`, `instalacion_hecha`, `servicio_activo`). La franja de abajo resume el capítulo: el CRM no hace ningún paso, pero guarda en cuál va cada venta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html#07-diagrama-1))

## La entrega: el pedido ganado sale del CRM y ahí termina su trabajo

El CRM es dueño del cliente, de la oportunidad y de la historia; el **pedido** (*order*), con su precio, su factura y su saldo, es del ERP, el sistema que lleva el dinero y las cosas. «ERP: el sistema que lleva la empresa» ([temario](https://aaramirez.github.io/sistemas-erp/temario.html), en preparación) explica el pedido y la factura a fondo, y el curso del **BSS** (*Business Support Systems*, sistemas de soporte del negocio) muestra [el pedido comercial de un operador](https://aaramirez.github.io/bss/05-el-pedido.html). Aquí solo importa la frontera: cuando la oportunidad pasa a **Ganada**, el CRM le entrega al ERP lo mínimo para crear el pedido (la oportunidad, la dirección, el producto, el monto mensual y el contacto) y ahí termina su trabajo.

Esa frontera tiene una consecuencia que conviene tener clara desde ahora: **una oportunidad ganada no se reabre**. En el CRM de ejemplo, si intentas mover una oportunidad cerrada, la **API** (*Application Programming Interface*, interfaz por la que un programa le pide cosas a otro) responde 422 (el código que significa «entendí tu petición, pero no la puedo cumplir») con el motivo. Si el cliente cancela después, la venta sigue contada como ganada (el embudo y el pronóstico del [capítulo 6](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html) no se corrigen a escondidas) y la cancelación se anota aparte, como veremos al final.

*Esta sección tiene código; si no programas, lee este párrafo y salta al laboratorio.* El aviso al ERP sale **en segundo plano**, después de responderle al vendedor, y el CRM no espera su respuesta:

```
if cambio.etapa == "Ganada":
    fondo.add_task(avisar_erp, nueva)      # sale después de responder; si el ERP no contesta, el vendedor no espera
```

Si el ERP está caído en ese instante, el aviso se pierde. Por eso el CRM no puede ser el único que sabe que el pedido nació: más adelante veremos cómo se detecta un pedido que nunca creció.

## El recorrido: pedido, orden de servicio, reserva, activación y visita

Una vez en el ERP, el pedido recorre varios sistemas. No hace falta saber cómo funciona cada uno, solo quién es dueño de qué paso:

- **ERP:** crea el pedido y, cuando hay equipos (el decodificador de la televisión, los puntos de acceso del Wi-Fi en malla), los aparta de la bodega.
- **OSS:** crea la **orden de servicio** (*service order*, `OS-77120` en el alta de Carmen), reserva el puerto libre de la caja de la manzana y, al final, activa el servicio en la red. Los dos capítulos del curso «OSS» que lo cuentan son [«Orden de servicio»](https://aaramirez.github.io/oss/06-orden-de-servicio.html) y [«Activación»](https://aaramirez.github.io/oss/08-activacion.html), y la reserva viene de [«Factibilidad y asignación»](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html).
- **Fuerza de campo:** el **FSM** (*Field Service Management*, gestión de servicio en campo) y la app del técnico. Agenda la cita, manda a la cuadrilla y recibe el cierre de la visita ([«Fuerza de campo»](https://aaramirez.github.io/oss/09-fuerza-de-campo.html) y, del lado del FSM, [«Tipos de orden»](https://aaramirez.github.io/gestion-de-servicio-en-campo/02-tipos-de-orden.html)).

El recorrido completo de punta a punta, con todos los sistemas del operador, está en [«De prospecto a cobro»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/13-de-prospecto-a-cobro.html) del curso de Arquitectura. Lo que cambia aquí es el punto de vista: nos sentamos **en el CRM** y miramos qué nos llega.

## La vuelta del estado al CRM: hitos, eventos y quién los publica

Cada vez que el pedido cruza un **hito** (*milestone*), alguien tiene que decírselo al CRM. Ese aviso es un **evento** (*event*): un mensaje corto que dice «esto pasó» y no pide nada a cambio. En Fibra Ejemplo quien lo publica es el ERP, que es el que junta lo que le cuenta el OSS y la cuadrilla, y el CRM lo recibe en su ruta `POST /eventos-pedido`. Los hitos del curso son cuatro, y uno más que significa que el pedido se detuvo:

| Secuencia | Estado | Qué significa |
|---|---|---|
| 1 | `pedido_creado` | el ERP recibió la venta |
| 2 | `orden_en_curso` | hay orden de servicio, puerto reservado y cita |
| 3 | `instalacion_hecha` | la cuadrilla terminó la visita |
| 4 | `servicio_activo` | el servicio funciona |
| 2 | `reserva_fallida` | no hay puerto libre: el pedido se detiene |

*Diagrama: **El alta de Carmen vista desde el CRM.** Cinco participantes: el CRM, el ERP, el OSS, la fuerza de campo y WhatsApp (el celular de Carmen). Del 1 al 12, en orden de tiempo: ① el miércoles 3 a las 20:05 el CRM entrega la venta ganada; ② el ERP avisa `pedido_creado`; ③ el ERP pide la orden de servicio al OSS; ④ el OSS devuelve puerto reservado y cita; ⑤ el ERP avisa `orden_en_curso`; ⑥ el CRM manda a Carmen el aviso de su cita; ⑦ el viernes a las 9 el OSS manda la visita a la cuadrilla; ⑧ la cuadrilla avisa instalación hecha; ⑨ a las 11:05 el OSS activa el servicio; ⑩ y ⑪ el ERP avisa `instalacion_hecha` y `servicio_activo` al CRM; ⑫ el CRM manda a Carmen el aviso de servicio activo. El CRM solo recibe y avisa: nunca manda órdenes a la red.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html#07-diagrama-2))

Cada evento lleva cinco campos, y cada uno resuelve un problema distinto. Los dos que más importan son el identificador del evento, que sirve para reconocer un aviso repetido, y la secuencia, que sirve para ordenar:

*Diagrama: **Los estados del pedido y un evento por dentro.** Arriba, la cadena de cuatro estados con su número de secuencia, y una rama punteada desde `pedido_creado` hacia `reserva_fallida` (secuencia 2: es lo que llega en lugar de `orden_en_curso` cuando no hay puerto), donde el pedido se detiene. Abajo, un evento de ejemplo en **JSON** (*JavaScript Object Notation*, un formato de texto para intercambiar datos entre programas) con sus cinco campos (`evento_id`, `pedido_id`, `op_id`, `tipo` y `secuencia`) y, a la derecha de cada uno, para qué sirve.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html#07-diagrama-3))

*Esta sección tiene código; si no programas, lee la tabla y las tres reglas de abajo, y salta al laboratorio.* El CRM del curso aplica tres reglas al recibir un evento (están en `crm/api.py`):

1. **Idempotente:** si el `evento_id` ya llegó, no hace nada y responde `duplicado`. Una **operación idempotente** (*idempotent*) es la que da el mismo resultado si se repite; en una red donde los avisos se reintentan, es la única forma de que el mismo aviso no se cuente dos veces (más sobre idempotencia y sobre los *webhooks*, los avisos que un sistema manda por la web a otro cuando algo pasa, en el curso [«Backend y APIs»](https://aaramirez.github.io/backend/)).
2. **Tolerante al desorden:** un evento con secuencia menor que la que ya se aplicó se guarda pero no retrocede el estado: si llegó el 3 antes que el 2, el pedido no vuelve a «orden en curso».
3. **Cada hito aplicado deja una actividad** en la línea de tiempo del cliente («El pedido PC-… está en `servicio_activo`»), que es la que verá Lucía el jueves.

```
aplicar = e.secuencia > mayor      # un evento viejo que llega tarde se guarda, pero no retrocede el estado
con.execute("UPDATE oportunidades SET estado_pedido = ? WHERE op_id = ?", (e.tipo, e.op_id))
```

> **Laboratorio interactivo: Sigue el pedido**
>
> Gana la venta de un Hogar 500 + TV en Las Acacias y avanza paso a paso, con el botón o en automático. En cada paso mira qué sistema actúa, qué evento vuelve al CRM, cómo cambia la ficha del cliente (estado del pedido y línea de tiempo) y qué aviso llega al celular de la clienta.
>
> Leandro Pineda (**C-000935**) es el comprador de la oportunidad **OP-10927**, Hogar 500 + TV en la casa 94 de la manzana 6: US$57,00 al mes (US$45,00 del plan y US$12,00 de la televisión). Los días son relativos a la venta. Es la misma venta que gana el programa de la práctica de este capítulo; los números de pedido del simulador empiezan en **PC-70001**.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html#07-lab-1

## Avisar al cliente: confirmación, cita, técnico en camino y servicio activo

El cliente no tiene por qué preguntar. Cada hito importante dispara un aviso, y el CRM es quien sabe a quién avisar, por qué canal y con qué texto, porque es quien guarda el canal preferido y el permiso (el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) trata el permiso). Los avisos típicos son cuatro:

| Hito | Aviso | Categoría de WhatsApp |
|---|---|---|
| El pedido se aceptó | «Recibimos tu pedido» | utilidad |
| Hay cita | «Tu instalación es el viernes de 9 a 12» | utilidad |
| La cuadrilla sale | «Jorge va en camino» | utilidad |
| El servicio funciona | «Tu servicio ya está activo» | utilidad |

Los tres canales de siempre tienen sus reglas, y las del servicio ya vendido son más livianas que las del marketing:

- **WhatsApp:** un mensaje que la empresa inicia fuera de la ventana de 24 horas **tiene que ser una plantilla aprobada** (*message template*), y se clasifica en una categoría: marketing, utilidad (*utility*) o autenticación (*authentication*). Los avisos de un pedido son de **utilidad**. (Lo que la empresa escribe sin plantilla, mientras la persona conversa dentro de la ventana de 24 horas, es un mensaje de **servicio** y no es una categoría de plantilla; se explica en el [capítulo 12](https://aaramirez.github.io/sistemas-crm/12-los-canales.html).) A la fecha de este curso, Meta cobra por mensaje entregado según su categoría y el país del destinatario, y no cobra los mensajes que escribe el cliente; las reglas y las tarifas cambian con el calendario de precios de Meta, así que se miran siempre en su [página de precios](https://developers.facebook.com/docs/whatsapp/pricing/), consultada en diciembre de 2026, y en la guía de [plantillas](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-message-templates). El simulador del proyecto usa precios de ejemplo, no los de Meta.
- **SMS** (*Short Message Service*, mensajes de texto cortos): corto, y en la norma del país del ejemplo el aviso de un servicio ya contratado no pide el permiso de marketing, pero sin enlaces largos ni ofertas. Es una norma local: en otro país puede cambiar, y se confirma con la norma vigente y con el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html).
- **Correo:** sirve para lo que lleva detalle (la cita con la dirección, el contrato).

Un cuidado importante: **el aviso de servicio no es marketing.** Si en el mensaje de «tu servicio ya está activo» agregas «y llévate la televisión con 20 % de descuento», dejó de ser un aviso y pasó a ser una oferta, con otro permiso y otro costo. Las ofertas van en su propia campaña ([capítulo 13](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html)).

## Orquestación desde el lado del CRM: esperar, reintentar y no avisar dos veces

Con las reglas de arriba, el CRM ya sobrevive a un aviso repetido y a uno desordenado. Pero el aviso al cliente hace falta cuidarlo más: un evento repetido que dispara un WhatsApp dos veces es un cliente molesto, y un evento adelantado que dispara el aviso de «servicio activo» antes que el de la cita le llega a la clienta al revés. La **orquestación** (*orchestration*) es la lógica que ordena esos pasos y decide qué hacer cuando algo no llega. Del lado del CRM son tres cosas:

- **Esperar:** si llega el evento 3 pero falta el 2, se retiene hasta que llegue el que falta, en lugar de saltar el hito.
- **Reintentar:** si un mensaje falla (el WhatsApp no sale, el ERP no responde), se repite con esperas cada vez más largas y **con el mismo identificador**, para que reintentar no cree otro. Así también se rescata el aviso al ERP que se perdió en la primera sección.
- **No avisar dos veces:** cada aviso tiene una clave (la venta y el hito, por ejemplo `OP-10927` + `cita_instalacion`) y, antes de mandarlo, se mira si esa clave ya se usó.

*Diagrama: **Lo que hace el consumidor con cada evento.** Un diagrama de flujo con decisiones. Llega un evento del ERP. Primera decisión: ¿ya vi este `evento_id`? Si sí, se descarta como duplicado. Si no, segunda decisión: ¿su secuencia es la siguiente a la última aplicada? Si es menor, se descarta por vieja; si es mayor, se retiene hasta que llegue la que falta; si es la siguiente, se entrega al CRM y se sueltan los retenidos que ahora sí siguen. Tercera decisión: ¿este hito avisa al cliente y no se avisó ya? Si sí, se manda la plantilla de WhatsApp, una sola vez; si no, termina sin aviso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html#07-diagrama-4))

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* El núcleo de esa lógica cabe en una clase sin red, `Ordenador`, que decide qué hacer con cada evento. Está en `cap07/consumidor.py`:

```
def recibir(self, evento: dict) -> tuple[str, list[dict]]:
    if evento["evento_id"] in self.vistos:
        return "duplicado", []
    self.vistos.add(evento["evento_id"])
    op, seq = evento["op_id"], evento["secuencia"]
    ultima = self.ultima.get(op, 0)
    if seq <= ultima:
        return "viejo", []
    if seq > ultima + 1:                      # llegó adelantado: espera al que falta
        self.retenidos.setdefault(op, {})[seq] = evento
        return "retenido", []
    listos = [evento]
    self.ultima[op] = seq
    ...                                       # suelta los retenidos que ahora sí siguen
```

Alrededor de esa clase hay un pequeño servicio con FastAPI que se pone **entre el ERP y el CRM**: recibe los eventos con el mismo contrato que el CRM, los ordena, los entrega al CRM y manda el WhatsApp de cada hito, una sola vez. El CRM no cambia.

### Práctica (en la terminal): El consumidor de estados y los avisos por WhatsApp

Vas a ganar tres ventas con el ERP sano, con el ERP repetido y desordenado, y con el ERP sin puerto libre, y a mirar qué hace el consumidor con cada evento y qué avisos le llegan al cliente. Necesitas el proyecto `crm-ejemplo` con su entorno virtual (el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y el `README.md` explican la instalación) y la base cargada con `python -m crm.cargar`. Abre **cinco terminales** en la carpeta `crm-ejemplo`, con el entorno virtual activado: cuatro para los servicios y una para el programa que los usa. Primero el CRM, el simulador de WhatsApp y el consumidor:

```
python -m crm.api
python -m servicios.whatsapp
python -m cap07.consumidor
```

En la cuarta terminal levanta el ERP, apuntándolo al consumidor y no al CRM, que es lo que hace que los eventos pasen por él:

```
# Windows (PowerShell)
$env:CRM_URL = "http://127.0.0.1:8104"
python -m servicios.erp

# macOS y Linux
CRM_URL=http://127.0.0.1:8104 python -m servicios.erp
```

En la quinta terminal, con los cuatro servicios arriba, corre el programa que gana la venta y cuenta lo que pasó. Cada corrida usa una oportunidad distinta de «Propuesta»; el programa espera a que el ERP termine de mandar sus eventos (unos segundos):

```
python -m cap07.seguir_pedido
python -m cap07.seguir_pedido --duplicar --desordenar --op OP-10930
python -m cap07.seguir_pedido --fallar-reserva --op OP-10933
```

1. Mira la primera corrida: cuatro eventos en orden, cuatro entregas al CRM y **solo dos** avisos de WhatsApp (la cita y el servicio activo), porque «pedido creado» y «instalación hecha» no avisan nada.
2. En la segunda, el ERP manda cada evento dos veces y en el orden 1, 3, 2, 4. Busca las líneas `duplicado` y la línea `retenido` del evento 3: el consumidor lo guardó hasta que llegó el 2 y lo entregó justo después.
3. En la tercera no hay puerto libre: el pedido termina en `reserva_fallida` y **el cliente no recibe ningún aviso**. Lo que falta, cómo se vuelve visible, es la sección siguiente.

**Qué observar:** en la segunda corrida el CRM terminó en `servicio_activo` con exactamente dos WhatsApp, a pesar de ocho eventos, la mitad repetidos y uno adelantado. El orden de entrega fue 1, 2, 3, 4. Si apuntas el ERP directo al CRM (sin el consumidor) y repites `--desordenar`, el CRM guarda el evento 2 pero no lo aplica, porque ya aplicó el 3 (lo comprueba `tests/test_api.py`): el estado no se rompe, pero se pierde el hito intermedio y con él el aviso de la cita. Eso es lo que agrega la orquestación. Todo es en memoria: si reinicias el consumidor, olvida lo que vio; en producción esa memoria vive en una base de datos. Detén los servicios con Ctrl+C cuando termines.

## Errores y órdenes atascadas: el tablero de pedidos detenidos

Un pedido que falla casi nunca hace ruido. La reserva del puerto no se pudo hacer, la cita se canceló, el decodificador no está en bodega: el sistema que falla guarda el error en su propio registro, y el CRM solo ve que **no pasa nada**. La clienta espera una visita que nadie agendó, y el vendedor sigue viendo «Ganada».

La defensa se llama **pedido detenido** (*stuck order*): el que lleva más tiempo sin cambiar de estado del que le corresponde, o el que terminó en un estado de falla (`reserva_fallida`). El CRM lo detecta mirando **la edad del último evento**, y lo muestra en un tablero para que alguien lo rescate:

| Causa | Quién la rescata | Qué hace |
|---|---|---|
| No hay puerto libre en la caja | Planificación de red (OSS) | busca otra caja o programa la ampliación |
| La cita se canceló | Despacho (fuerza de campo) | reagenda con el cliente |
| El equipo no está en bodega | Logística (ERP) | repone o cambia el modelo |
| El pedido nunca llegó al ERP | Sistemas (integración) | reenvía el aviso (el ERP estaba caído cuando se ganó la venta) |
| El cliente no contesta | Ventas (el vendedor) | lo llama por otro canal |

Un umbral demasiado corto llena el tablero de pedidos sanos (una instalación en dos días no está atascada); uno demasiado largo deja a un cliente esperando una semana. El umbral correcto depende del hito: horas para «pedido creado» sin orden, días para «orden en curso» sin visita.

> **Laboratorio interactivo: El pedido atascado**
>
> Elige qué falla (la reserva del puerto, la cita o el equipo en bodega) y si el CRM orquesta o solo escucha. Mira dónde se detiene el pedido, qué ve el vendedor, qué recibe el cliente y, moviendo el tiempo sin cambios y el umbral, cuándo aparece en el tablero de detenidos y a quién le toca rescatarlo.
>
> El pedido es el de la oportunidad OP-10927 (Hogar 500 + TV, Leandro Pineda). «Horas sin cambios» es el tiempo desde el último evento que el CRM recibió. Cuando falla la reserva, el ERP sí publica un evento (`reserva_fallida`); en los otros dos casos el fallo es silencioso: no llega ningún evento. El aviso de demora es una plantilla de utilidad que Fibra Ejemplo tendría que registrar; no existe en el simulador del proyecto.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html#07-lab-2

> **Un caso real.** Un operador de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía un reclamo recurrente: clientes que llamaban a la semana de contratar para preguntar por su instalación, sin que el vendedor ni el agente supieran decirles nada. Al abrir un tablero con los pedidos sin cambios de estado, descubrió que casi todos se detenían en el mismo paso, el de la reserva de la caja, y que el aviso del error llegaba solo a un buzón de correo que nadie leía. No cambió ningún sistema: puso una alerta con dueño y un aviso al cliente cuando el pedido quedaba parado. Los clientes dejaron de llamar para preguntar y empezaron a recibir una disculpa con una nueva fecha antes de que lo notaran.

## Cancelaciones y cambios a mitad de camino, y qué ve el vendedor

Antes de la instalación el cliente puede cambiar de idea: cancelar, cambiar de plan, pedir otra fecha. Cuánto se puede deshacer depende de cuánto avanzó el pedido, y por eso cada momento tiene su consecuencia:

*Diagrama: **Cancelar o cambiar a mitad de camino.** Cuatro columnas, una por momento: pedido creado, puerto reservado, visita en camino e instalación hecha. Tres filas dicen, para cada momento, qué se deshace, quién lo ejecuta y qué anota el CRM. Con el pedido recién creado solo se anula en el ERP. Con el puerto reservado, el OSS libera el puerto y cancela la cita. Con la visita en camino, el despacho cancela o reagenda la visita, y se pierde el viaje. Con la instalación hecha ya no se cancela: se retira el equipo con una orden de retiro. Una franja final recuerda que la venta sigue contada como ganada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html#07-diagrama-5))

Tres reglas ordenan esas decisiones:

- **El dueño del pedido cambia el pedido.** Si la clienta pasa de 500 a 200 Mbps antes de la visita, el cambio de precio y de producto se hace en el ERP, que es el dueño del precio; el CRM recibe el hecho y actualiza el monto de la oportunidad. Cambiarlo solo en el CRM crea dos verdades.
- **Lo ganado no se borra.** Como se vio en la primera sección, la oportunidad queda en «Ganada» y la cancelación entra como un hecho en la línea de tiempo (con su motivo) y, si el cliente se queja, como un caso. Así la tasa de cierre no se infla ni se esconde.
- **El vendedor ve el hecho, no la red.** El vendedor necesita saber «el pedido de Carmen está en orden en curso, cita el viernes de 9 a 12» y no «el puerto 6 de la caja de acceso de la manzana (la **NAP**, *Network Access Point*, `NAP-ACA-14`) está reservado»: el CRM le muestra el hito y la cita, y los detalles de red se quedan en el OSS.

> **En la práctica.** Los CRM del mercado resuelven el seguimiento con el mismo patrón: un campo de estado en el pedido o el trato y un disparador que reacciona cuando cambia. En Odoo, el pedido tiene estados y el chatter registra cada cambio; en Salesforce, HubSpot o Dynamics 365 se usan flujos automáticos que mandan un mensaje cuando un campo cambia. Plataformas de integración como Zapier, Make o n8n hacen de intermediarias cuando el ERP no publica eventos. **En otra empresa:** un fabricante de muebles sigue el pedido de la fábrica a la entrega, y una aseguradora, la póliza desde la emisión hasta la inspección; el CRM guarda el estado y avisa al cliente, como aquí.

Lo que te llevas: **el CRM no ejecuta la entrega, pero sabe en qué paso está cada pedido y se lo cuenta al cliente antes de que pregunte.**

### Pruébate

- **¿Por qué una oportunidad ganada no se reabre cuando el cliente cancela?**
  Respuesta: Porque la venta se ganó y eso es un hecho para el embudo y la tasa de cierre; reabrirla las alteraría sin dejar rastro. La cancelación se anota aparte, en la línea de tiempo, con su motivo.
- **¿Para qué sirve el `evento_id` y para qué la `secuencia`?**
  Respuesta: El `evento_id` reconoce un aviso repetido y evita aplicarlo dos veces (idempotencia); la `secuencia` ordena los avisos para que uno viejo que llega tarde no retroceda el estado.
- **Llegan los eventos 1, 3 y 2 en ese orden. ¿Qué hace el consumidor con el 3 y por qué no manda el aviso de «servicio activo» antes que el de la cita?**
  Respuesta: Retiene el 3 porque falta el 2 y lo entrega justo después de que llega el 2; así los hitos y sus avisos salen en el orden correcto.
- **¿Por qué el aviso de «tu servicio ya está activo» no puede llevar una oferta de televisión?**
  Respuesta: Porque es un aviso de un servicio contratado (categoría de utilidad) y una oferta es marketing: tiene otra categoría, otro costo y otro permiso.
- **¿Cómo se detecta un pedido atascado si el sistema que falla no avisa?**
  Respuesta: Mirando la edad del último evento del pedido: el que lleva más tiempo sin cambiar del que le corresponde a su hito, o el que terminó en `reserva_fallida`, entra al tablero de detenidos con su causa y a quién le toca.
- **¿Quién cambia el plan de un pedido que aún no se instaló: el CRM o el ERP?**
  Respuesta: El ERP, que es el dueño del precio y del producto; el CRM recibe el hecho y actualiza el monto de la oportunidad.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué una cola de mensajes casi nunca garantiza entregar «exactamente una vez» (*exactly-once*) y se conforma con «al menos una vez»?
   Pista: busca «exactly-once delivery is impossible».
2. ¿Qué es el patrón *transactional outbox* y qué problema evita al publicar un evento y guardar un dato a la vez?
   Pista: busca «outbox pattern microservices».
3. ¿Qué es una cola de mensajes muertos (*dead-letter queue*) y qué se hace con lo que cae ahí?
   Pista: busca «dead letter queue».
4. ¿Qué es el patrón *saga* y cómo deshace una operación larga que falló a la mitad?
   Pista: busca «saga pattern compensating transaction».
5. ¿Qué es el *jitter* que se agrega a las esperas de un reintento y qué problema evita cuando muchos clientes fallan a la vez?
   Pista: busca «thundering herd exponential backoff jitter».

### Para saber más

- [«De prospecto a cobro», curso Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/13-de-prospecto-a-cobro.html) · lectura
- [«La orden de servicio», curso OSS](https://aaramirez.github.io/oss/06-orden-de-servicio.html) · lectura
- [Receptor idempotente, patrón de integración (inglés: Idempotent Receiver)](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IdempotentReceiver.html) · referencia
- [Reordenador, patrón de integración (inglés: Resequencer)](https://www.enterpriseintegrationpatterns.com/patterns/messaging/Resequencer.html) · referencia
- [Plantillas de mensajes de la WhatsApp Business Cloud API (inglés)](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-message-templates) · referencia
