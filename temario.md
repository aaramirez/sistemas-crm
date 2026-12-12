---
titulo: "Tabla de contenido"
curso: "CRM: el sistema que conoce a cada cliente"
url: https://aaramirez.github.io/sistemas-crm/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 21 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/temario.html.

## Parte 1 · El mapa

Qué problema resuelve un CRM, con qué piezas de datos lo resuelve y cómo se conecta con los demás sistemas de la empresa.

### 01. Qué es un CRM y de qué está hecho

De la libreta del tendero al software en la nube, y los seis objetos que tiene cualquier CRM: cuentas, contactos, prospectos, oportunidades, actividades y casos.

- La libreta del tendero: conocer a cada cliente cuando son diez y cuando son diez mil
- Las tres caras del CRM: vender, hacer marketing y atender; operativo, analítico y colaborativo
- Historia y mercado: del Rolodex a Siebel y a la nube; Salesforce, HubSpot, Dynamics 365 y Zoho como ejemplos; Odoo, SuiteCRM y Twenty de código abierto
- Lo que no es un CRM: el pedido, la factura y el inventario viven en «ERP: el sistema que lleva la empresa»; la red, en el OSS
- Cuenta y contacto: la organización y las personas que hablan por ella; el hogar y la empresa
- Prospecto, oportunidad, actividad y caso: el interés, el negocio, lo que se hizo y lo que hay que resolver
- Campos personalizados, objetos propios y el costo de crear demasiados (cómo se diseñan las tablas está en «Bases de datos»)
- Fibra Ejemplo: un proveedor que vende con hojas de cálculo y pierde clientes entre correos y mensajes

**Laboratorios**

- Un día en Fibra Ejemplo sin CRM: sigue a una vecina de Las Acacias que pregunta tres veces por tres canales y habla con tres personas, mira qué se pierde en cada paso y repite el día con un CRM
- Arma el modelo: arrastra cuentas, contactos, oportunidades y casos, únelos con relaciones de uno a muchos y mira qué preguntas del negocio se vuelven posibles

**Prácticas**

- Levanta Odoo Community con Docker, activa el módulo CRM y lee su modelo con la API externa (`xmlrpc.client` de Python): `crm.lead`, `res.partner` y `mail.activity`. Qué observar: que prospecto y oportunidad son el mismo registro con un tipo distinto

**Lo que te llevas:** Un CRM es la memoria de la relación con cada cliente, hecha de seis objetos y sus relaciones; el dinero, las cosas y la red viven en otros sistemas.

### 02. La vista 360: integrar sistemas y cuidar la calidad de los datos

Quién es dueño de cada dato, cómo se conecta el CRM con el ERP, la facturación y la red, y cómo se llega a una sola ficha sin duplicados.

- La vista 360: qué se muestra y de qué sistema viene cada pedazo
- Un dueño por dato: el cliente comercial en el CRM, el producto, el precio y el saldo en el ERP y la facturación, la red en el OSS
- Tres maneras de conectarse: API, *webhooks* y eventos (REST, colas e idempotencia a fondo en «Backend y APIs»)
- Sincronizar en dos sentidos: identificadores externos, conflictos y reintentos que no duplican
- Cómo nacen los duplicados, y normalizar antes de comparar: nombres, teléfonos, correos y direcciones
- Coincidencia exacta y difusa, y fusionar: qué registro sobrevive y qué campo gana
- MDM de clientes: el registro maestro (*golden record*) cuando varios sistemas tienen al mismo cliente
- Plataformas de integración del mercado (iPaaS) como ejemplos, y cuándo escribir el conector

**Laboratorios**

- ¿De dónde viene cada dato?: abre la ficha 360 de un cliente de Fibra Ejemplo, haz clic en cada pedazo y mira qué sistema lo es dueño y cada cuánto se copia
- Rompe la sincronización: duplica un *webhook*, apaga el ERP un rato y edita el mismo cliente en los dos lados, con y sin identificador externo
- Caza duplicados: mueve el umbral de parecido sobre doscientos contactos y mira los aciertos, los que se escapan y las fusiones equivocadas

**Prácticas**

- Configura un *webhook* de Twenty (o un disparador de Odoo) que avise a un servicio en Python cuando cambie un contacto; después agrupa posibles duplicados con `rapidfuzz`. Qué observar: qué datos trae el aviso y cuánto cambia la deduplicación al normalizar antes

**Lo que te llevas:** Cada dato tiene un solo dueño; los demás sistemas guardan copias con el identificador del dueño, y la calidad se defiende en la entrada.

## Parte 2 · Vender

Del primer clic a la venta ganada: captar, puntuar y nutrir prospectos, saber si se le puede vender a cada dirección, juntar la demanda donde no hay red y pronosticar.

### 03. Gestión de prospectos: captar, puntuar, rutear y nutrir

Cómo entra un interesado desde cualquier canal sin duplicarse, cómo se le pone puntaje, a quién le toca, por qué cinco minutos importan y cómo se cuida al que todavía no está listo.

- La analogía de la pesca: echar la red, separar lo que sirve y devolver lo demás; captura desde formularios web, formularios nativos de redes, WhatsApp, chat, llamadas, ferias y referidos, siempre con fuente y campaña de origen
- Enriquecimiento: completar la dirección, la zona, el tipo de vivienda o los datos de la empresa con fuentes externas
- Deduplicación al entrar: buscar antes de crear, unir al prospecto con el cliente que ya existe y convertir en cuenta, contacto y oportunidad sin duplicar
- Puntaje (*lead scoring*) por perfil (quién es) y por comportamiento (qué hace), con caducidad; BANT y otros marcos para calificar
- Ruteo: por turnos (*round robin*), por territorio, por producto, por carga y por puntaje
- Velocidad de respuesta (*speed-to-lead*): por qué un prospecto que espera una hora ya se enfrió
- MQL, SQL y el SLA entre marketing y ventas: plazo para tomarlo, para contactarlo y para devolverlo con motivo
- Nutrición (*lead nurturing*) y reciclaje: contenidos y recordatorios para el que todavía no decide, y el descartado que vuelve en vez de perderse

**Laboratorios**

- La puerta de entrada: llegan prospectos de la web, de una red social, de WhatsApp y de una feria; mira cuáles se crean, cuáles se unen a una ficha existente y cuáles llegan sin fuente
- Arma el puntaje: asigna puntos por perfil (zona con cobertura, casa o edificio) y por comportamiento (visitó precios, abrió el correo, preguntó por 500 Mbps), con caducidad, y mira cómo se reordena la lista de prospectos de Las Acacias
- Reparte y acuerda: elige la regla de ruteo, el umbral de MQL y el plazo del SLA para cuarenta interesados de un fin de semana, y mira cuánto esperan, cuántos acepta ventas y cuántos vuelven a la nutrición

**Prácticas**

- Crea prospectos en Odoo desde Python buscando antes por teléfono y correo para no duplicar, activa la puntuación predictiva y la asignación automática por zona, y mide el tiempo real de primera respuesta. Qué observar: qué variables usa Odoo para la probabilidad y dónde se pierde el tiempo entre la entrada y el primer contacto

**Lo que te llevas:** Un prospecto entra una sola vez, con fuente, puntaje, dueño y reloj; marketing y ventas firman el mismo acuerdo.

### 04. Factibilidad y disponibilidad: ¿se lo puedo vender?

La dirección normalizada y en el mapa, la consulta a la red por API, los equipos en bodega y la cita de instalación, antes de prometer nada.

- La analogía del restaurante: antes de tomar el pedido, saber si hay mesa, si hay ingredientes y si la cocina está abierta
- La dirección como dato: normalizar, geocodificar y elegir de una lista en vez de escribir a mano
- El mapa de cobertura: zonas con red, en construcción y sin red
- La consulta al inventario de red por API: ¿llega la fibra?, ¿hay puerto libre en la caja (NAP)? (la reserva y la asignación del puerto están en «OSS», capítulo «Factibilidad, reserva y asignación de recursos»)
- Disponibilidad de equipos en el ERP y de citas en la agenda de campo
- Qué ve el vendedor y qué ve el cliente en la web: el mismo servicio con distinto detalle
- Cuando la respuesta es «no» o «todavía no»: no perder al prospecto, guardarlo con su motivo y su zona
- En cualquier empresa: hay stock, hay técnico, llegamos a esa ciudad

**Laboratorios**

- ¿Llega la fibra?: escribe una dirección de Las Acacias, elige entre las sugerencias y mira la respuesta de cobertura, de puerto en la caja, de equipos y de citas, paso por paso
- La misma consulta, dos pantallas: mira qué ve el vendedor y qué ve el cliente en la web cuando la respuesta es sí, no y todavía no

**Prácticas**

- Geocodifica direcciones con `geopy` y Nominatim (OpenStreetMap), cruza los puntos con polígonos de cobertura con `shapely` y consulta un servicio de inventario simulado en FastAPI. Qué observar: cuántas direcciones mal escritas caen fuera del mapa

**Lo que te llevas:** No se promete lo que no se puede entregar: la factibilidad se consulta antes de cotizar, y un «no» también se guarda.

### 05. Demanda sin cobertura y nuevos despliegues

La lista de espera, el mapa de calor de interesados sin servicio, la preventa por zona y la campaña que sale sola cuando llega la red.

- La analogía de la fila antes de abrir la tienda: quien llega temprano se anota
- La lista de espera: el prospecto sin cobertura con su dirección, su plan de interés y su permiso para avisarle
- El mapa de calor: dónde se juntan los interesados que no se pueden atender
- Preventa por zona: el umbral de interesados que justifica construir y el compromiso de quien se anota
- Del CRM a la decisión de desplegar: la demanda junto al costo de construir (la planificación de la red está en «OSS»)
- La zona se habilita: la campaña automática, el orden de atención y la agenda de instalaciones
- Medir la preventa: cuántos anotados se convierten en clientes cuando llega la red

**Laboratorios**

- El mapa de calor: anota interesados de los barrios vecinos a Las Acacias, cambia el radio de agrupación y mira qué manzanas pasan el umbral de preventa
- Llega la red: habilita una zona y mira la campaña que se dispara, a quién le escribe primero, por qué canal y cuántas citas pide en la primera semana

**Prácticas**

- Con una lista de prospectos sin cobertura, agrupa los puntos con DBSCAN de `scikit-learn` y dibuja el mapa de calor con `folium`. Qué observar: cómo cambian las zonas candidatas con el radio y el mínimo de interesados

**Lo que te llevas:** Un «todavía no» es demanda: guardada con dirección y permiso, decide dónde crecer y se convierte en venta el día que llega la red.

### 06. Oportunidades, embudo y pronóstico de ventas

Etapas con criterio, cotización y motivos de pérdida, el embudo como proceso que se mide y cuánto se va a vender este trimestre.

- La analogía del embudo: entran muchos, salen pocos, y lo que importa es dónde se quedan
- Etapas con criterios de salida, monto, fecha de cierre y cotización desde la oportunidad
- Ganada o perdida: los motivos de pérdida como dato para aprender
- Las cuatro palancas: cuántas oportunidades, tasa de cierre, monto y duración (velocidad del embudo)
- La analogía del parte meteorológico: pronóstico ponderado y por categorías (*commit*, *best case*)
- Cuotas, cobertura del embudo y sesgos: el optimismo, la fecha que se corre y el fin de mes
- Pronosticar con historia: tasas de cierre reales por etapa y antigüedad (la regresión a fondo está en «Aprendizaje automático»)
- Las empresas: ventas a edificios y negocios con varias personas que deciden

**Laboratorios**

- El kanban de Fibra Ejemplo: arrastra oportunidades entre etapas, gana y pierde algunas con su motivo, y mira la conversión por etapa
- Tres pronósticos para el mismo embudo: ponderado, por categorías y con historia; corre fechas y compara contra lo que de verdad se cerró

**Prácticas**

- Exporta el embudo de Odoo a Python con `pandas`, calcula la conversión y la duración de cada etapa y la probabilidad real de cierre frente a la configurada. Qué observar: qué etapas están infladas

**Lo que te llevas:** Una etapa sin criterio de salida es una opinión; el pronóstico se corrige con la historia, no con más optimismo.

## Parte 3 · Entregar y atender

La venta ganada se sigue hasta que el servicio funciona, y desde ahí cada interacción y cada reclamo quedan en una sola historia.

### 07. De la venta a la activación: seguir el pedido desde el CRM

El pedido ganado que el CRM entrega y cuyo estado sigue por el ERP, el OSS y la cuadrilla, hasta el aviso por WhatsApp de que el servicio funciona.

- La analogía del paquete con número de seguimiento: quien vendió no lo reparte, pero sabe dónde está
- La entrega: el pedido ganado sale del CRM y ahí termina su trabajo (el pedido y la factura están en «ERP: el sistema que lleva la empresa»; el pedido comercial de un operador, en «BSS»)
- El recorrido: pedido en el ERP, orden de servicio, reserva y activación en el OSS, visita e instalación de la cuadrilla (el detalle está en «OSS», capítulos «La orden de servicio» y «Activación»)
- La vuelta del estado al CRM: hitos, eventos y quién los publica
- Avisar al cliente: confirmación, cita, técnico en camino y servicio activo por WhatsApp, SMS o correo
- Orquestación desde el lado del CRM: esperar, reintentar y no avisar dos veces
- Errores y órdenes atascadas: el tablero de pedidos detenidos y quién los rescata
- Cancelaciones y cambios a mitad de camino, y qué ve el vendedor

**Laboratorios**

- Sigue el pedido: gana la venta de un plan de 500 Mbps con televisión en Las Acacias y mira cada evento que vuelve al CRM y cada aviso que recibe la clienta
- El pedido atascado: falla la reserva del puerto, la cita se cancela o el equipo no está en bodega; mira dónde se detiene, qué ve el vendedor y qué mensaje recibe el cliente con y sin orquestación

**Prácticas**

- Escribe en Python un consumidor de eventos de estado (pedido creado, orden en curso, instalación hecha, servicio activo) que actualice la oportunidad en Twenty u Odoo y mande un aviso simulado por WhatsApp. Qué observar: qué pasa si un evento llega dos veces o fuera de orden

**Lo que te llevas:** El CRM no ejecuta la entrega, pero sabe en qué paso está cada pedido y se lo cuenta al cliente antes de que pregunte.

### 08. La línea de tiempo del cliente: cada interacción en el CRM

Correos, llamadas, chats, conversaciones con bots y agentes de IA, mensajes en redes sociales y visitas a la web, ordenados en una sola historia.

- La analogía del expediente médico: un paciente, una historia, aunque lo atiendan en cinco consultorios
- Actividad y evento: lo que hace una persona y lo que registra una máquina
- Correo y calendario sincronizados, y llamadas con telefonía integrada (CTI): grabación, transcripción y nota automática
- Chatbots y agentes de IA en la web y en WhatsApp: qué resuelven solos, cómo registran la conversación y cuándo pasan a una persona
- Redes sociales: mensajes directos, comentarios y menciones que llegan como interacciones (escucha social)
- Visitas a la web y uso de la app: el visitante anónimo que se vuelve conocido cuando deja su correo (unir identidades)
- Una sola historia: ordenar, filtrar y resumir miles de eventos sin ahogar al vendedor
- Qué se guarda en el CRM y qué en la bodega de datos (a fondo en «Ingeniería de datos»)

**Laboratorios**

- Arma la línea de tiempo: llegan eventos de seis canales sobre un cliente de Fibra Ejemplo; activa y desactiva fuentes y mira qué historia ve el agente
- Del anónimo al conocido: una persona consulta la cobertura tres veces, habla con el bot de WhatsApp y deja su correo; mira cómo se unen las identidades y qué visitas pasan a su ficha
- El traspaso del bot: conversa con el asistente de IA de Fibra Ejemplo y mira cuándo pasa la conversación a un agente, con qué resumen y qué queda en el CRM

**Prácticas**

- Escribe en Python un pequeño servicio que reciba eventos (visita, correo, mensaje de WhatsApp simulado) y los registre como actividades en Twenty o en el *chatter* de Odoo por su API. Qué observar: qué identificador hace falta para colgar cada evento de la persona correcta

**Lo que te llevas:** Si una interacción no está en la línea de tiempo, para la empresa no ocurrió.

### 09. Servicio al cliente: casos, colas, SLA y base de conocimiento

Cómo un reclamo se convierte en caso, llega a la persona correcta por cualquier canal y se resuelve antes de que venza el plazo.

- La analogía de la sala de emergencias: clasificar, poner en fila y atender por urgencia
- El caso: estados, prioridad, categoría y el contacto que lo abrió
- Colas y enrutamiento: por tema, por habilidad, por idioma y por carga
- SLA: el reloj de primera respuesta y de resolución, las pausas y el escalamiento
- Base de conocimiento y autoservicio: artículos que el bot y el cliente usan antes de abrir un caso
- Omnicanal: el mismo caso por correo, chat, WhatsApp, redes y teléfono (la operación del centro de contacto está en «Cómo funciona un call center»; la falla técnica, en «NMS»)
- Satisfacción: CSAT, NPS y el esfuerzo del cliente; cuando el caso necesita una visita, sigue en el capítulo siguiente

**Laboratorios**

- Enruta la cola: llegan treinta casos de Fibra Ejemplo (sin internet, Wi-Fi lento, factura, cambio de plan) con tres agentes; elige reglas de enrutamiento y mira cuántos SLA se vencen
- El reloj del SLA: pausa el caso esperando al cliente, cambia el horario hábil y mira cuándo vence y cuándo escala

**Prácticas**

- Instala un módulo de mesa de ayuda de código abierto (o los casos de SuiteCRM) y configura una política de SLA. Qué observar: cómo se calcula el vencimiento con el horario de atención

**Lo que te llevas:** Un caso tiene dueño, cola y reloj; el SLA se cumple con el enrutamiento, no con prisa.

### 10. Órdenes de campo, garantía y reincidencias

Lo que el CRM ve y hace cuando un caso necesita una visita, cómo sabe si está en garantía y cómo detecta al cliente al que la misma falla le vuelve a pasar.

- La analogía del taller mecánico: la recepción toma el reclamo, el taller hace el trabajo y la recepción le avisa al dueño del auto
- Del caso a la orden: reparación, reparación por garantía, instalación, traslado, cambio de equipo y retiro
- Quién es dueño de qué: la orden y el despacho viven en la fuerza de campo y el OSS (a fondo en «Gestión de servicio en campo: órdenes, técnicos y calidad»), el ticket técnico en el NMS (en «NMS»); el CRM guarda el caso y sigue el estado
- El estado en la línea de tiempo y el aviso: agendada, técnico en camino, cerrada o fallida, por WhatsApp o SMS
- La garantía: fecha de instalación, equipo y contrato; cómo el CRM decide si aplica y qué cambia en la orden y en el costo
- Reincidencias: el cliente que vuelve a tener la falla, la instalación con falla temprana y las llamadas repetidas; no es un sistema aparte sino un indicador calculado sobre el historial de casos, órdenes y llamadas
- Cómo se calcula: ventana de 7 o 30 días, misma causa o cualquier causa, y el corte por técnico, por zona y por equipo
- Qué hace el CRM con la reincidencia: alerta en la ficha, prioridad, escalamiento, compensación y entrada al puntaje de riesgo de abandono

**Laboratorios**

- ¿Está en garantía?: abre casos de clientes de Las Acacias con distintas fechas de instalación, equipos y contratos, y mira qué tipo de orden se crea, quién paga y qué ve el cliente
- La tasa de reincidencia: mueve la ventana (7, 15, 30 días) y el criterio (misma causa o cualquiera) y mira cómo cambia la tasa por técnico, por zona y por equipo, y qué clientes entran en riesgo de abandono

**Prácticas**

- Con un historial simulado de casos, órdenes y llamadas de Fibra Ejemplo, calcula en Python con `pandas` la reincidencia a 7 y a 30 días por técnico y por zona, y marca en el CRM a los clientes reincidentes por su API. Qué observar: cuánto cambia el ranking de técnicos según la ventana y el criterio

**Lo que te llevas:** La reincidencia no se compra: se calcula sobre la historia que el CRM ya tiene, y cada cliente reincidente es un aviso de abandono.

## Parte 4 · Llegar a cada cliente

Agrupar a los clientes con sentido, conocer cada canal y combinarlos en campañas para vender más a quien ya compró y recuperar a quien se fue, siempre con permiso.

### 11. Segmentación: agrupar a los clientes para tratarlos distinto

Segmentos geográficos, demográficos, por valor, por comportamiento, por ciclo de vida y de empresas, los que encuentra un algoritmo y cómo se usan en ventas, campañas y servicio.

- La analogía del sastre: no se corta un traje para cada persona, pero tampoco una sola talla para todos
- Geográfica: barrio, manzana, zona con red o sin red
- Demográfica y firmográfica: hogares por tamaño y tipo de vivienda; empresas por rubro, tamaño y número de sedes
- Por valor y por comportamiento: cuánto deja y cómo usa (el cálculo del valor está en «Conocer al cliente»)
- Por ciclo de vida: prospecto, nuevo, activo, en riesgo, dado de baja, recuperado
- Estáticos y dinámicos: la lista congelada y la consulta que se actualiza sola
- Segmentos que encuentra un algoritmo: agrupamiento (*clustering*) y cómo ponerle nombre a cada grupo (la técnica a fondo está en «Aprendizaje automático»)
- Usar los segmentos: territorios y metas en ventas, ofertas en campañas, prioridad y guion en servicio

**Laboratorios**

- Arma un segmento: combina filtros (zona, plan, antigüedad, visitó la página de televisión) sobre los clientes de Las Acacias y mira cuántos quedan y quiénes
- El ciclo de vida: avanza el reloj seis meses y mira cómo los clientes cambian de segmento solos
- Grupos que salen solos: mueve el número de grupos de un *k-means* sobre uso y gasto, y ponle nombre a cada uno

**Prácticas**

- Con datos simulados de clientes de Fibra Ejemplo, agrupa con `KMeans` de `scikit-learn`, describe cada grupo con `pandas` y guarda el segmento en un campo del CRM por su API. Qué observar: qué grupos tienen sentido para el negocio y cuáles son un artefacto del algoritmo

**Lo que te llevas:** Un segmento es una consulta guardada con un nombre y un uso; si nadie lo trata distinto, no es un segmento.

### 12. Los canales: web, redes sociales, correo, WhatsApp, SMS, push y teléfono

Cómo funciona cada canal, qué cuesta, qué reglas impone y cómo se conecta con el CRM.

- La analogía de las puertas de una casa: cada visita entra por una distinta y espera un trato distinto
- La web y la búsqueda: sitio, páginas de aterrizaje, formularios, chat y anuncios de búsqueda
- Redes sociales (Facebook e Instagram de Meta, TikTok, LinkedIn y X): orgánico y pagado, formularios nativos de prospectos que entran al CRM y audiencias armadas desde el CRM
- Correo electrónico: dominio propio, autenticación (SPF, DKIM y DMARC), rebotes y entregabilidad
- WhatsApp Business API: proveedores autorizados, plantillas aprobadas por categoría (marketing, utilidad, autenticación), la ventana de 24 horas, el permiso del cliente y el costo por conversación
- SMS, notificaciones *push* y mensajes dentro de la app: remitente, permisos del sistema operativo y tokens
- Llamadas y centro de contacto: salientes, marcadores automáticos y listas de exclusión (a fondo en «Cómo funciona un call center»)
- Comparar canales: costo por mensaje, alcance, tasa de respuesta e intrusión

**Laboratorios**

- La ventana de WhatsApp: conversa con un cliente simulado de Fibra Ejemplo, deja pasar las horas y mira cuándo puedes escribir texto libre, cuándo solo una plantilla aprobada y cuánto cuesta cada mensaje
- Del anuncio al CRM: un formulario de prospectos en una red social llena sus campos; mapéalos al CRM y mira qué llega, qué se pierde y cuánto tarda
- El mismo aviso por seis canales: compara costo, alcance y respuesta para mil clientes y mira cuál conviene para cada mensaje

**Prácticas**

- Con la cuenta de prueba de la WhatsApp Business Cloud API (o un simulador local), envía desde Python una plantilla y responde un mensaje dentro de la ventana de 24 horas, registrando ambos en el CRM. Qué observar: qué rechaza la API fuera de la ventana

**Lo que te llevas:** Cada canal tiene su permiso, su costo y su regla de tiempo; el CRM es el que recuerda cuál usa y prefiere cada cliente.

### 13. Campañas y recorridos: venta cruzada, venta de mejora y recuperación

Campañas para vender más a quien ya compró y para recuperar a quien se fue, y la orquestación entre canales.

- La analogía del cartero que conoce a cada vecino: el mensaje correcto, a la persona correcta, por la puerta correcta
- Venta cruzada y venta de mejora (*cross-selling* y *upselling*): televisión o telefonía para quien solo tiene internet, Wi-Fi en malla para la casa grande y el paso de 200 a 500 Mbps
- Recuperación: clientes dados de baja, morosos que se pueden reconectar y cotizaciones abandonadas (el cobro y el corte están en el ERP y en «BSS»; el CRM decide la oferta de regreso)
- Recorridos (*journeys*): disparadores, esperas, ramas y salidas
- Orquestación entre canales: preferencia de canal y el canal siguiente si no responde
- Frecuencia máxima y supresión: quien ya compró, quien tiene un caso abierto, quien está en mora
- Grupo de control y pruebas A/B: saber si la campaña vendió o solo coincidió
- Plataformas de automatización de marketing del mercado como ejemplos

**Laboratorios**

- Diseña un recorrido: combina correo, WhatsApp, SMS y llamada con esperas y condiciones, suelta cien clientes simulados de Las Acacias y mira por qué rama sale cada uno
- Frecuencia y supresión: activa las reglas y mira cuántos mensajes recibe cada cliente en un mes, a quién se excluye y cuántas bajas evitas
- La campaña de recuperación con grupo de control: cambia el tamaño del grupo y la oferta para los dados de baja, y mira cuánto recupera de verdad la campaña frente a lo que habría pasado sin ella

**Prácticas**

- Crea en Odoo (módulos Email Marketing y CRM) una campaña de venta cruzada de televisión para clientes con solo internet, con un grupo de control apartado desde Python. Qué observar: cómo se enlaza cada oportunidad con la campaña que la originó

**Lo que te llevas:** Una campaña es un segmento, una oferta, una secuencia de canales y un grupo de control; sin el grupo, no se sabe si vendió.

### 14. Consentimiento y privacidad: escribirle solo a quien quiere

Base legal, permiso por canal, doble confirmación, centro de preferencias, derecho al olvido y cuánto tiempo se guarda cada dato.

- La analogía de la puerta: tocar el timbre con permiso, no entrar por la ventana
- Para qué se usa cada dato y con qué base: consentimiento, contrato e interés legítimo
- Permiso por canal y por propósito: correo, WhatsApp, SMS, llamadas, cookies y audiencias publicitarias
- Registrar el consentimiento: cuándo, cómo, con qué texto, y doble confirmación (*double opt-in*)
- El centro de preferencias: qué temas, por qué canal y con qué frecuencia
- Derechos del titular: acceso, corrección, portabilidad y olvido, y cómo se cumplen en un CRM conectado
- Retención y minimización: borrar lo que ya no se necesita
- Las leyes de protección de datos (el RGPD y las de la región) a fondo están en «Protección de datos»

**Laboratorios**

- ¿Se le puede escribir?: para quince contactos con historiales distintos de consentimiento, elige canal y propósito y mira qué regla lo permite o lo impide
- Pide el olvido: un ex cliente de Fibra Ejemplo pide que lo borren; sigue el pedido por el CRM, las audiencias publicitarias y el ERP y mira qué se borra, qué se anonimiza y qué se conserva por ley

**Prácticas**

- Agrega a un formulario de prueba un consentimiento por canal con fecha, origen y versión del texto, y guárdalo como registro en Twenty u Odoo. Qué observar: que el consentimiento es un registro con historia, no una casilla

**Lo que te llevas:** El consentimiento es un dato con fecha, canal y propósito; sin él, el contacto no existe para el marketing.

## Parte 5 · Medir y conocer al cliente

De dónde viene cada cliente, qué lo hizo comprar, cuánto vale y qué va a hacer después; y cómo esos números disparan las campañas.

### 15. UTM y analítica web: de dónde viene cada visita

Cómo se arman los UTM, cómo llegan al CRM pegados al prospecto, y qué mide la analítica web con eventos y embudos.

- La analogía del remitente en el sobre: saber quién mandó cada carta antes de abrirla
- Anatomía de un UTM: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term` y `utm_content`
- Convenciones de nombres y el constructor de enlaces: minúsculas, vocabulario cerrado y nunca en enlaces internos
- Etiquetado automático frente a manual: los identificadores de clic (`gclid`, `fbclid`, `ttclid`) y los UTM
- Del enlace al prospecto: campos ocultos en el formulario, la cookie de la primera visita y el primer y el último toque guardados en el CRM
- Analítica web con Google Analytics 4: eventos, parámetros, conversiones clave y embudos (de la consulta de cobertura a la cita); Matomo y Plausible como alternativas de código abierto
- Unir la analítica con el CRM: identificador de cliente y de usuario, importar las ventas del CRM y exportar los eventos a la bodega

**Laboratorios**

- El constructor de UTM: arma enlaces para una campaña de Fibra Ejemplo, comete los errores típicos (mayúsculas, espacios, UTM en un enlace interno) y mira cómo se parte el reporte
- Del clic al prospecto: llega una visita con UTM, consulta la cobertura y llena el formulario; mira qué valores quedan en los campos ocultos y en la ficha del prospecto

**Prácticas**

- Monta una página de aterrizaje local con un formulario que lea los UTM de la URL y los envíe a Odoo o Twenty desde un pequeño servicio en Python. Qué observar: qué pasa con los UTM si la persona vuelve otro día sin ellos

**Lo que te llevas:** Un UTM bien armado viaja del anuncio al formulario y se queda en el prospecto; si no se guarda en la entrada, no se recupera nunca.

### 16. El píxel por dentro: cómo una plataforma sabe que compraste

Qué es un píxel, cómo dispara paso a paso, qué cookies e identificadores usa, las conversiones del lado del servidor y por qué cada vez ve menos.

- La analogía del timbre: cada vez que alguien entra a la tienda suena una campanita en la oficina de la plataforma
- Qué es: una imagen transparente de 1x1 o un script (el píxel de Meta, la etiqueta de Google, el de TikTok, el Insight Tag de LinkedIn) y el administrador de etiquetas
- Paso a paso: la página carga el script, ocurre el evento, sale la petición con parámetros y cookies, llega al servidor de la plataforma y se cruza con el usuario conectado
- Cookies de primera y de tercera parte, e identificadores: `_fbp`, `_fbc`, `_ga`, `fbclid` y `gclid`
- Eventos estándar y personalizados: `PageView`, `ViewContent`, `Lead`, `AddToCart` y `Purchase`, con valor y moneda; audiencias y remarketing
- Conversiones del lado del servidor (la Conversions API de Meta, el Measurement Protocol de GA4): datos con hash, el identificador de evento y la deduplicación; la venta ganada en el CRM que vuelve a la plataforma como conversión fuera de línea
- El píxel de apertura del correo y por qué ya no es confiable
- El fin de las cookies de terceros, la prevención de rastreo de los navegadores, los bloqueadores y el modo de consentimiento

**Laboratorios**

- El viaje de un clic: una vecina ve un anuncio de Fibra Ejemplo, hace clic (UTM y `fbclid`), aterriza, el píxel dispara `PageView`, consulta la cobertura y deja sus datos (`Lead`), y semanas después la instalación hecha vuelve por la API de conversiones; avanza paso a paso y mira cada petición, cada cookie y cada registro
- Navegador o servidor: dispara el mismo `Purchase` desde el píxel y desde el servidor, con y sin identificador de evento, y mira cuántas conversiones cuenta la plataforma
- Lo que el píxel ya no ve: activa un bloqueador, rechaza las cookies o usa un navegador con prevención de rastreo, y mira qué eventos se pierden y cuáles recupera el servidor

**Prácticas**

- Abre las herramientas de desarrollo del navegador en una página de prueba con la etiqueta de Google en modo depuración, mira la petición de cada evento, y envía el mismo evento desde Python con el Measurement Protocol de GA4. Qué observar: qué parámetros viajan y cuál permite deduplicar

**Lo que te llevas:** Un píxel es una petición que lleva un evento y una cookie a otro servidor; cuando el navegador la bloquea, la venta tiene que volver desde el servidor y desde el CRM.

### 17. Atribución e indicadores: qué vendió y cuánto costó

Quién se lleva el crédito de una venta, por qué cada plataforma dice que fue ella, y los indicadores de ventas, marketing y servicio que se definen una sola vez.

- La analogía del gol: el que remata, el que dio el pase y el que recuperó la pelota
- Modelos de atribución: primer toque, último toque, lineal, por decaimiento y basado en datos
- Por qué la suma de las plataformas da más que las ventas: cada una se adjudica la conversión
- Cerrar el ciclo: el ingreso real sale del CRM y del ERP, no de la plataforma de anuncios
- Incrementalidad: grupos de control geográficos y modelos de mezcla de medios en una línea
- Indicadores de marketing y ventas: costo por prospecto, costo de adquisición (CAC), retorno de la inversión publicitaria (ROAS), tasa de cierre y ciclo de venta
- Indicadores de entrega, servicio y cliente: tiempo de la venta a la activación, primera respuesta, SLA cumplidos, retención y abandono
- Definir el indicador una vez: fórmula, filtro, fecha de corte y dueño (la bodega de datos está en «Ingeniería de datos»)

**Laboratorios**

- ¿Quién se lleva el crédito?: diez recorridos reales de clientes de Fibra Ejemplo; cambia el modelo de atribución y mira cómo se reparten las ventas entre búsqueda, redes, correo y volanteo
- El ROAS de la plataforma frente al del CRM: compara lo que reporta cada plataforma con las instalaciones hechas de verdad y mira cuánto se cuenta dos veces
- Un indicador, tres números: calcula la tasa de cierre con tres definiciones y mira por qué cada gerente tiene una cifra diferente

**Prácticas**

- Con las oportunidades ganadas y sus interacciones exportadas a Python, implementa la atribución de primer toque, último toque y lineal, y calcula el CAC por canal. Qué observar: qué canal sube o baja según el modelo

**Lo que te llevas:** La atribución es un modelo, no un hecho; el dinero real se cuenta en el CRM y en el ERP.

### 18. Conocer al cliente: hábitos, RFM y valor de vida

Qué compra, cómo usa, cómo paga y cuánto vale cada cliente, resumido en puntajes que cualquiera entiende.

- La analogía del tendero que sabe qué lleva cada vecino y cuándo vuelve
- Hábitos de compra: qué contrató, qué agregó, cuándo cambió de plan
- Hábitos de uso: horas de mayor consumo, dispositivos conectados y calidad del Wi-Fi (los datos del equipo en casa están en «Gestión remota de equipos (ACS)»)
- Hábitos de pago: puntualidad, días de atraso y medio de pago, el dato que vuelve del ERP
- Capacidad de pago: ingreso estimado, burós de crédito y límites, con sus cuidados legales y éticos
- RFM: recencia, frecuencia y monto, cómo se calcula y los segmentos que salen (campeones, en riesgo, dormidos)
- El valor de vida del cliente (CLV): histórico y predictivo, y cuánto vale la pena gastar para conservarlo
- Dónde se calculan los puntajes: el CRM, la bodega o una plataforma de datos de clientes (CDP), como ejemplos

**Laboratorios**

- La cuadrícula RFM: cambia los cortes de recencia, frecuencia y monto sobre los clientes de Fibra Ejemplo y mira cómo se mueven los segmentos y quién cae en «en riesgo»
- Calculadora de valor de vida: mueve el margen mensual, la retención y las ventas adicionales y mira el CLV y el costo de adquisición máximo que se puede pagar
- El calendario de pagos: explora los hábitos de pago de cien clientes y marca a quién ofrecerle una mejora de plan y a quién no

**Prácticas**

- Con un archivo de facturas y pagos de clientes de Fibra Ejemplo, calcula en Python con `pandas` el RFM y un CLV simple de cada cliente y escribe los puntajes de vuelta en campos del CRM por su API. Qué observar: cuántos clientes concentran la mayor parte del valor

**Lo que te llevas:** Un puntaje resume la historia de un cliente en un número que el CRM puede usar para decidir.

### 19. Predecir y recomendar: abandono, mora, propensión y la siguiente mejor acción

Los modelos que anticipan qué hará cada cliente, cómo se elige la siguiente mejor oferta y cómo esos puntajes disparan las campañas; y la IA generativa dentro del CRM.

- La analogía del médico preventivo: actuar antes de que el síntoma aparezca
- Propensión a comprar: puntuar clientes para venta cruzada y de mejora (los modelos a fondo están en «Aprendizaje automático»)
- Riesgo de abandono (*churn*): señales como reincidencias, reclamos repetidos, Wi-Fi malo o fin de la permanencia, puntaje y ventana de acción
- Riesgo de mora: el puntaje de comportamiento de pago (el cobro es del ERP; el CRM ajusta la oferta y el canal)
- La siguiente mejor oferta o acción (*next best action*): elegibilidad, valor esperado y reglas del negocio que arbitran entre ofertas
- Del puntaje a la campaña: umbrales que disparan recorridos de venta cruzada, de mejora y de retención, medidos con grupo de control (*uplift*)
- IA generativa en el CRM: resúmenes de casos y llamadas, respuestas sugeridas y agentes que actualizan registros con permisos (construir productos con modelos de lenguaje está en «Aplicaciones con IA»)
- Riesgos: datos que el modelo no debería ver, sesgos, decisiones de crédito y explicaciones al cliente (a fondo en «IA responsable»)

**Laboratorios**

- El presupuesto de retención: mueve el umbral de riesgo de abandono y el costo de la oferta, y mira cuántos clientes se salvan, cuántos se habrían quedado igual y cuánto cuesta
- La siguiente mejor acción: para doce clientes de Fibra Ejemplo con puntajes de propensión, abandono y mora, ajusta las reglas de elegibilidad y el valor de cada oferta (televisión, Wi-Fi en malla, 500 Mbps, descuento de retención) y mira qué se le propone a cada uno y por qué canal
- El agente y los permisos: pide a un agente simulado que actualice oportunidades con distintos roles y mira qué hace, qué rechaza y qué deja registrado

**Prácticas**

- Entrena en Python con `scikit-learn` un modelo de riesgo de abandono sobre clientes históricos de Fibra Ejemplo, mide su curva ROC y escribe el puntaje en el CRM para que una campaña lo use. Qué observar: si alguna variable es un dato que no se conoce al momento de puntuar

**Lo que te llevas:** Un puntaje sirve cuando dispara una acción medible con grupo de control; si no cambia lo que hace la empresa, es un adorno.

## Parte 6 · Implantar y construir

Quién ve qué, cómo se llega a un CRM nuevo sin perder la historia y cómo se construye uno pequeño.

### 20. Permisos, implantación y migración

Quién ve y quién cambia cada registro, cómo se elige y se configura un CRM, y cómo se migran los datos en orden.

- La analogía del edificio con tarjetas: qué pisos abre cada tarjeta y qué puertas dentro de cada piso
- Permisos en tres niveles (objeto, registro y campo): propietario, jerarquía de roles, equipos, territorios y reglas de compartir (RBAC y ABAC en código están en «Backend y APIs»)
- Inicio de sesión único, doble factor, usuarios de integración y auditoría de cambios y exportaciones
- Comprar, alquilar en la nube, usar código abierto o construir
- Del proceso al sistema: configurar antes de programar y la deuda de las personalizaciones
- La migración: inventario de fuentes, mapeo de campos, limpieza y carga en orden de dependencias
- Pruebas, ensayo general y el corte, de una vez o por equipos
- La adopción y el gobierno: capacitación, menos campos obligatorios y quién aprueba un campo nuevo

**Laboratorios**

- ¿Qué ve cada uno?: configura roles para vendedor, gerente, marketing y soporte de Fibra Ejemplo y mira la misma lista de oportunidades desde cada usuario; encuentra la regla que deja exportar todos los clientes
- Ordena la carga: arrastra las tablas de la migración (usuarios, cuentas, contactos, oportunidades, actividades) y mira qué falla si cargas en otro orden

**Prácticas**

- Migra en Python una hoja de cálculo de Fibra Ejemplo a Odoo por su API con reglas de registro (`ir.rule`) para que cada vendedor vea solo su zona; guarda la tabla de equivalencias entre identificadores viejos y nuevos. Qué observar: que la API respeta las mismas reglas que la pantalla y que la tabla de equivalencias permite repetir la carga sin duplicar

**Lo que te llevas:** Privado por omisión y abierto por regla; una migración es un programa que se ensaya varias veces, no un archivo que se sube una vez.

### 21. Construir un CRM pequeño en Python

El proyecto integrador: el modelo de datos, la API, el embudo, la factibilidad, la línea de tiempo, los puntajes, los eventos del pedido y los permisos, en un servicio propio.

- Qué construir y qué no: el alcance de un CRM a la medida de Fibra Ejemplo
- El modelo en SQL: cuentas, contactos, oportunidades, actividades, casos y eventos
- La API con FastAPI: crear, buscar, mover de etapa y registrar interacciones (el diseño de APIs a fondo está en «Backend y APIs»)
- Reglas del negocio: puntaje del prospecto, criterios de etapa, pronóstico y reloj del SLA
- Consultar la factibilidad y anotar en la lista de espera
- La venta ganada como evento hacia el ERP, y los estados del pedido que vuelven
- Usuarios, roles, permisos por registro y una pantalla mínima con el kanban del embudo
- Pruebas, y cuándo conviene dejar de construir y adoptar un CRM existente

**Laboratorios**

- El recorrido completo: llega una visita con UTM, consulta la cobertura, se vuelve prospecto, se gana, se activa y abre un caso; mira cada petición a la API, cada fila en la base de datos y cada evento que sale
- Las reglas en vivo: edita la regla que impide pasar a «Propuesta» sin factibilidad confirmada y mira qué pruebas pasan de rojo a verde

**Prácticas**

- Construye el servicio con FastAPI y SQLite siguiendo el capítulo, con pruebas en `pytest`, y conéctalo a los servicios de factibilidad, eventos y *webhooks* de las prácticas anteriores. Qué observar: cuántas piezas de un CRM comercial aparecieron en un servicio pequeño

**Lo que te llevas:** Un CRM es un modelo de datos con reglas, permisos y eventos; entender eso permite elegir uno, configurarlo o construirlo.
