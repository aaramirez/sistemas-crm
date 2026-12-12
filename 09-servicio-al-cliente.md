---
titulo: "Servicio al cliente: casos, colas, SLA y base de conocimiento"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 09 de 21"
url: https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Servicio al cliente: casos, colas, SLA y base de conocimiento

*El miércoles 21 de octubre, a las 7:31, Carmen escribe por WhatsApp que la luz de su equipo está roja. Lucía le contesta a las 7:48 y, a las 12:20, el caso queda resuelto. Este capítulo sigue ese caso para explicar cómo un reclamo se vuelve un caso en el CRM, a quién le toca, cuánto tiempo hay para atenderlo y cómo se mide si el cliente quedó conforme.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html.

El miércoles 21 de octubre, a las 7:31, Carmen Díaz le escribe a Fibra Ejemplo por WhatsApp: la luz de su **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de su casa) está roja y no tiene internet. Primero le contesta el asistente automático (*bot*), que le pide reiniciar el equipo; a las 7:48 le responde Lucía, agente de Contacto Uno, y a las 7:50 se crea la orden de visita. Raúl la cierra a las 11:55 y el caso queda resuelto a las 12:20. Esa mañana todo llegó a tiempo, pero no es lo normal: de los 607 casos de los datos del curso, 60 vencieron su plazo de primera respuesta. Un reclamo no vence por descuido, sino porque espera en una fila sin que nada le diga «este es urgente». Este capítulo trata de lo que el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) guarda entre la queja y la respuesta: **el caso**, su prioridad, su fila y su reloj.

## La analogía de la sala de emergencias

> **Imagínalo así.** En la sala de emergencias de un hospital nadie atiende por orden de llegada. Una enfermera de triaje mira a cada persona, decide qué tan urgente es (un dolor de pecho pasa antes que un esguince), la manda a la fila de la especialidad que corresponde y recién entonces la atiende el médico disponible. Mientras tanto corre un reloj: hay una meta de minutos para ver a cada paciente según su urgencia. La atención al cliente es lo mismo: el sistema clasifica, pone en fila, asigna y mide el tiempo.

*En otra empresa pasa lo mismo:* en una empresa de seguros, un reclamo por un siniestro tiene su categoría, su analista y su plazo legal; en un fabricante de muebles, una queja por una pieza dañada va a la fila de postventa con una promesa de visita en cierto número de días. En todos los casos se clasifica, se enruta y se mide.

*Diagrama: **La sala de emergencias y la atención al cliente, paso a paso.** Dos filas comparadas en cinco pasos. En el hospital: llegan pacientes, el triaje asigna la urgencia, la sala de espera los agrupa por especialidad, los atiende el médico disponible y reciben el alta. En Fibra Ejemplo: llegan casos por cinco canales, el CRM asigna categoría y prioridad, la cola los agrupa por tema, los atiende la agente disponible y el caso se resuelve. Debajo corre un reloj desde que el caso llega, con la meta de primera atención y alta a tiempo. Una franja dice que clasificar bien al principio decide todo lo demás.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-1))

## El caso: estados, prioridad, categoría y el contacto que lo abrió

Un **caso** (*case* o *ticket*) es la unidad de trabajo del servicio al cliente: un reclamo, una consulta o un pedido de la persona, con alguien responsable y un resultado. Todo lo que ocurre hasta resolverlo (mensajes, llamadas, visitas) cuelga del mismo caso, y el caso cuelga de la línea de tiempo del cliente ([capítulo 8](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html)).

Un caso lleva pocos datos, pero cada uno importa:

- **Contacto y cuenta:** quién lo abrió y a qué servicio se refiere. Sin cuenta, el agente no puede ver el plan ni las facturas.
- **Categoría:** el tema (sin internet, Wi-Fi lento, televisión, factura, cambio de plan, mudanza, otro).
- **Canal:** por dónde entró (teléfono, WhatsApp, correo, web o tienda).
- **Prioridad:** qué tan urgente es (alta, media o baja). Sale de la categoría, y el agente puede subirla si hay un motivo.
- **Cola y agente:** de qué fila es y quién lo atiende.
- **Tiempos:** cuándo se abrió, cuándo se respondió por primera vez y cuándo se resolvió.
- **Causa:** el resultado, que sirve después para medir (ONT con falla, configuración del Wi-Fi, consulta).

Un caso tiene cuatro estados. Nace **abierto**; si queda esperando algo (que la clienta responda, que llegue el técnico), pasa a **en espera** y el reloj se detiene; al darle la respuesta queda **resuelto**, y pasado un plazo sin que la cliente lo reabra, **cerrado**, que ya no se modifica.

*Diagrama: **Los cuatro estados de un caso.** Una cadena de cuatro estados: abierto, en espera, resuelto y cerrado, con una flecha de ida entre cada uno. Dos flechas de vuelta: de en espera a abierto cuando llega lo esperado y el reloj sigue, y de resuelto a abierto cuando la cliente reabre antes de que se cierre. Debajo, dos cajas: quién mueve el caso (la agente a en espera y a resuelto, el sistema a cerrado) y los campos que lleva un caso. Una nota dice que cada cambio de estado es una actividad en la línea de tiempo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-2))

*Esta sección tiene código; si no programas, lee el primer párrafo y salta a la siguiente.* En el CRM del proyecto, crear un caso es una sola llamada: la prioridad y la cola salen de la categoría, salvo que se pida otra cosa.

```
# crm/reglas.py: de la categoría salen la prioridad y la cola
PRIORIDAD_POR_CATEGORIA = {"sin_internet": "alta", "wifi_lento": "media", "tv": "media",
                           "factura": "baja", "cambio_plan": "baja", "mudanza": "baja", "otro": "baja"}
COLA_POR_CATEGORIA = {"sin_internet": "soporte_tecnico", "wifi_lento": "soporte_tecnico", "tv": "soporte_tecnico",
                      "factura": "facturacion", "cambio_plan": "comercial", "mudanza": "comercial", "otro": "general"}
```

Un detalle sobre los casos que enseñan los datos del proyecto: de los 607 casos, 96 son **masivos**, es decir, parte de una misma falla que afecta a muchos clientes a la vez (la caída de una tarjeta de la **OLT**, *Optical Line Terminal*, terminal de línea óptica, el equipo de la central que atiende a muchas casas, abrió 41 en un día). Un caso masivo no se atiende uno por uno: se agrupa bajo la falla y se avisa a todos juntos. La falla técnica en sí se maneja en el **NMS** (*Network Management System*, sistema de gestión de la red; curso «NMS»); el CRM guarda el caso de cada cliente afectado.

## Colas y enrutamiento: por tema, por habilidad, por idioma y por carga

Una **cola** (*queue*) es una fila de casos que comparten tema y atiende un grupo. **Enrutar** (*routing*) es decidir a qué cola y a qué persona va cada caso nuevo. Las reglas se aplican en orden y casi todos los CRM del mercado ofrecen las mismas cuatro:

1. **Por tema:** la categoría decide la cola. Sin internet va a soporte técnico; una factura, a facturación.
2. **Por habilidad** (*skills-based routing*): dentro de la cola, solo reciben el caso quienes saben atenderlo. Lucía sabe de soporte técnico; Gerardo, de comercial.
3. **Por idioma:** si la cliente escribe en otro idioma, va a quien lo habla.
4. **Por carga:** de las personas que cumplen lo anterior, le toca a la que tiene menos trabajo, para repartir parejo.

A esto se suma el **orden dentro de la fila**: por llegada, o con la prioridad alta primero.

*Diagrama: **A quién le toca un caso nuevo.** A la izquierda llegan tres casos: sin internet por WhatsApp (prioridad alta), una factura que no llega por correo y un cambio de plan por teléfono. Al centro, cuatro reglas en orden: por tema, por habilidad, por idioma y por carga. A la derecha, las cuatro colas del proyecto (soporte técnico, facturación, comercial y general, con 422, 96, 48 y 41 casos) y las cuatro agentes del proyecto (Lucía, Noemí, Estela y Gerardo; el laboratorio de abajo usa tres para que se vea mejor). Una nota dice qué pasa si falla una regla: sin tema el caso rebota entre colas; sin carga la agente más rápida recibe todo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-3))

> **Laboratorio interactivo: Enruta la cola**
>
> Llegan treinta casos de una mañana de Fibra Ejemplo y tres agentes para atenderlos. Cambia la regla de asignación y el orden de la fila, y mira cuántos casos vencen su plazo de primera respuesta y cuánto espera cada cliente.
>
> Son 30 casos de una mañana de Fibra Ejemplo (los 12 de «sin internet» son los de prioridad alta). Los tiempos de atención son de ejemplo y los plazos de primera respuesta se acortan para que se note: 30 minutos para alta, 90 para media y 180 para baja. Lucía sabe de soporte técnico y de general; Noemí, de soporte técnico y de facturación; Gerardo, de comercial, facturación y general. El que atiende un caso sin tener la habilidad tarda 1,5 veces más y el caso pierde 15 minutos en llegarle (el traspaso). Cada agente atiende un caso a la vez. El proyecto tiene cuatro agentes (con Estela); aquí se usan tres para que el cuadro se lea mejor.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-lab-1

El laboratorio enseña algo que no se ve en el papel: **las reglas se compensan**. Asignar por turno sin mirar el tema reparte parejo, pero manda casos a quien no sabe resolverlos y los hace tardar más. Asignar solo por habilidad evita eso, pero puede dejar a una agente con todos los casos largos. Y ordenar la fila por prioridad ayuda a las urgencias, a costa de los casos de baja prioridad que esperan más. No hay una configuración perfecta: hay que **probarla con los casos de un día real antes de activarla**, justo como se hace aquí.

## SLA: el reloj de primera respuesta y de resolución, las pausas y el escalamiento

Un **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio) es la promesa de cuánto se va a tardar. En atención al cliente suele haber dos relojes por caso:

- **Primera respuesta** (*first response*): cuánto tarda alguien de la empresa en contestar de verdad (no un mensaje automático).
- **Resolución** (*resolution*): cuánto tarda en resolverse.

Los plazos dependen de la prioridad. En Fibra Ejemplo son de ejemplo, en **horas hábiles**:

| Prioridad | Primera respuesta | Resolución |
|---|---|---|
| Alta | 1 hora | 8 horas |
| Media | 4 horas | 24 horas |
| Baja | 8 horas | 48 horas |

Lo de «hábiles» es la clave. El reloj **solo corre en el horario de atención** (aquí, de lunes a sábado, de 8 a 20), y además se **detiene** cuando el caso está en espera: si la agente necesita que la clienta mande una foto, o que pase el técnico, el tiempo que pasa esperando no es culpa de nadie. Por eso un caso abierto un sábado a las 19:30 con prioridad alta tiene la primera respuesta a las 8:30 del lunes y no a las 20:30 del sábado.

*Diagrama: **El reloj del caso de Carmen, CS-20465.** Un día, el miércoles 21 de octubre, con el eje de 8 a 20 y una franja a la izquierda para antes de las 8:00, cuando el reloj no corre. Primera fila, primera respuesta: el caso se abre a las 7:31 y Lucía responde a las 7:48, antes de que el plazo de una hora empiece a correr: cumplida. Segunda fila, resolución: a las 7:50 se crea la orden y el caso pasa a en espera hasta las 11:55, cuando Raúl la cierra; el reloj corre de 11:55 a 12:20 y el caso se resuelve. El plazo vence a las 19:55; sin la pausa habría vencido a las 16:00. Un recuadro suma las horas hábiles reales: 0,42 contra un plazo de 8.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-4))

El caso de Carmen lo muestra. Se abrió a las 7:31, antes de que empezara el horario de atención, y Lucía respondió a las 7:48: **la primera respuesta se cumplió**, porque el reloj de una hora ni había empezado a correr. La resolución también: a las 7:50 el caso pasó a «en espera» porque hacía falta la visita del técnico (la orden `OT-61384` del CRM, que en el sistema de campo es la `OT-30165`), y el reloj se detuvo hasta que Raúl la cerró, a las 11:55. El caso se resolvió a las 12:20 con solo 0,42 horas hábiles de las 8 permitidas; sin la pausa serían 4,33 desde las 8:00. Esa pausa es lo que hace justo el SLA.

El **escalamiento** (*escalation*) es lo que pasa **antes** de que el plazo venza. Una política típica avisa a la supervisora (en Contacto Uno, Mónica) cuando el caso va por el 75 % de su plazo, y a un nivel más alto si vence. El CRM del proyecto calcula los vencimientos; el aviso de escalamiento lo configuras tú en la herramienta de turno.

*Diagrama: **El escalamiento de un caso, paso a paso.** Cuatro participantes: el reloj del CRM, la agente, la supervisora (Mónica) y la jefatura. ① Cuando el caso lleva el 75 % de su plazo, el reloj avisa a la supervisora con el caso, la cola y el tiempo que falta. ② La supervisora mira el caso y ayuda o lo reasigna. ③ La agente lo resuelve y el reloj se detiene: no hay más avisos. Si no se resuelve a tiempo: ④ el plazo vence y el CRM avisa a la jefatura; ⑤ la jefatura decide el refuerzo y qué decirle a la clienta. A la derecha, las dos fases: a tiempo y vencido.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-7))

> **Laboratorio interactivo: El reloj del SLA**
>
> Cambia la prioridad, el día y la hora en que se abre un caso, y el horario de atención. Agrega una pausa de espera y mira cuándo vence cada plazo y cuándo escala a la supervisora.
>
> Es la misma cuenta que hace el CRM del proyecto (`reglas.vencimiento`): solo cuentan las horas de atención y no cuentan las pausas. Los plazos son los del curso: primera respuesta y resolución de 1 y 8 horas hábiles para alta, 4 y 24 para media, 8 y 48 para baja. El escalamiento al 75 % del plazo de resolución es una política de ejemplo: el CRM del proyecto calcula el vencimiento, pero el aviso lo configuras tú. Para comparar con Python, corre `python -m cap09.sla --caso CS-20465`: con el botón de Carmen salen los mismos vencimientos (miércoles a las 12:55 y a las 19:55).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-lab-2

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta a la siguiente sección.* Calcular un vencimiento es repetir una pregunta: ¿cuántas horas hábiles me quedan? Se recorren los tramos hábiles uno por uno, quitando las pausas, hasta consumir el plazo:

```
# crm/reglas.py (resumido): cuándo se cumplen `horas` hábiles desde que se abrió el caso
def vencimiento(abierto, horas, pausas=()):
    restante = timedelta(hours=horas)
    for x, y in _tramos(abierto, list(pausas)):    # los tramos de 8 a 20, de lunes a sábado, sin las pausas
        if y - x >= restante:
            return x + restante
        restante -= y - x
```

### Práctica (en la terminal): Cuántos casos vencieron su plazo y por qué

Vas a calcular, sobre los 607 casos de los datos del curso, cuántos vencieron su primera respuesta y su resolución, y a ver cuánto cambia el número si cambias las reglas del reloj. Después abrirás un caso en el CRM un sábado a las 19:30 y mirarás cuándo vence. Necesitas el proyecto `crm-ejemplo` con su entorno virtual (el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y el `README.md` explican la instalación). El primer programa lee los datos y no necesita el CRM levantado:

```
python -m cap09.sla
python -m cap09.sla --sin-pausas
python -m cap09.sla --horario 8-14
python -m cap09.sla --caso CS-20465
python -m cap09.sla --sin-pausas --caso CS-20465
```

1. En la primera corrida mira las dos tablas: por prioridad y por cola. En total, la primera respuesta vence en 60 casos (9,9 %) y la resolución en 58 (9,6 %). Por cola, **facturación** es la peor en primera respuesta (16,7 %).
2. En la segunda, el mismo cálculo sin descontar las pausas: la resolución vencida sube a 168 casos (27,7 %), casi el triple.
3. En la tercera, con atención solo de 8 a 14: el número **baja** (27 casos, 4,4 % en primera respuesta, y 17, 2,8 % en resolución). Parece absurdo, y lo es: con menos horas de atención, el «reloj hábil» también corre menos horas, así que un caso que llega por la tarde vence recién al día siguiente.
4. En la cuarta y la quinta, el reloj del caso de Carmen. Con las pausas, la primera respuesta vence a las 12:55 (la pausa de la visita corrió el plazo; se respondió a las 7:48, cumplida) y la resolución a las 19:55 (resuelta a las 12:20, cumplida), con 0,42 horas hábiles reales. Sin pausas, los plazos serían las 9:00 y las 16:00 y el caso habría gastado 4,33 horas: sigue cumplido, pero la comparación muestra cuánto del tiempo es espera de la visita.

Ahora, el caso nuevo. En otra terminal, con el entorno virtual activado y desde la carpeta `crm-ejemplo`, levanta el CRM y déjalo corriendo:

```
python -m crm.api
```

Desde la primera terminal, abre un caso de «sin internet» de la cuenta de Carmen (`48214`) el sábado 5 de diciembre de 2026 a las 19:30, como si lo hubiera atendido Lucía. La llamada **escribe el caso `CS-20608` en tu base** `crm.db`; para volver a los datos originales corre `python -m crm.cargar`, que borra la base y la crea de nuevo.

```
# Windows (PowerShell)
Invoke-RestMethod -Uri http://127.0.0.1:8100/casos -Method Post -ContentType "application/json" -Headers @{"X-Usuario"="lucia"} -Body '{"cuenta_id":"48214","categoria":"sin_internet","canal":"whatsapp","abierto":"2026-12-05 19:30"}'

# macOS y Linux
curl -s -X POST http://127.0.0.1:8100/casos -H "Content-Type: application/json" -H "X-Usuario: lucia" -d '{"cuenta_id":"48214","categoria":"sin_internet","canal":"whatsapp","abierto":"2026-12-05 19:30"}'
```

**Qué observar:** cómo se calcula el vencimiento con el horario de atención. La respuesta trae `prioridad` en `alta` y `cola` en `soporte_tecnico` (los puso la categoría), `vence_respuesta` el **lunes 7 a las 08:30** y `vence_resolucion` el lunes 7 a las 15:30: el sábado solo quedaban 30 minutos hábiles, el domingo no se trabaja y el reloj sigue el lunes a las 8. El campo `sla_vencido` te dirá `true` si hoy ya pasó ese lunes, porque el CRM mide contra la hora de ahora y el caso nunca tuvo respuesta. De las corridas de los datos, la de las pausas es la que más importa: **un SLA sin pausas castiga al agente por el tiempo que espera a la cliente**, y por eso casi todos los CRM las incluyen. Los datos de la práctica son de ejemplo; en un caso real, los plazos salen de lo que la empresa prometió.

## Base de conocimiento y autoservicio: artículos que el bot y el cliente usan antes de abrir un caso

La **base de conocimiento** (*knowledge base*) es el conjunto de artículos con las respuestas a lo que más se pregunta: cómo reiniciar la ONT, qué significa cada luz, cómo leer la factura. La escribe el equipo de atención y la usan tres lectores:

- **El cliente**, en el sitio de ayuda, antes de escribir. Es el **autoservicio** (*self-service*).
- **El asistente automático**, que busca ahí lo que contesta ([capítulo 8](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html)).
- **La agente**, que la consulta mientras atiende y así todas responden lo mismo.

Cada artículo que resuelve a alguien es un caso que **no se abrió**, y esa fracción de consultas que no termina en caso se llama **deflexión** (*case deflection*). Es la forma más barata de cumplir un SLA, porque lo que no entra a la fila no vence. Por eso un buen CRM mide también los artículos: cuántas veces se leyeron, cuántas veces el lector dijo «me sirvió» y cuántas abrió un caso después de leerlos (señal de que el artículo no alcanzó).

Una regla para que funcione: **un artículo por pregunta, con pasos numerados y con fecha de revisión**. Un artículo de hace dos años que manda a un menú que ya no existe es peor que no tener ninguno.

## Omnicanal: el mismo caso por correo, chat, WhatsApp, redes y teléfono

**Omnicanal** (*omnichannel*) significa que el cliente puede empezar por un canal y seguir por otro **sin perder la historia**. Si Carmen escribe por WhatsApp, el técnico la llama al salir hacia su casa y al final recibe un correo de cierre, es **un solo caso** con tres canales, no tres casos (en los datos del proyecto usó solo WhatsApp; aquí se le suman dos canales para mostrar la idea). La diferencia con **multicanal** (*multichannel*) es esa: varios canales que no se hablan entre sí. En el multicanal, cada uno abre su caso y la clienta repite todo.

*Diagrama: **El autoservicio primero, y después un solo caso por cualquier canal.** Cinco participantes: la clienta, el asistente automático (o sitio de ayuda), la base de conocimiento, el CRM y la agente. ① La clienta busca en la web o pregunta al asistente. ② El asistente pide el artículo a la base de conocimiento. ③ La base le devuelve los pasos. ④ El asistente se los muestra; si le sirvieron, no hay caso. ⑤ Si no, abre un caso en el CRM con lo que ya intentó. ⑥ El caso entra a la cola y le toca a una agente. ⑦ La agente responde por el canal que la clienta use. Abajo, un caso de ejemplo con cuatro hechos en tres canales dentro de una sola historia.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-5))

Para que eso funcione hace falta lo del capítulo anterior: reconocer a la persona por su celular o su correo, y colgar cada interacción del mismo caso. Las operaciones del centro de contacto (turnos, colas telefónicas, calidad de las llamadas) se tratan a fondo en «Cómo funciona un call center»; el CRM solo ve el caso y su historia. Y la falla técnica que está detrás de un caso de «sin internet» se maneja en la gestión de red (el NMS): el caso del CRM guarda la queja y el estado, no el diagnóstico de red.

## Satisfacción: CSAT, NPS y el esfuerzo del cliente

Un caso resuelto a tiempo no es lo mismo que un cliente satisfecho. Para saberlo se le pregunta, y hay tres preguntas que conviene no confundir porque miden cosas distintas:

- **CSAT** (*Customer Satisfaction Score*, satisfacción): «¿Qué tan satisfecho quedó con la atención?», de 1 a 5. Se reporta como el porcentaje de respuestas de 4 y 5. Mide **un momento**: el caso de hoy.
- **NPS** (*Net Promoter Score*): «¿Qué tan probable es que nos recomiende?», de 0 a 10. Los de 9 y 10 son promotores, los de 0 a 6 son detractores, y el resultado es el porcentaje de promotores menos el de detractores. Lo propuso Fred Reichheld en la *Harvard Business Review* en 2003. Mide **la relación**, no un caso.
- **CES** (*Customer Effort Score*, esfuerzo del cliente): «¿Qué tan fácil fue resolver su problema?». Se reporta como el promedio. Salió de un estudio de la misma revista, en 2010, que encontró que reducir el esfuerzo predice la lealtad mejor que «deleitar». La escala depende de la versión: el artículo de 2010 usaba de 1 a 5, y la versión que hoy se usa más, la 2.0, pide estar de acuerdo con «la empresa me lo puso fácil» de 1 a 7. Mide **qué tan fácil fue**.

*Diagrama: **Tres preguntas, tres cosas distintas.** Tres columnas, una por medida. CSAT: pregunta de satisfacción, escala de 1 a 5, se calcula como el porcentaje de respuestas 4 y 5, y mide un momento. NPS: pregunta de recomendación, escala de 0 a 10, se calcula como promotores menos detractores, y mide la relación. CES: pregunta de esfuerzo, escala de 1 a 7 en la versión 2.0, se calcula como el promedio, y mide lo fácil que fue. Una franja dice cuándo se pregunta cada una.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-6))

*Diagrama: **La encuesta atada al caso, paso a paso.** Cuatro participantes: la agente, el CRM, la clienta y el tablero. ① La agente resuelve el caso. Antes de enviar, el CRM comprueba el permiso y el canal que la clienta aceptó. ② El CRM le envía la encuesta de satisfacción, de 1 a 5. ③ La clienta responde, y la respuesta cuelga del caso, de la agente y de la cola. ④ El CRM suma la respuesta al indicador de satisfacción por cola y por agente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html#09-diagrama-8))

Para que sirvan, la encuesta se ata al caso: la respuesta cuelga del caso, la agente y la cola, y así se puede ver, por ejemplo, que la satisfacción baja justo en los casos que vencieron su primera respuesta. Y un cuidado: **la encuesta es una interacción más**, así que respeta el permiso y el canal que la cliente aceptó ([capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html)). Cuando el caso necesita una visita, el seguimiento sigue en el [capítulo 10](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html).

> **Un caso real.** Un operador FTTH (*Fiber To The Home*, fibra hasta la casa) de la región tenía su cumplimiento del SLA de resolución muy por debajo de la meta y empezó a presionar a sus agentes. Al revisar cómo se medía, descubrió que el reloj corría mientras el caso esperaba la visita del técnico o la respuesta del cliente, y que una buena parte de los casos «vencidos» eran en realidad casos detenidos por algo ajeno a la agente. Agregó el estado «en espera» con su motivo y detuvo el reloj en esos tramos: el indicador subió sin que nadie trabajara distinto, y la presión se fue donde correspondía, a la demora de las visitas. El número dejó de castigar a quien no tenía la culpa.

> **En la práctica.** Todos los CRM de atención tienen estos mismos bloques con nombres parecidos. En Zendesk y Freshdesk, las políticas de SLA se definen por prioridad y descuentan las horas fuera del calendario de atención; en Salesforce Service Cloud, los hitos de derechos (*entitlements*); en HubSpot, los tickets con pipeline; en SuiteCRM y Odoo, el módulo de mesa de ayuda con su política de SLA. Casi todos permiten enrutar por habilidad y por carga, y publicar una base de conocimiento para el autoservicio. **En otra empresa:** una aseguradora clasifica el reclamo y lo enruta al analista de la línea de seguro, con un plazo legal; una empresa de muebles enruta por producto y mide el plazo de la visita de postventa. La mecánica es la misma.

Lo que te llevas: **un caso tiene dueño, cola y reloj; el SLA se cumple con el enrutamiento, no con prisa.**

### Pruébate

- **¿Por qué el caso de Carmen cumplió sus dos plazos, si tardó casi cinco horas en resolverse (de 7:31 a 12:20)?**
  Respuesta: La primera respuesta llegó a las 7:48, antes de las 8:00, cuando el reloj de atención aún no corría. La resolución, con un plazo de 8 horas hábiles, gastó solo 0,42, porque de 7:50 a 11:55 el caso estaba en espera de la visita y el reloj se detuvo.
- **¿Cuándo vence la primera respuesta de un caso de prioridad alta abierto un sábado a las 19:30, con atención de lunes a sábado de 8 a 20?**
  Respuesta: El lunes a las 8:30: el sábado solo quedan 30 minutos hábiles, el domingo no se trabaja y el reloj sigue el lunes a las 8.
- **¿Por qué el cumplimiento del SLA sube si se reduce el horario de atención de 8 a 20 a 8 a 14?**
  Respuesta: Porque con menos horas de atención, el reloj hábil también corre menos: un caso que llega por la tarde empieza a contar recién al día siguiente. Es una trampa de la medición, no una mejora.
- **¿Qué problema trae enrutar por turno, sin mirar el tema, y qué trae enrutar solo por habilidad?**
  Respuesta: Por turno, algunos casos le tocan a quien no sabe resolverlos y tardan más. Solo por habilidad, una agente puede acumular los casos largos mientras otra queda libre: hace falta mirar también la carga.
- **¿En qué se diferencian CSAT, NPS y CES?**
  Respuesta: CSAT mide la satisfacción con un caso (1 a 5), NPS la disposición a recomendar a la empresa (0 a 10, promotores menos detractores) y CES lo fácil que fue resolver el problema (1 a 7).
- **¿Qué diferencia hay entre multicanal y omnicanal?**
  Respuesta: En multicanal cada canal abre su propio caso y no se hablan; en omnicanal el cliente puede cambiar de canal y el caso y su historia siguen siendo uno.
- **¿Qué es la deflexión de casos y qué señales muestran que un artículo de la base de conocimiento no alcanzó?**
  Respuesta: Es la fracción de consultas que se resuelven sin abrir un caso. Un artículo que no alcanza se nota porque casi nadie dice «me sirvió» y muchos lectores abren un caso justo después de leerlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. En una herramienta de mesa de ayuda, ¿cómo se le asigna a cada agente su habilidad y cómo se decide el orden en que se aplican las reglas de enrutamiento?
   Pista: busca «skills-based routing configuration help desk».
2. ¿Qué diferencia hay entre un SLA, un OLA (*Operational Level Agreement*) y un contrato de soporte con un proveedor?
   Pista: busca «SLA vs OLA vs underpinning contract».
3. ¿Cómo calcula una herramienta como Zendesk o Freshdesk el SLA con horario de atención y feriados?
   Pista: busca «business hours SLA calendar».
4. ¿Qué es el envejecimiento (*aging*) en una cola de prioridades y cómo evita que los casos de baja prioridad esperen para siempre?
   Pista: busca «priority queue aging starvation».
5. ¿Qué críticas ha recibido el NPS y por qué algunas empresas usan CES o CSAT en su lugar?
   Pista: busca «criticism of net promoter score».

### Para saber más

- [«Cómo funciona un call center»: la operación del centro de contacto](https://aaramirez.github.io/call-center/) · lectura
- [«NMS: la gestión de la red»: la falla técnica detrás de un caso](https://aaramirez.github.io/nms/) · lectura
- [Reichheld, «The One Number You Need to Grow», Harvard Business Review, 2003 (inglés)](https://hbr.org/2003/12/the-one-number-you-need-to-grow) · lectura
- [Dixon, Freeman y Toman, «Stop Trying to Delight Your Customers», Harvard Business Review, 2010 (inglés)](https://hbr.org/2010/07/stop-trying-to-delight-your-customers) · lectura
- [Cómo definir políticas de SLA en una herramienta de mesa de ayuda, documentación de Zendesk (inglés)](https://support.zendesk.com/hc/en-us/articles/4408829459866-Defining-and-using-SLA-policies-Professional-and-Enterprise) · referencia
