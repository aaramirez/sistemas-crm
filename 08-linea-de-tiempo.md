---
titulo: "La línea de tiempo del cliente: cada interacción en el CRM"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 08 de 21"
url: https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La línea de tiempo del cliente: cada interacción en el CRM

*Carmen escribió por WhatsApp, llamó, contrató por la web y recibió un técnico, y cada vez la atendió alguien que no sabía lo que había pasado antes. Este capítulo muestra cómo el CRM de Fibra Ejemplo junta correos, llamadas, chats, bots, redes y visitas a la web en una sola historia, cómo reconoce a la persona detrás de cada hecho y qué se queda en el CRM y qué se va a la bodega de datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html.

Imagina que Carmen escribe por WhatsApp el miércoles 21 de octubre de 2026, a las 7:31: la luz de su **ONT** (*Optical Network Terminal*, el equipo de su casa que recibe la fibra) está roja. El asistente de la empresa le contesta al instante y le pide reiniciar el equipo; no funciona, y a las 7:48 Lucía, de Contacto Uno, toma el caso. Si cada canal guardara lo suyo en su propio rincón, Lucía no sabría que el asistente ya le pidió reiniciar: Carmen repetiría todo, se molestaría y el caso empezaría con mala nota. Nadie hizo nada mal: el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) de Fibra Ejemplo sería solo un archivo más en un rincón. Este capítulo trata de lo que falta en ese cuento: **una sola historia por cliente**, que cualquiera que lo atienda pueda leer en segundos.

> **Imagínalo así.** Piensa en tu expediente médico. Te atienden en el consultorio de medicina general, en el laboratorio, en urgencias, en la farmacia y por videoconsulta. Cada lugar anota lo suyo, pero el médico que te recibe hoy abre **una sola historia**, ordenada por fecha: el análisis de sangre del mes pasado, la receta, la visita a urgencias. Si cada consultorio guardara su papel por separado, tendrías que contarlo todo en cada puerta. La línea de tiempo del CRM es ese expediente, y los «consultorios» son los canales.

*En otra empresa pasa lo mismo:* en un banco o una aseguradora, el cliente habla por sucursal, app, teléfono y correo; en una empresa de cursos, por la plataforma, el chat y el soporte. Sin una historia única, cada canal trata al cliente como si fuera la primera vez.

*Diagrama: **Un paciente, una historia.** A la izquierda, cinco canales por los que habla el mismo cliente: teléfono, WhatsApp, web y app, correo y calendario, y redes sociales. A la derecha, la línea de tiempo de Carmen Díaz con seis hechos en orden: el 15 de noviembre de 2025 llega por el anuncio de Facebook; el 20 de noviembre llama para preguntar la fecha; el 3 de diciembre contrata por la web; el 5 de diciembre el servicio queda activo; el 21 de octubre de 2026, a las 07:31, abre el caso `CS-20465` por WhatsApp (luz roja) y el asistente le contesta al instante; ese mismo día Raúl cierra la reparación en campo y el caso se resuelve a las 12:20. Una nota dice que el agente ve todo sin saber por qué puerta entró cada hecho.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-diagrama-1))

Esa historia tiene una consecuencia práctica que conviene decir desde el principio: **si una interacción no está en la línea de tiempo, para la empresa no ocurrió.** La clienta sí lo recuerda, el agente no.

## Actividad y evento: la fila del CRM y la señal de una máquina

Lo que se ve en la línea de tiempo viene de dos lugares. Una **actividad** (*activity*) es una fila del CRM, en la tabla `actividades`, que cuenta algo que le pasó al cliente. Tiene un **origen**: una persona que la escribe (una llamada, una nota, una reunión, una tarea) o un sistema que la crea solo (un `cambio_etapa`, el `estado_pedido`, el `servicio_activo` del [capítulo 7](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html), una `orden_creada`). Un **evento** (*event*) es la señal cruda que registra una máquina sin que nadie escriba: un clic, una visita a una página, la apertura de un correo. Los eventos crudos de la web van a la tabla `visitas`, y llegan a la línea de tiempo solo cuando se sabe de quién son, y casi siempre resumidos.

*Diagrama: **Actividad frente a evento.** Dos columnas comparadas fila por fila. La actividad es una fila del CRM con un origen (una persona o un sistema), hay pocas por cliente, dice qué pasó y qué sigue, llega cuando alguien la escribe o el sistema la crea, sirve a quien atiende después y en el proyecto vive en la tabla `actividades` (6.480 filas). El evento es la señal cruda de una máquina, hay muchísimos, dice qué pasó y cuándo, llega en el momento o por lotes, sirve a quien mide y segmenta y vive en la tabla `visitas` (3.714 filas).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-diagrama-2))

La diferencia importa por el volumen. Un cliente tiene decenas de actividades en un año; una máquina registra miles de clics. Si los dos tipos se mezclan sin filtro, el vendedor que abre la ficha se ahoga en clics. Por eso, como veremos en la penúltima sección, la línea de tiempo guarda **todo** pero muestra **poco**: filtra, agrupa y resume.

*Esta sección tiene código; si no programas, lee este párrafo y salta al laboratorio.* En el CRM de ejemplo cada actividad es una fila con la persona a la que pertenece, el canal, el tipo, un resumen y una referencia al sistema de origen. Así se cuelga un hecho de una persona:

```
# crm/api.py: lo que hace falta para colgar un hecho de una persona
class ActividadNueva(BaseModel):
    contacto_id: str          # de quién es
    canal: str                # web, whatsapp, correo, telefono...
    tipo: str                 # visita, mensaje, llamada...
    resumen: str              # lo que ve el agente en la ficha
    referencia: str | None    # el id del hecho en el sistema que lo generó
```

El campo `referencia` es el que evita duplicados y permite volver a la fuente: el CRM guarda el resumen y la dirección del original, no el original.

## Correo y calendario sincronizados, y llamadas con telefonía integrada (CTI)

El **correo** y el **calendario** se sincronizan con el CRM por un permiso de la persona: el vendedor conecta su buzón (Microsoft 365 o Google Workspace) y los mensajes que cruzan con el correo de un cliente aparecen solos en su línea de tiempo, junto con las citas del calendario. Nadie copia nada a mano. Lo que sí hay que cuidar es el **permiso**: el CRM solo sincroniza lo que el usuario autorizó y solo los mensajes con contactos que ya existen.

La **telefonía integrada** (*CTI, Computer Telephony Integration*) une la central telefónica con el CRM. Cuando entra una llamada, la central le pasa el número al CRM, el CRM reconoce a la persona y abre su ficha en la pantalla de la agente **antes de que descuelgue**. Al terminar, la llamada deja en la línea de tiempo su duración, su resultado y la nota de la agente. Tres cosas más suelen venir en el paquete:

- **Grabación** (*call recording*): el audio se guarda en la central de Contacto Uno; el CRM guarda **un enlace**, no el archivo, porque el audio pesa mucho y tiene sus propias reglas de retención.
- **Transcripción** (*transcription*): un servicio convierte el audio en texto, para buscar y para resumir.
- **Nota automática**: un resumen de tres líneas que la agente revisa y corrige, en lugar de escribirlo desde cero.

*Diagrama: **Una llamada con CTI.** Cinco participantes: el cliente, la central, el CRM, la agente Lucía y el servicio de transcripción. Uno: el cliente llama a la línea. Dos: la central pasa el número al CRM. Tres: el CRM reconoce el celular, ficha de Carmen Díaz, y la abre en la pantalla de Lucía. Cuatro: la central conecta la llamada y la graba; la grabación queda en la central. Cinco: Lucía escribe la nota y el resultado en el CRM. Seis: la central avisa el fin de la llamada con la duración y un enlace a la grabación. Siete: la transcripción devuelve un resumen al CRM. El audio nunca se copia al CRM.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-diagrama-3))

Un detalle que no se ve en el diagrama: la grabación de una llamada es un dato personal con reglas propias (avisar al cliente, limitar quién la escucha, borrarla a los meses). Eso es del [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html), y es otra razón para que el CRM guarde la referencia y no el audio.

## Chatbots y agentes de IA: qué resuelven solos y cuándo pasan a una persona

El **chatbot** (*chatbot*) de la web o de WhatsApp atiende primero. Un **agente de IA** (*AI agent*; la **IA** es la *inteligencia artificial*, programas que aprenden de ejemplos) es la versión con un **modelo de lenguaje** (*language model*, un programa entrenado con mucho texto para entender y escribir frases): entiende frases libres, consulta la **base de conocimiento** (*knowledge base*, los artículos de ayuda de la empresa) y puede ejecutar unas pocas acciones. Para el CRM las dos cosas son lo mismo: **un participante más que deja huella**.

Lo que resuelven solos suele ser lo repetitivo: la fecha de la próxima factura, el estado de una orden, cómo reiniciar la ONT. Lo que no resuelven lo pasan a una persona, y ese **traspaso** (*handoff*) es donde se gana o se pierde al cliente:

- El asistente tiene un **umbral de confianza** (*confidence threshold*, el mínimo de seguridad con que debe haber entendido para contestar solo): si no está seguro de haber entendido, o si el cliente pide hablar con alguien, o si el tema es sensible (un reclamo, una baja), pasa.
- Al pasar **crea un caso en el CRM con el resumen de la conversación**, así la agente continúa sin pedirle a la clienta que repita.
- El asistente solo puede **leer** la cuenta y **crear** el caso. No cambia el plan, no da de baja, no promete reembolsos: esas acciones son de personas.
- Todo queda en la línea de tiempo: qué resolvió solo, qué pasó y por qué.

*Diagrama: **El traspaso del bot.** Cinco participantes: la clienta, el asistente de IA, el CRM, la base de conocimiento y la agente. Uno: la clienta escribe que no tiene internet. Dos y tres: el asistente la busca por celular en el CRM (solo lee) y recibe su cuenta y su plan. Cuatro y cinco: consulta un artículo y le propone reiniciar la ONT. Seis: la clienta responde que sigue igual. Siete: el asistente crea un caso en el CRM con el resumen. Ocho: el caso llega a la cola con el resumen. Nueve: la agente continúa la conversación. Una nota recuerda que el asistente solo puede leer la cuenta y crear el caso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-diagrama-4))

> **Laboratorio interactivo: El traspaso del bot**
>
> Conversa con el asistente de Fibra Ejemplo, elige cuánta seguridad exige antes de resolver solo y mira cuándo pasa la conversación a una persona, con qué resumen y qué queda en la línea de tiempo del CRM.
>
> Es el caso CS-20465 del miércoles 21 de octubre de 2026: Carmen escribe a las 07:31 y el asistente contesta al instante; si el caso pasa a una persona, Lucía toma la primera respuesta a las 07:48 (las horas de `casos.csv`). Las frases del asistente son de ejemplo. Cada mensaje tiene una «confianza» fija con la que el asistente cree haber entendido lo que se pide; los valores son de ejemplo. El asistente contesta solo si la confianza llega al mínimo que elijas y el tema es de los que puede resolver; un reclamo por baja, una petición de hablar con alguien o un tema que ya intentó sin éxito pasan siempre a una persona. El asistente solo lee la cuenta y crea el caso: no cambia nada más.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-lab-1

El mercado lo llama de varias maneras (asistentes virtuales, copilotos, autoservicio con IA), pero el punto de diseño es el mismo: **el bot no debe ser una puerta que se cierra**. Un cliente que pide una persona y recibe otra vuelta del menú se va con una mala nota, aunque el bot haya resuelto el 90 % de lo demás.

## Redes sociales: mensajes directos, comentarios y menciones

Las redes sociales entran como interacciones por tres puertas: el **mensaje directo** (*direct message*) que alguien manda a la página de la empresa, el **comentario** en una publicación o un anuncio, y la **mención** en una publicación ajena. A esta última se la llama **escucha social** (*social listening*): ver qué se dice de la marca aunque nadie la haya escrito a la empresa.

Los tres llegan por las **API** (*Application Programming Interface*, interfaces por las que un programa le pide cosas a otro) de las plataformas (Meta para Facebook e Instagram, X, LinkedIn), con un permiso de la empresa sobre su página, y tienen tres reglas prácticas:

- **No todo es de un cliente.** Un comentario puede venir de alguien sin cuenta en Fibra Ejemplo. El CRM lo guarda como interacción de una persona **identificada solo por su usuario de la red**, hasta que se sepa quién es.
- **Lo público se contesta distinto.** Un comentario lo lee todo el barrio: se responde con cuidado y se pasa a un canal privado para los datos.
- **No se inventa una identidad.** Que alguien comente con el mismo nombre que un cliente no basta para unirlo con su ficha.

Las plataformas cambian sus API y sus condiciones, así que lo que hoy se puede leer de un perfil mañana puede no estar permitido: esa parte se verifica siempre en la documentación de cada una.

## Visitas a la web y uso de la app: del anónimo al conocido

La web de Fibra Ejemplo ve a mucha gente que nunca llena un formulario. La web le asigna a cada visitante un identificador anónimo, y el navegador lo guarda en una **cookie** (*cookie*, un archivito de texto que el sitio deja en el navegador), por ejemplo `v-840d3aef`. Mientras no sepamos quién es, sus visitas cuelgan de esa cookie y no de una persona.

Ese anónimo **se vuelve conocido** cuando un evento trae a la vez dos identificadores: la cookie y un correo, o la cookie y un celular. A partir de ahí, todo lo que colgaba de la cookie se pasa a la ficha de la persona. A ese paso se lo llama **unir identidades** (*identity resolution*).

El caso de Clara Vargas, vecina de Los Robles, lo muestra. El 14 de octubre de 2026, la cookie `v-840d3aef` visita `/acacias` a las 19:34 (`V-003094`) y `/planes` a las 19:36 (`V-003095`); además, Clara habla dos veces con el asistente de WhatsApp, que la conoce por su celular y no por la cookie (esos dos mensajes son de ejemplo: los datos del proyecto no los traen). A las 19:42 deja en `/cobertura` el formulario de la lista de espera (`V-003096`, evento `Lead`) con su correo, su celular y la cookie. Hasta las 19:41 son dos «personas» anónimas; a las 19:42 son una.

*Diagrama: **Del anónimo al conocido.** Tres carriles para una misma persona: una cookie de la web, un celular de WhatsApp y un correo. Antes del formulario, dos visitas a la web (`/acacias` a las 19:34 y `/planes` a las 19:36) cuelgan de la cookie y dos mensajes del asistente (de ejemplo) cuelgan del celular. A las 19:42 el formulario trae los tres identificadores juntos y los une. Después todo cuelga de un solo contacto, Clara Vargas, `C-000944`, de Los Robles. Una nota aclara las condiciones: el permiso de seguimiento, y que desde otro navegador la cookie vieja sigue anónima.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-diagrama-5))

> **Laboratorio interactivo: Del anónimo al conocido**
>
> Haz que la persona consulte la cobertura, hable con el bot y deje su correo. Prueba con y sin permiso de seguimiento, y desde otro navegador, y mira qué visitas pasan a su ficha.
>
> Clara Vargas vive en Los Robles (contacto C-000944, lista de espera). Cada paso es un hecho del 14 de octubre de 2026: dos visitas anónimas de la cookie y, a las 19:42, el formulario con los tres identificadores (las tres filas V-003094 a V-003096 de `visitas.csv`), más dos mensajes al asistente de WhatsApp que son de ejemplo: los datos no los traen. Los puntos grises discontinuos son hechos que todavía no pertenecen a nadie; los verdes, hechos ya colgados de Clara. Sin permiso, el CRM no guarda la cookie ni sus visitas.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-lab-2

Esta unión tiene dos límites que conviene entender, porque son los que arruinan la historia en la práctica. El primero es el **permiso**: seguir a una persona entre visitas exige su consentimiento ([capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html)); sin él, no se debe guardar la cookie. El segundo es el **dispositivo**: la cookie es del navegador, no de la persona. Quien entra desde el celular y luego desde el computador tiene dos cookies y, hasta que se una, dos historias. Las campañas y la medición de la web, con las **UTM** (*Urchin Tracking Module*, etiquetas que se agregan a un enlace para saber de qué campaña viene una visita) y el **píxel** (*pixel*, un código de seguimiento que la página carga para avisar a una plataforma de publicidad lo que hizo el visitante), siguen en los capítulos [15](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html) y [16](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html).

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio.* El corazón de la unión es una decisión corta: con qué identificador se busca a la persona, en qué orden, y qué se hace con el evento que no se puede colgar de nadie todavía.

```
# cap08/colgar_eventos.py (resumido)
if evento.get("correo"):                       # el identificador más fiable primero
    contacto = buscar(correo=evento["correo"])
if not contacto and evento.get("celular"):
    contacto = buscar(celular=evento["celular"])
if not contacto and evento.get("visitante") in cookie_a_contacto:
    contacto = cookie_a_contacto[evento["visitante"]]
if not contacto:                               # nadie todavía: espera, no se descarta
    en_espera[evento["visitante"]].append(evento)
```

*Diagrama: **Cómo el servicio cuelga cada evento de una persona.** Un diagrama de flujo con tres decisiones, en el orden del código. Llega un evento. Primera decisión: ¿trae un correo que el CRM conoce? Si sí, se cuelga del contacto por el correo, el identificador más fiable. Si no, segunda decisión: ¿trae un celular conocido? Si sí, se cuelga por el celular. Si no, tercera: ¿su cookie ya está unida a un contacto? Si sí, se cuelga por la cookie. Si no, el evento queda en espera bajo su cookie y no se descarta; cuando después llegue esa cookie junto con un correo o un celular conocido, se unen y se sueltan los eventos que esperaban.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-diagrama-6))

### Práctica (en la terminal): Colgar eventos de la persona correcta

Vas a ejecutar un pequeño servicio que recibe, en un día de Ana Torres (cuenta `48052`), siete eventos de tres canales, y a mirar de quién cuelga cada uno. Necesitas el proyecto `crm-ejemplo` con su entorno virtual (el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y el `README.md` explican la instalación) y la base cargada con `python -m crm.cargar`. En una terminal levanta el CRM y en otra corre el servicio, con el entorno virtual activado y dentro de `crm-ejemplo`:

```
python -m crm.api
python -m cap08.colgar_eventos
python -m cap08.colgar_eventos --usuario nicolas
```

1. En la primera corrida, mira qué identificador usó el servicio para cada evento. Los dos primeros son visitas de una cookie que nadie conoce, y quedan **en espera**.
2. Busca la fila `e-04`: el formulario trae la cookie **y** el correo. En ese momento aparecen otras dos filas, `cookie unida después`, que son las dos visitas que esperaban.
3. Busca `e-03` repetido: el servicio lo ignora porque ya lo registró. Mira también `e-06` y `e-07`: el primero trae un correo que no existe en el CRM, y el segundo es otra cookie anónima.
4. En la segunda corrida, con el usuario `nicolas`, el CRM responde 403.

**Qué observar:** el identificador que hace falta para colgar cada evento de la persona correcta. Un correo o un celular que el CRM conoce basta (el CRM los normaliza antes de comparar: la mayúscula y el espacio de `Ana.Torres@Ejemplo.com ` no importan). Una cookie sola no alcanza: espera. Y el rol `integracion` de `nicolas` puede leer pero no escribir actividades (`El rol «integracion» no tiene el permiso «actividades:escribir»`): el servicio que cuelga eventos necesita su propio permiso, y por eso se lo da una persona, no se asume. Al final, el programa imprime la línea de tiempo de la cuenta; las actividades guardan la hora del hecho dentro del resumen (`[19:41] ...`) porque la API de este proyecto sella la hora de registro y no la del hecho: en un CRM real el evento lleva su propia hora.

## Una sola historia: ordenar, filtrar y resumir miles de eventos

Con todos los canales colgados, la ficha de un cliente con dos años de historia tiene cientos de filas. Nadie las lee. La línea de tiempo tiene que ordenar, filtrar y resumir, y lo hace con cuatro herramientas que se repiten en todos los CRM:

- **Orden:** del más nuevo al más antiguo, por la hora del hecho (no la de registro), para que una llamada anotada tarde ocupe su lugar real.
- **Filtros:** por canal (solo WhatsApp), por tipo (solo casos), por persona del hogar, por rango de fechas.
- **Agrupación:** quince visitas seguidas a la web son **una** fila: «15 visitas a /planes entre las 19:31 y las 19:40».
- **Resumen:** una línea arriba que cuenta la historia (el asistente resumió el chat; una nota automática resumió la llamada), con el detalle un clic más abajo.

> **Laboratorio interactivo: Arma la línea de tiempo**
>
> Llegan eventos de seis canales sobre Carmen. Activa y desactiva fuentes, agrupa las visitas y pide el resumen, y mira qué historia ve el agente en la ficha.
>
> Los hechos son los del recorrido de Carmen, con las horas y los ids de `datos/actividades.csv`, `visitas.csv`, `casos.csv` y `ordenes.csv`. Dos hechos que los datos no traen van marcados «ejemplo»: la respuesta del asistente y el correo de bienvenida. Los puntajes dicen «sin calcular» porque los calcula la bodega de datos (capítulos 11, 18 y 19), no la línea de tiempo. En el CRM real, Carmen tiene tres fichas hasta que se unen (capítulos 2 y 3); aquí ya están unidas.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-lab-3

*En la práctica:* el puntaje de interés y el segmento del cliente, que se calculan en la bodega, también aparecen en la ficha (a la izquierda, en el laboratorio) pero no en la línea de tiempo: son una conclusión, no un hecho. Los hechos van en la línea; las conclusiones, al lado.

## Qué se guarda en el CRM y qué en la bodega de datos

Si el CRM guarda cada clic, cada apertura de correo y cada grabación, se vuelve lento y caro. La regla es simple: **lo que una persona lee en diez segundos para decidir va al CRM; lo que una consulta recorre para medir va a la bodega de datos** (*data warehouse*).

*Diagrama: **CRM o bodega.** Dos columnas. El CRM guarda lo que una persona lee para decidir: llamadas, notas y citas con su resultado, el resumen de cada conversación, casos y estados del pedido, la referencia a la grabación y al chat completo, y el puntaje y el segmento. La bodega guarda lo que una consulta recorre: cada visita y cada clic, cada apertura de correo, la conversación completa y la transcripción, las grabaciones y toda la historia para entrenar y medir. Una flecha lleva una copia del CRM a la bodega y otra devuelve los puntajes calculados. Una franja final dice: el CRM guarda la referencia y la bodega el detalle.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/08-linea-de-tiempo.html#08-diagrama-7))

El CRM entrega a la bodega una copia de lo que sabe y la bodega le devuelve conclusiones (el puntaje de riesgo, el segmento). Cómo se construye esa bodega, con qué herramientas y con qué cuidados, está a fondo en el curso de «Ingeniería de datos»; aquí basta la regla de reparto y su motivo: el CRM tiene que abrir una ficha en un segundo.

> **Un caso real.** Un operador de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía en el CRM tres versiones de la misma clienta, cada una con un pedazo de la historia: la de la visita a la tienda, la de la llamada y la de la web. Cuando la clienta llamó por una falla, la agente solo vio un «contacto suelto» sin servicio y le pidió datos que ya había dado dos veces. Al unir las tres fichas por el correo y el celular, y colgar las interacciones de la ficha única, los clientes dejaron de repetir su historia y la agente pudo ver la falla anterior antes de contestar. El cambio no fue de herramienta: fue decidir qué identificador manda.

> **En la práctica.** Todos los CRM del mercado tienen esta pieza con distintos nombres. En Odoo se llama *chatter* (el hilo que acompaña a cada ficha); en Salesforce, Dynamics 365 y HubSpot, *timeline* o *activity feed*; en Twenty, la línea de tiempo de la persona. Los conectores de correo y calendario, la telefonía integrada (Twilio, Aircall, Genesys y otras) y las plataformas de datos de clientes (*Customer Data Platform*, CDP) hacen de pegamento con los canales. **En otra empresa:** una empresa de paneles solares junta las llamadas, las visitas técnicas y las cotizaciones de un cliente; una aseguradora, las inspecciones y los reclamos; una de muebles, la visita a la sala de exposición y el seguimiento de la entrega. Se aplica la misma regla: una historia por cliente.

Lo que te llevas: **si una interacción no está en la línea de tiempo, para la empresa no ocurrió.**

### Pruébate

- **¿En qué se diferencia una actividad de un evento y por qué importa para la ficha?**
  Respuesta: La actividad es una fila del CRM con un origen (una persona que la escribe, o un sistema que la crea, como un cambio de etapa); el evento es la señal cruda de una máquina (un clic, una visita) y va a la tabla `visitas`. Importa porque, sin filtrar ni agrupar, los clics tapan las actividades en la ficha.
- **En una llamada con CTI, ¿qué guarda el CRM y qué se queda en la central?**
  Respuesta: El CRM guarda la duración, el resultado, la nota y un enlace a la grabación; el audio se queda en la central.
- **Un visitante anónimo mira la cobertura tres veces y luego deja su correo en un formulario. ¿Qué pasa con las tres visitas?**
  Respuesta: Cuelgan de la cookie hasta que un evento trae la cookie junto con el correo; entonces pasan a la ficha de la persona.
- **¿Por qué una cookie sola no basta para unir dos historias?**
  Respuesta: Porque la cookie es del navegador y no de la persona: el mismo cliente tiene otra en su celular y otra en el computador, y hasta que un evento una dos identificadores, son dos historias.
- **¿Qué le pasa al bot cuando el cliente pide hablar con una persona o el bot no está seguro?**
  Respuesta: Pasa la conversación a una persona, crea un caso con el resumen y deja todo en la línea de tiempo, para que la agente no le pida repetir lo que ya contó.
- **¿Una grabación de llamada de dos horas debe guardarse en el CRM?**
  Respuesta: No: se guarda un enlace y el audio se queda en la central o en la bodega, por tamaño y por sus propias reglas de retención y de acceso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una plataforma de datos de clientes (*Customer Data Platform*) y en qué se diferencia de un CRM?
   Pista: busca «CDP vs CRM».
2. ¿Qué diferencia hay entre unir identidades por una regla exacta (*deterministic*) y por probabilidad (*probabilistic*), y qué error es peor, unir a dos personas distintas o dejar a una partida en dos?
   Pista: busca «deterministic vs probabilistic identity matching».
3. ¿Cómo sincroniza un CRM el correo y el calendario de un vendedor y qué permisos pide a Microsoft 365 o a Google?
   Pista: busca «Microsoft Graph API mail sync» y «Gmail API OAuth scopes».
4. ¿Cómo se calculan la tasa de contención y la tasa de traspaso de un chatbot, y por qué subir la primera no siempre es bueno?
   Pista: busca «chatbot containment rate handoff rate».
5. ¿Qué cambió con la eliminación gradual de las cookies de terceros y por qué importa unir identidades con datos propios?
   Pista: busca «first-party data third-party cookies deprecation».

### Para saber más

- [«De prospecto a cobro», curso Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/13-de-prospecto-a-cobro.html) · lectura
- [«Cómo funciona un call center»](https://aaramirez.github.io/call-center/) · lectura
- [Graph API de Microsoft para correo y calendario (inglés)](https://learn.microsoft.com/en-us/graph/outlook-mail-concept-overview) · referencia
- [Documentación de la plataforma de WhatsApp Business (inglés)](https://developers.facebook.com/docs/whatsapp/cloud-api) · referencia
- [Qué es una plataforma de datos de clientes, explicación de la industria (inglés)](https://en.wikipedia.org/wiki/Customer_data_platform) · lectura
