---
titulo: "Campañas y recorridos: venta cruzada, venta de mejora y recuperación"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 13 de 21"
url: https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Campañas y recorridos: venta cruzada, venta de mejora y recuperación

*El CRM ya sabe quién es cada cliente, qué canal prefiere y a qué segmento pertenece. Este capítulo usa todo eso para decidir qué decirle, cuándo, por dónde y a quién dejar en paz, y para comprobar con un grupo de control si la campaña vendió o solo coincidió con una venta que de todos modos iba a ocurrir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html.

**El problema que resuelve en el CRM de Fibra Ejemplo:** hasta aquí el CRM guarda quién es cada cliente (capítulo 2), a qué segmento pertenece ([capítulo 11](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html)) y por qué canal se le puede escribir ([capítulo 12](https://aaramirez.github.io/sistemas-crm/12-los-canales.html)). Falta lo que une todo eso: qué se le ofrece, en qué orden, por qué canal, cuándo se calla el sistema y cómo sabe Mariana Lozano, la jefa de marketing, si la campaña sirvió.

Es el lunes 14 de septiembre de 2026. Mariana tiene en pantalla un segmento llamado `solo_internet`: clientes de Las Acacias que pagan internet y no tienen televisión (algunos tienen voz o Wi-Fi en malla). Quiere ofrecerles televisión, y el equipo discute tres cosas a la vez. Primera: qué mensaje. Segunda: por qué canal, porque unos contestan WhatsApp y otros solo leen el correo. Tercera, la que casi nadie discute y la que más importa: **¿cómo vamos a saber que vendió la campaña y no que esos clientes habrían pedido la televisión de todos modos?** Ese día se prepara «Televisión para quien solo tiene internet» (`acacias-tv-2026-09`) con una decisión que este capítulo va a defender: apartar a propósito a 23 clientes del segmento y no escribirles. Una nota sobre las cifras: ese día el segmento tenía 121 clientes y el de «Sube a 500» de noviembre, 92; hoy, en el [capítulo 11](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html), son 141 y 95. Cada campaña se cuenta con la lista de su fecha.

> **Imagínalo así.** En un barrio donde el cartero lleva veinte años, nadie recibe el mismo sobre. A la señora que tiene el plan de 200 le deja el volante de «sube a 500»; al vecino que se mudó, nada; al que pagó tarde el mes pasado, ni una oferta ese día, porque el cartero sabe que no es el momento. Tampoco toca el timbre tres veces el mismo día ni a las once de la noche. Y cuando termina la ronda, anota quién abrió la puerta y quién no. Una campaña de un CRM es ese cartero hecho de reglas: el mensaje correcto, a la persona correcta, por la puerta correcta, en el momento correcto, y una libreta donde se anota qué pasó. Lo difícil no es mandar el mensaje: es saber a quién no mandárselo y averiguar después si el mensaje cambió algo.

## Venta cruzada y venta de mejora

Una **campaña** (*campaign*) es una acción de marketing con un público, una oferta, uno o varios canales, unas fechas y un resultado que se mide. Para quien ya es cliente hay dos clásicas, y se confunden fácil:

- **Venta cruzada** (*cross-selling*): venderle algo distinto a lo que ya tiene. A quien solo tiene internet, la **« + TV»** (US$12 al mes, decodificador incluido) o el **«Wi-Fi en malla»** (US$8 al mes, con dos puntos de acceso extra) para la casa grande.
- **Venta de mejora** (*upselling*): venderle más de lo mismo. El paso de Hogar 200 a Hogar 500, de US$30 a US$45, que la campaña **«Sube a 500»** (`acacias-sube500-2026-11`) hace sin costo de cambio y el mismo día.

Las dos son más baratas que una venta nueva por una razón simple: el cliente ya existe. No hay que captarlo (capítulo 3), ni preguntarle si la fibra llega a su casa (capítulo 4), ni instalar una acometida. El segmento sale de la base propia y la oferta se arma con lo que el CRM sabe de cada cuenta. Por eso se dice que la oferta tiene **elegibilidad** (*eligibility*): reglas que dicen quién puede recibirla. La televisión pide cuenta activa sin televisión y sin mora; «Sube a 500» pide plan de 200, y el «Wi-Fi en malla» tiene sentido en casas con muchos dispositivos y mala calidad de señal, datos que el CRM ya trae de la tabla de uso.

*Diagrama: **Tres campañas, tres segmentos, tres cobros.** De izquierda a derecha: el segmento que sale del CRM, la oferta con su precio mensual, el canal (WhatsApp, correo o SMS, *short message service*, el mensaje de texto corto del celular) y la plantilla (*template*: un mensaje ya escrito y aprobado, con huecos para el nombre) que se usa, y cómo se mide. Arriba, la venta cruzada de televisión (`solo_internet`, 121 clientes el 14 de septiembre y 141 hoy, +US$12 al mes). En el medio, la venta de mejora «Sube a 500» (`hogar_200`, 92 clientes el 12 de noviembre y 95 hoy, de US$30 a US$45). Abajo, la recuperación (37 participantes: 23 exclientes y 14 suspendidos, descuento de retención del 20 % por seis meses). En las tres, una parte del segmento queda apartada como grupo de control. La franja inferior recuerda quién ejecuta qué: el CRM decide la oferta; el pedido, la factura y el cobro son del ERP (*enterprise resource planning*, el sistema que lleva los pedidos, las facturas y los cobros).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-diagrama-1))

El pedido que nace cuando el cliente acepta (la televisión, el cambio de plan) sale del CRM y lo sigue el ERP, igual que una venta nueva; el recorrido completo está en el [capítulo 7](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html). Elena Paredes, la primera clienta de Las Acacias, lo vivió en esta campaña: recibió el WhatsApp de «Sube a 500» el jueves 12 de noviembre a las 10:00, contestó «sí» el domingo 15 a las 20:30 y la oportunidad `OP-11039` quedó ganada en ese mismo minuto. Antes, en septiembre, había caído en el grupo de control de la campaña de televisión: no recibió nada, y ese silencio es parte del experimento.

En otra empresa es lo mismo con otros nombres: una empresa de paneles solares le ofrece baterías a quien ya tiene paneles (cruzada) y más paneles a quien los llenó de sol (mejora); una aseguradora, el seguro de vida a quien ya tiene el del auto; una escuela en línea, el curso avanzado a quien terminó el básico; una mueblería, el comedor a quien compró la sala.

## Recuperación: bajas, morosos y cotizaciones abandonadas

Recuperar a un cliente es más barato que captar uno nuevo y, sobre todo, se sabe más de él. La **recuperación** (*win-back*) tiene tres públicos que se tratan distinto:

1. **Dados de baja.** Fibra Ejemplo tiene 32 bajas hasta el 30 de noviembre de 2026: 12 por competencia, 7 por precio, 5 por mala calidad, 4 por mudanza y 4 por mora. El motivo manda en la oferta. A quien se fue por precio se le ofrece un descuento; a quien se fue por calidad, primero una visita técnica de revisión, porque un descuento sobre un servicio que falla no lo trae de vuelta; a quien se mudó fuera de la red, nada, porque no hay qué ofrecerle. Por eso el segmento `bajas_recuperables` junta solo competencia, precio y mala calidad: 24 de las 32. La campaña real fue más ancha que esa regla: entre sus 23 exclientes hubo 3 bajas por mora y 1 por mudanza, a quienes la regla no les habría escrito.
2. **Morosos reconectables.** Cuentas suspendidas por una factura vencida. Un caso típico es Marcos Ibáñez (cuenta 48037), que quedó suspendido por la factura de octubre de US$45,00: cuando salió la campaña del 12 de octubre todavía no lo era, y sería público de una próxima. El cobro, el corte y la reconexión son del ERP y del curso [BSS](https://aaramirez.github.io/bss/10-cobranza.html); el CRM decide qué se les dice y por qué canal. La campaña `recupera-2026-10` escribió a 14 suspendidos entre sus 37 participantes y a todos les ofreció el mismo descuento de retención, no «ponerse al día»: en una próxima habría que decidir si a un moroso le toca primero el aviso de cobro.
3. **Cotizaciones abandonadas.** Oportunidades que llegaron a «Propuesta» y se enfriaron: 113 se perdieron allí en la historia del proyecto. Un recordatorio a los pocos días, con la factibilidad ya confirmada, rescata algunas.

**Rosa Aguirre** es el caso de recuperación de este capítulo. Vivía en la casa 266 con Hogar 200 desde febrero de 2026 y se dio de baja el 21 de agosto por la oferta de un competidor. La campaña `recupera-2026-10` le propone volver con el **descuento de retención**, 20 % por seis meses: de US$30,00 a US$24,00 al mes. La cuenta es fácil de hacer: el descuento cuesta US$6,00 al mes durante seis meses, US$36,00 en total. Supón, como ejemplo, que cada mes de Rosa deja US$10,00 de margen (lo que queda después de los costos de servirla): esos US$36,00 se cubren con cuatro meses de margen, y con la permanencia de 12 meses que pide la oferta quedan US$120,00 de margen contra US$36,00 de descuento. Si Rosa se fuera al tercer mes, el descuento no se habría pagado.

En la historia del proyecto, la campaña salió el lunes 12 de octubre de 2026 (casi dos meses después de la baja). A Rosa le llegó un WhatsApp a las 11:37; lo abrió y no volvió. De los 37 participantes, una sola cuenta, de una excliente dada de baja por competencia, volvió el 4 de noviembre. Un caso entre 26 contactados. Más adelante hay que decidir qué se puede concluir de eso, y la respuesta incómoda es: casi nada.

## Recorridos: disparadores, esperas, ramas y salidas

Una campaña de un solo mensaje es un envío. Casi todas las campañas útiles son varias cosas encadenadas: escribir, esperar, ver si el cliente contestó, probar otro canal. A eso se le llama **recorrido** (*journey*, *workflow* o *flujo de trabajo*): un diagrama que cada cliente recorre a su propio ritmo, con cuatro piezas.

- **Disparador** (*trigger*): lo que mete a un cliente al recorrido. Puede ser un evento (se registró una baja), una fecha (30 días antes de que termine la permanencia), un cambio de campo (el segmento pasó a `en_riesgo`) o la entrada a una lista.
- **Espera** (*wait*): una pausa de tiempo («espera 3 días») o hasta que ocurra algo («espera hasta que conteste, con un máximo de 3 días»).
- **Rama** (*branch*): una condición que reparte a los clientes. Respondió o no respondió; abrió el correo o no; tiene permiso de WhatsApp o no.
- **Salida** (*exit*): lo que saca al cliente del recorrido antes del final: compró (la meta), pidió que no le escribieran, abrió un caso de servicio, o llegó al último paso sin respuesta.

Cada cliente es una pequeña **máquina de estados** (*state machine*): en cada momento está en un solo paso, y el sistema lo mueve cuando se cumple una condición o pasa el tiempo. No es una lista de envíos: en el mismo minuto, cien clientes del mismo recorrido están en pasos diferentes.

*Diagrama: **El recorrido de recuperación de Rosa.** Se lee de arriba hacia abajo. El disparador es la entrada al segmento `bajas_recuperables`. Primero pasan por los filtros: permiso vigente y supresión. Luego sale una plantilla de WhatsApp con el descuento de retención; el recorrido espera 3 días, o hasta que Rosa conteste. Si contestó, el recorrido termina y una persona de ventas la llama; si no, sale un correo y espera 4 días más; si sigue sin respuesta, sale un SMS corto y el recorrido termina. En cualquier punto, una compra o una baja de suscripción la saca del recorrido. Los rombos son ramas, los rectángulos con borde cálido son salidas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-diagrama-2))

> **Laboratorio interactivo: Diseña un recorrido**
>
> Cien clientes simulados de Las Acacias (con permisos, canal preferido y reacciones fijas) recorren el recorrido que armas: elige el canal de cada uno de los tres pasos y los días de espera entre ellos, y decide si el recorrido respeta los permisos y el canal preferido. Mira por qué rama sale cada cliente, cuántos compran, cuántos reciben mensajes de más y a cuántos nunca se les pudo escribir.
>
> Cien clientes inventados, siempre los mismos (semilla fija). Cada uno tiene un canal preferido, permisos por canal (la llamada casi nunca los tiene) y una reacción fija a cada canal: si contesta o compra y en cuántos días. «Compra» incluye contestar que sí. Los porcentajes de reacción son supuestos del laboratorio, no medidas del proyecto. Si esperas menos que lo que tarda un cliente en contestar, el siguiente mensaje sale «de más». Al apagar los permisos, los mensajes salen igual y se cuentan los que no debieron salir.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-lab-1

## Orquestación entre canales

La **orquestación** (*orchestration*) decide, para cada cliente y en cada paso, **por cuál canal** se le escribe. Tiene tres reglas, y la tercera es la que más se olvida:

1. **Primero el permiso.** Un canal sin consentimiento vigente no existe para esa persona (el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) lo desarrolla).
2. **Después la preferencia.** Entre los canales permitidos, el que el cliente prefiere. El CRM guarda el campo `canal_preferido`, y los datos del proyecto lo reparten así: WhatsApp 664 contactos, correo 243, llamada 176, SMS 116.
3. **Preferencia no es permiso.** Rosa dijo que prefiere que la llamen, pero en su historial de consentimientos no hay ningún permiso de llamada: solo correo, WhatsApp y SMS. Un recorrido ingenuo la pondría en la cola de llamadas; uno bien hecho usa el primer canal permitido, que en su caso es WhatsApp. Lo mismo le pasa a Julio Rivero, que también prefiere llamada y tampoco tiene ese permiso.

Dos detalles de cada canal cambian lo que el recorrido puede hacer. Fuera de la ventana de 24 horas de WhatsApp (que se abre cuando el cliente escribe, como se vio en el [capítulo 12](https://aaramirez.github.io/sistemas-crm/12-los-canales.html)), solo se puede mandar una plantilla aprobada (el mensaje preaprobado), y una de la categoría marketing tiene un costo por mensaje; el texto libre responde con el código de error 409 (*conflict*, «no se puede ahora») y el motivo `fuera_de_ventana`. Y toda campaña tiene un horario: los envíos de las tres campañas con grupo de control salen entre las 10:00 y las 12:00, no a medianoche (la preventa de Los Robles, sin control, salió entre las 09:03 y las 20:59, y el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) la audita).

*Diagrama: **Cómo se elige el canal de cada paso.** Una cadena de decisiones, de arriba hacia abajo, para un cliente que llegó a un paso de envío. ¿Está suprimido hoy (mora, caso abierto, cliente nuevo, otro mensaje reciente)? Si sí, sale sin recibir nada. Si no: ¿su canal preferido tiene permiso vigente? Si sí, se usa. Si no, se prueba el siguiente canal de la reserva (WhatsApp, correo, SMS) con permiso vigente. Si ninguno lo tiene, el cliente sale por «sin canal» y se anota en la ficha para pedirle permiso en la próxima interacción. Al lado, el caso de Rosa: prefiere llamada, no tiene permiso de llamada, el primer canal con permiso es WhatsApp.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-diagrama-3))

En la campaña de recuperación del proyecto, las reglas dejan 27 de los 37 participantes con canal: 12 por WhatsApp, 14 por correo y 1 por SMS. Los otros 10 son los que habían recibido otro mensaje de marketing 28 días antes, y ya se habla de ellos en la sección siguiente.

## Frecuencia máxima y supresión

El peor enemigo de una campaña es la campaña de al lado. Cada área tiene su propio calendario: marketing con su oferta, cobranza con su recordatorio, servicio con su encuesta. Si nadie los junta, el mismo cliente recibe cuatro mensajes en tres días y responde con el botón de «dejar de recibir». Dos reglas lo evitan.

La **frecuencia máxima** (*frequency cap*) limita cuántos mensajes de marketing recibe un cliente en una ventana: por ejemplo, uno cada 30 días. La **supresión** (*suppression*) excluye de la campaña a quien en ese momento no debería recibirla:

- el que **ya compró** lo que se ofrece (a quien ya tiene televisión no se le ofrece televisión);
- el que **tiene un caso abierto**, porque nadie quiere una oferta mientras no tiene internet;
- el que **está en mora**: la ofrece el cobrador, no el vendedor;
- el cliente **nuevo**, con menos de 30 días: está en su bienvenida, no en su segunda venta;
- y, según la campaña, el que está **dado de baja** (menos en la de recuperación, que es justo para ellos).

Lo que muestran los datos es incómodo. La campaña «Sube a 500» no aplicó estas reglas, y con ellas habría dejado fuera a 22 de los 92 participantes de noviembre (hoy el segmento tiene 95): 13 en mora, 8 cuentas nuevas y 2 con un caso abierto (una cuenta cae en dos reglas). A la de televisión le habrían sobrado 20 de los 121 de septiembre (hoy son 141): 14 cuentas nuevas, 4 en mora y 2 con un caso abierto. Es la diferencia entre una campaña y un ataque de mensajes.

*Diagrama: **Las supresiones de «Sube a 500», una por una.** Un embudo horizontal con las cuentas que entraron en el segmento `hogar_200` el 12 de noviembre de 2026 a las 9:00: 92 participantes. Cada barra quita a quienes tienen un motivo para no recibir la oferta ese día: 13 en mora (con una factura vencida sin pagar), 8 cuentas nuevas (menos de 30 días de alta), 2 con un caso de servicio abierto. Como una cuenta cae en dos reglas, se quitan 22 cuentas distintas y quedan 70. A la derecha, la advertencia: la supresión se aplica **antes** de sortear el grupo de control; si se aplica después, el control y el tratamiento dejan de ser comparables.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-diagrama-4))

Hay un orden que importa mucho: **primero la supresión, después el sorteo del grupo de control**. Si se sortea primero y se suprime después solo del tratamiento, el control queda con clientes en mora y casos abiertos que el tratamiento ya no tiene, y la comparación se tuerce. Todos los participantes, de los dos grupos, pasan por las mismas reglas.

> **Laboratorio interactivo: Frecuencia y supresión**
>
> Los 250 participantes de las tres campañas reales del proyecto (televisión del 14 de septiembre, recuperación del 12 de octubre y «Sube a 500» del 12 de noviembre), con la marca de qué regla de supresión les toca. Enciende y apaga cada regla y mueve los días mínimos entre dos mensajes de marketing: mira a cuántos se les deja fuera en cada campaña, cuántos clientes recibieron dos o tres mensajes en dos meses y qué cuentas pasan de recibir varios a recibir uno.
>
> Los 250 participantes (tratamiento y control) de las tres campañas con grupo de control del proyecto: televisión (14 de septiembre de 2026, 121), recuperación (12 de octubre, 37) y «Sube a 500» (12 de noviembre, 92). Las marcas de mora (factura vencida sin pagar), caso abierto y cuenta nueva se calculan al inicio de cada campaña, y los días desde el mensaje anterior salen de los envíos reales. En la recuperación no suprimen la mora ni la baja: son el público. El control se evalúa igual que el tratamiento, y por eso el histograma cuenta solo a quienes de verdad habrían recibido el mensaje (el tratamiento). Es lo mismo que calcula `python -m cap13.recorrido`.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-lab-2

*Esta sección tiene código; si no programas, lee los resultados de la práctica y sigue.*

### Práctica (en la terminal): Mira a quién no se le debió escribir

Con el proyecto `crm-ejemplo` vas a aplicar las reglas del capítulo a las campañas reales del proyecto, sin mandar nada, y a ver el recorrido de Elena contra el simulador de WhatsApp. El proyecto se instala como explica el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y el `README.md`; los comandos van desde la carpeta `crm-ejemplo`, con el entorno virtual activado y la base cargada con:

```
python -m crm.cargar
```

Y ahora, a mirar:

```
python -m cap13.recorrido --campana acacias-sube500-2026-11
python -m cap13.recorrido --campana recupera-2026-10
```

Los dos primeros comandos solo leen la base y no escriben nada; el de Elena, el cuarto paso, sí escribe, y se avisa allá. Para cada participante revisa el permiso vigente en el historial de consentimientos, elige el canal con la regla del capítulo (el preferido si tiene permiso; si no, WhatsApp, correo o SMS) y calcula las supresiones al inicio de la campaña. La parte que decide el canal es esta:

```
preferido = contacto["canal_preferido"]
if preferido and permiso_vigente(con, contacto["contacto_id"], preferido, momento):
    return preferido, "su canal preferido"
for canal in CANALES:                      # la reserva: whatsapp, correo, sms
    if permiso_vigente(con, contacto["contacto_id"], canal, momento):
        return canal, f"el preferido ({preferido}) no tiene permiso"
return None, "no tiene permiso en ningún canal"
```

1. En «Sube a 500», lee la línea de supresiones por regla y cuántos quedan.
2. En la recuperación, busca la línea de Rosa Aguirre (cuenta 48266): su canal preferido es la llamada y la regla elige WhatsApp.
3. Busca a Julio Rivero (48190): lo mismo, y su canal es el correo.
4. Ahora el recorrido de Elena contra el simulador de WhatsApp. **Este paso escribe**: crea una actividad en la línea de tiempo de la cuenta 48211 (`POST /actividades`) y reinicia el simulador (`/reiniciar`), así que correrlo dos veces duplica la actividad; para volver al principio, recarga la base con `python -m crm.cargar`. Abre dos terminales más con el entorno activado (puertos 8100 y 8103 por omisión). En una, la API del CRM:

```
python -m crm.api
```

En otra, el simulador de WhatsApp:

```
python -m servicios.whatsapp
```

Y en la primera terminal corre:

```
python -m cap13.recorrido --elena
```

**Qué observar:** en «Sube a 500» el script dice `{'mora': 13, 'caso abierto': 2, 'nuevo': 8}` y 22 suprimidos de 92: la campaña real escribió a todos. En la recuperación, la única supresión es `otro mensaje en 30 días` (10 de 37), porque la campaña de televisión había salido 28 días antes; la mora y la baja no suprimen porque son el público. Rosa y Julio prefieren llamada y no tienen permiso de llamada: la regla los pasa a WhatsApp y a correo. En el recorrido de Elena, la plantilla de marketing cuesta US$0,06 (precio de ejemplo del simulador); el texto libre antes de que ella conteste da `409 fuera_de_ventana`; después de su «SÍ» el texto libre sale gratis y la actividad queda en la línea de tiempo de la cuenta 48211.

## Grupo de control y pruebas A/B

Una cuenta de cuántos compraron después de la campaña no demuestra nada. Dentro de un mes, en cualquier segmento de 100 clientes, algunos pedirán televisión sin que nadie se lo ofrezca: una mudanza, un partido importante, un vecino que la tiene. Para separar lo que trae la campaña de lo que habría pasado igual hace falta un **grupo de control** (*control group* o *holdout*): una parte del segmento que **se aparta a propósito y no recibe el mensaje**, elegida al azar, y se mide igual que el resto. A los que sí lo reciben se les llama grupo de **tratamiento** (*treatment*).

La diferencia entre las dos tasas de compra es el **efecto** de la campaña, y suele llamarse **incremento** (*lift* o *uplift*): cuánto más compra el grupo que recibió la campaña que el que no la recibió. Lo que el grupo de control compra «solo» son las ventas que habrían ocurrido igual: no cuentan como mérito de marketing.

*Diagrama: **Tratamiento contra control en la campaña de televisión.** Arriba, el segmento `solo_internet` (121 clientes) y la flecha del sorteo que lo parte en dos: tratamiento (98) y control (23, un 19 %). Abajo, dos barras de conversión (*conversion*: la parte de los clientes que compró): tratamiento, 11 de 98 compraron (11,2 %); control, 1 de 23 compró (4,3 %). Entre las barras, la diferencia de 6,9 puntos y, en grande, la advertencia: el intervalo de confianza del 95 % de esa diferencia va de −10,5 a +15,4 puntos. Como incluye el cero, la campaña pudo no haber hecho nada. A la derecha, el valor p de Fisher (*p-value*: la probabilidad de ver un reparto así si la campaña no hiciera nada), 0,46, y cuántos clientes por grupo harían falta para notar esa diferencia con 80 % de potencia: unos 238.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-diagrama-5))

Con los datos de la campaña de televisión (14 de septiembre al 15 de octubre de 2026) la cuenta sale así. En el tratamiento compraron 11 de 98 clientes: 11,2 %. En el control, 1 de 23: 4,3 %. La diferencia es de 6,9 puntos, y si fuera exacta, de las 11 ventas unas 6,7 las trajo la campaña y 4,3 habrían ocurrido igual. Mariana tenía derecho a celebrar. Pero el control tiene solo 23 clientes: una venta más o una menos mueve su tasa más de 4 puntos. Cuando se calcula el **intervalo de confianza** (*confidence interval*, el rango de valores que la muestra todavía permite) de la diferencia, va de −10,5 a +15,4 puntos: puede ser que la campaña haya vendido bastante, o nada, o un poco de lo contrario. La **prueba exacta de Fisher**, que pregunta qué tan raro sería este reparto si la campaña no hiciera nada, da un valor p de 0,46: si la campaña no hiciera nada, un reparto tan desigual o más ocurriría por puro azar en el 46 % de los casos. Lo que sí se puede decir con honestidad es «la campaña apunta a favor y no se puede probar todavía».

La de «Sube a 500» (10 de 74 contra 1 de 18, 13,5 % contra 5,6 %) tiene el mismo problema (valor p de 0,69). Su diferencia es de 8,0 puntos con las tasas sin redondear (13,51 y 5,56); restando las ya redondeadas daría 7,9. Y la de recuperación es el ejemplo extremo: 1 compra en 26 contactados y 0 en 11 de control. La diferencia es de 3,8 puntos, con un intervalo de −22,2 a +18,9. Con 37 participantes no se mide **nada**: ni si el descuento funciona, ni si no. Para notar una diferencia como la de televisión (11,2 % contra 4,3 %) con un 80 % de probabilidad de detectarla (la **potencia**, *statistical power*), hacen falta unos 238 clientes por grupo. Fibra Ejemplo tiene 201 clientes activos: con una base así, la lección no es «no midas», sino «mide en serio donde se pueda, y para lo demás usa varias campañas juntas o plazos más largos».

> **Laboratorio interactivo: La recuperación con grupo de control**
>
> Parte del caso real: 37 participantes, 1 compra entre 26 contactados y ninguna entre 11 de control. Cambia cuántos participantes hay, qué parte se aparta como control y qué oferta se hace (con un efecto supuesto en el laboratorio: sin oferta vuelve el 3 %, y cada nivel de descuento suma puntos) y vuelve a sortear 200 veces. Mira cuánto se mueve la diferencia estimada de un sorteo a otro, cuándo el intervalo deja de incluir el cero y cuántas de las ventas se debieron de verdad a la campaña.
>
> Supuesto del laboratorio (no es una medida del proyecto): sin oferta, vuelve el 3 % de los exclientes; cada descuento suma 3, 6 o 9 puntos a los que reciben el mensaje. «Caso real»: 1 compra entre 26 contactados y 0 entre 11 de control, con la oferta del 20 % (37 participantes). Con los otros tamaños, cada «Otro sorteo» reparte de nuevo a los clientes y repite la campaña. El histograma repite el mismo diseño 200 veces con sorteos distintos: es lo que habrías visto en 200 campañas iguales. La línea verde es el efecto verdadero del supuesto; la negra, lo que midió este sorteo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html#13-lab-3

Tres cuidados prácticos con el control. **Se sortea y se aparta antes de empezar**, no después de ver quién contestó. **Se aparta de verdad**: si ventas llama al grupo de control por su cuenta, deja de ser control. Y **no todo lleva control**: un aviso de corte de servicio por una obra, un recordatorio de pago o un mensaje de bienvenida son comunicaciones de servicio, y retenerlas para medir un efecto no sería correcto. El control es para ofertas, donde no recibir un mensaje no le hace daño a nadie.

La **prueba A/B** (*A/B test*) es el mismo mecanismo con dos versiones del mensaje en vez de «mensaje contra nada»: la mitad de los clientes recibe la versión A (por ejemplo, el descuento en dólares) y la otra mitad la B (el descuento en porcentaje), y se compara cuál convierte más. Todas las condiciones, menos una, se mantienen iguales; el tamaño de los grupos importa por la misma razón de antes, y mirar el resultado cada día y detener la prueba cuando conviene es una trampa clásica. En las dos pruebas, la medición de las ventas debe cerrarse con el ingreso real de la factura, no con el clic ([capítulo 17](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html)).

*Esta sección tiene código; si no programas, lee los resultados de la práctica y sigue.*

### Práctica (en la terminal): ¿Vendió la campaña o solo coincidió?

Con el proyecto `crm-ejemplo` vas a medir las tres campañas con grupo de control con las cifras que calcula el capítulo: tasas, diferencia, intervalo de confianza, valor p y tamaño de muestra. Los comandos van desde la carpeta `crm-ejemplo`, con el entorno virtual activado. El script lee `datos/envios.csv`, donde cada fila es un cliente al que la campaña quiso llegar, con su grupo y su resultado.

```
python -m cap13.control
python -m cap13.control --campana recupera-2026-10
python -m cap13.control --todas
```

La pieza central es el intervalo de confianza de una proporción con el método de Wilson, que se comporta bien con grupos pequeños como el de control:

```
def wilson(x: int, n: int) -> tuple[float, float]:
    p = x / n
    centro = (p + Z95**2 / (2 * n)) / (1 + Z95**2 / n)
    mitad = Z95 * sqrt(p * (1 - p) / n + Z95**2 / (4 * n**2)) / (1 + Z95**2 / n)
    return centro - mitad, centro + mitad
```

1. En la campaña de televisión, lee las dos tasas, la diferencia y su intervalo.
2. Compara el intervalo del grupo de control con el del tratamiento: ¿cuál es más ancho y por qué?
3. Lee la línea de «ventas que trajo la campaña» y la del tamaño de muestra.
4. Repite con la recuperación y con `--todas`.
5. Mira la tabla por canal: es una pista, no una conclusión, porque no hay un control por canal.

**Qué observar:** televisión da `11 de 98 = 11.2 %` contra `1 de 23 = 4.3 %`, una diferencia de `+6.9 puntos` con intervalo de `-10.5 a +15.4` y valor p de `0.46`; el script calcula unos 238 clientes por grupo para notarla. La recuperación da `1 de 26` contra `0 de 11`, `+3.8 puntos` y un intervalo de `-22.2 a +18.9`: con tan pocos participantes el intervalo es tan ancho que no dice nada. «Sube a 500» da `+8.0 puntos` con intervalo de `-13.1 a +18.6` (el script resta las tasas sin redondear; con las del texto, 13,5 y 5,6, saldría 7,9). Ninguna de las tres alcanza el 0.05 del valor p. Por eso en la práctica los controles se hacen más grandes (entre el 10 y el 20 % del segmento) o se acumulan varias campañas antes de decidir.

## Plataformas de automatización de marketing

Casi nadie programa recorridos desde cero. Las plataformas de **automatización de marketing** (*marketing automation*) ofrecen el lienzo donde se arrastran disparadores, esperas, ramas y envíos, y los conectan con las listas, las plantillas y las métricas de apertura. Como ejemplos del mercado: los *workflows* de HubSpot, *Journey Builder* de Salesforce Marketing Cloud, los *Canvas* de Braze, y las de código abierto, Mautic y el módulo de Marketing Automation de Odoo, que se enlaza con el CRM del mismo sistema. Twenty también tiene *workflows*, más orientados a automatizar tareas del CRM que a campañas masivas. En todas aparecen las mismas piezas que viste: segmento, disparador, espera, rama, salida, frecuencia y grupo de control; lo que cambia es dónde se dibuja y quién pasa la factura.

La decisión que importa no es qué herramienta usar sino dónde vive cada dato. El **permiso** y la **supresión** tienen que ser los del CRM, no una copia vieja en la plataforma de envíos: una baja pedida por el enlace del correo debe llegar al CRM y apagar también el WhatsApp. El **resultado** (quién compró de verdad) vuelve desde el ERP al CRM y de ahí a la medición, no desde el clic. Esa integración (con *webhooks* y eventos, [capítulo 2](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html)) es el trabajo que más tarda y el que más cuesta cuando se omite.

> **Un caso real.** Un operador de fibra hasta la casa (FTTH, *fiber to the home*) de la región lanzó una campaña de recuperación de bajas por precio con un descuento del 20 %. Midió el éxito por el número de exclientes que volvieron en el mes, y marketing celebró. Meses después, al calcular cuántos habrían vuelto sin la oferta, descubrieron que casi todos eran personas que ya habían pedido una reconexión por su cuenta. La campaña le había regalado el 20 % de descuento durante seis meses a clientes que iban a volver igual. En la siguiente edición se apartó un 15 % de la lista como grupo de control, se suprimió a quien ya había pedido volver y el descuento solo se ofreció a quien no había respondido en dos semanas.

> **En la práctica.** Antes de lanzar una campaña, Mariana revisa cinco líneas: quién es el público y cuántos son; qué reglas de supresión aplica y cuántos deja fuera; qué porcentaje se aparta como control y con qué tamaño; en cuántos días y con qué métrica se va a decidir; y quién del ERP o de finanzas valida el ingreso. Si no cabe en cinco líneas, todavía no es una campaña.

Lo que te llevas: **una campaña es un segmento, una oferta, una secuencia de canales con permiso y un grupo de control; sin el grupo, no se sabe si vendió.**

### Pruébate

- **¿En qué se diferencian la venta cruzada y la venta de mejora, con un ejemplo de Fibra Ejemplo?**
  Respuesta: La cruzada vende algo distinto a lo que el cliente ya tiene (la televisión a quien solo tiene internet); la de mejora vende más de lo mismo (de Hogar 200 a Hogar 500).
- **Rosa Aguirre prefiere que la llamen, pero no tiene ningún permiso de llamada registrado. ¿Por qué canal le escribe el recorrido y por qué?**
  Respuesta: Por el primer canal de la reserva con permiso vigente, WhatsApp en su caso: la preferencia solo decide entre los canales permitidos, y la llamada no lo está.
- **¿Por qué se aplica la supresión antes de sortear el grupo de control y no después?**
  Respuesta: Porque si se suprime solo del tratamiento, el control queda con clientes en mora o con casos abiertos que el tratamiento ya no tiene, y los dos grupos dejan de ser comparables.
- **La campaña de televisión tuvo 11 compras de 98 en tratamiento y 1 de 23 en control. ¿Por qué no basta con decir «11,2 % contra 4,3 %»?**
  Respuesta: Porque el control es tan pequeño que una venta más o menos cambia su tasa más de 4 puntos; el intervalo de confianza de la diferencia (de −10,5 a +15,4 puntos) incluye el cero, así que no se puede descartar que la campaña no haya hecho nada.
- **¿Por qué una comunicación de servicio, como el aviso de un corte, no lleva grupo de control?**
  Respuesta: Porque retenerla le haría daño al cliente; el control es para ofertas, donde no recibir un mensaje no perjudica a nadie.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué casos se prefiere la prueba exacta de Fisher a la prueba de la χ² (*chi-square*) para comparar dos proporciones?
   Pista: busca «Fisher exact test vs chi-square small samples».
2. ¿Cómo se calcula el tamaño de muestra de una prueba A/B, y qué se decide antes: la diferencia mínima que importa, la potencia o el nivel de significancia?
   Pista: busca «sample size calculator A/B test».
3. ¿Qué es el «problema de mirar el resultado cada día» (*peeking*) en una prueba A/B y cómo se corrige?
   Pista: busca «A/B testing peeking problem sequential testing».
4. ¿Qué es el modelado de incremento (*uplift modeling*) y en qué se diferencia de predecir quién va a comprar?
   Pista: busca «uplift modeling persuadables sure things lost causes».

### Para saber más

- [Odoo: Marketing Automation (documentación oficial)](https://www.odoo.com/documentation/18.0/applications/marketing/marketing_automation.html) · referencia
- [Mautic: documentación (código abierto)](https://docs.mautic.org/) · referencia
- [HubSpot: crear flujos de trabajo](https://knowledge.hubspot.com/workflows/create-workflows) · referencia
- [Braze: Canvas, el lienzo de recorridos](https://www.braze.com/docs/user_guide/engagement_tools/canvas/) · referencia
- [Evan Miller: calculadora de tamaño de muestra para pruebas A/B (inglés)](https://www.evanmiller.org/ab-testing/sample-size.html) · herramienta
- [Uplift modelling, Wikipedia (inglés)](https://en.wikipedia.org/wiki/Uplift_modelling) · lectura
- [Cobranza, corte y reconexión: curso BSS](https://aaramirez.github.io/bss/10-cobranza.html) · lectura
