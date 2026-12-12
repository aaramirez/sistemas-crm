---
titulo: "Consentimiento y privacidad: escribirle solo a quien quiere"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 14 de 21"
url: https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Consentimiento y privacidad: escribirle solo a quien quiere

*Un CRM que sabe todo de cada cliente es útil y es peligroso al mismo tiempo. Este capítulo enseña a guardar el permiso como un dato con historia, a usarlo antes de cada envío y a cumplir un pedido de olvido sin dejar copias escondidas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html.

**El problema que resuelve en el CRM de Fibra Ejemplo:** el capítulo anterior armó recorridos que eligen canal y supresiones; todos dependen de una pregunta que el CRM tiene que contestar en milisegundos y sin dudar: «¿a esta persona se le puede escribir por este canal, para esto, hoy?». Este capítulo es esa respuesta: cómo se guarda, cómo se usa y cómo se retira. *En otra empresa es lo mismo con otros nombres: un banco que le pide permiso a su cliente para ofrecerle tarjetas, una clínica que le pide permiso para recordarle sus citas, una tienda en línea que le pide permiso para mandarle ofertas: el dato y el permiso son dos cosas distintas, y las dos se guardan.*

El lunes 7 de diciembre de 2026, a las 9:40, llega a atención al cliente un correo de Julio Rivero. Es un ex cliente: se dio de baja el 9 de junio, por el precio. Escribe: «Quiero que borren mis datos». Lucía lo lee, no sabe qué sistema toca primero y reenvía el correo a Mariana Lozano, la jefa de marketing. Mariana abre la ficha de Julio y se da cuenta de dos cosas. Una: el CRM tiene su nombre, correo y celular, 5 facturas, 3 casos, 20 actividades, una visita desde TikTok y el envío de una campaña de recuperación. Dos: no sabe, sin buscar, en cuántos lugares más está. El resto del capítulo es cómo se llega a ese lunes con las cosas bien guardadas, para que el pedido de Julio sea un procedimiento y no un susto.

> **Imagínalo así.** Tu casa tiene puerta. Un vecino puede tocar el timbre: si le abres, entra a la sala; si le dices «hoy no», se va y no vuelve mañana a insistir. El repartidor de agua tiene permiso para entrar al patio porque contrataste el servicio, pero eso no le da permiso de pasar a la cocina. Y si alguien entra por la ventana, el problema no es si traía algo bueno: entró sin permiso. El consentimiento es el timbre: lo toca la empresa, lo abre la persona, y vale para esa puerta, ese motivo y ese día. Si la persona cambia de idea, la puerta se cierra y se queda cerrada hasta que ella diga otra cosa.

## Para qué se usa cada dato, y con qué base

Cada vez que el CRM usa un dato personal, hay una razón. Las leyes de protección de datos la llaman **base legal** (*lawful basis*, *legal ground*) y piden que sea una de un número corto. El Reglamento General de Protección de Datos de la Unión Europea (RGPD, *GDPR*) lista seis en su artículo 6. Tres son las que importan en un CRM:

- **Consentimiento** (*consent*): la persona dijo que sí, de forma libre, específica, informada e inequívoca. Es la base de las ofertas por WhatsApp, correo y SMS (mensaje de texto corto), de las audiencias publicitarias y de las *cookies* (los archivitos con que una página recuerda al visitante) de analítica y publicidad. Se puede retirar cuando se quiera.
- **Contrato** (*contract*): el dato es necesario para cumplir lo que la persona contrató. La factura, la cita de instalación, el aviso de corte y el soporte de un caso se apoyan en el contrato, y no necesitan un permiso de marketing.
- **Interés legítimo** (*legitimate interest*): la empresa tiene una razón seria y la persona no pierde más de lo que la empresa gana, como la seguridad de la red o la prevención del fraude. Se sopesa caso por caso, y la persona puede oponerse.

*Diagrama: **Tres bases legales, tres usos.** De izquierda a derecha: el consentimiento (ofertas por WhatsApp, correo y SMS, audiencias y cookies), el contrato (factura, cita, aviso de corte, soporte) y el interés legítimo (seguridad y fraude), con lo que cada uno pide y cómo termina. Abajo, la advertencia que más se olvida: ser cliente no autoriza el marketing, que casi siempre pide su propio permiso por canal. Los detalles legales cambian de país en país; las leyes están en el curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html#14-diagrama-1))

La confusión típica es creer que, como Julio fue cliente, se le puede escribir. No. Su factura de febrero se apoyó en el contrato; la oferta de recuperación de octubre necesitaba su permiso, y por eso importa que el CRM guarde cuál tenía. Los principios que están detrás (para qué se recoge, cuánto se recoge, cuánto se guarda) los explica el capítulo [Los principios de la protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html) de ese curso; este capítulo los aplica a las tablas de un CRM.

## Permiso por canal y por propósito

Un permiso no es «sí» o «no» para toda la persona. Tiene dos ejes: el **canal** (WhatsApp, correo, SMS, llamada) y el **propósito** (marketing, servicio, publicidad en plataformas). Que Julio haya aceptado SMS no dice nada sobre el correo. Y que Bruno Maldonado tenga un correo en el CRM no lo anota para ofertas: en su ficha no hay ni una fila de marketing.

Para los canales hay una razón extra: cada uno tiene sus propias reglas. El correo masivo exige, para quien envía en volumen, enlace de baja con un clic y cuidar que casi nadie lo marque como *spam* (correo no deseado); Google lo pide a los remitentes grandes (guías del remitente de Gmail) y las plataformas de envío lo revisan. WhatsApp Business exige que la persona haya aceptado recibir mensajes de la empresa antes de que ésta le escriba, y bloquea o limita las cuentas que no lo cumplen. Las llamadas de ventas, en muchos países, tienen listas de números a los que no se puede llamar. Y las **audiencias publicitarias** (*custom audiences*, las listas de clientes que se suben a Meta, Google o TikTok para mostrar anuncios o excluir a quien ya compró) son un canal más, con su propio permiso: el capítulo [El píxel](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html) cuenta cómo se usan.

En el proyecto, el permiso es la tabla `consentimientos`, con siete columnas: el contacto, el canal, el propósito, el estado (`otorgado`, `pendiente` o `retirado`), la fecha, el origen (formulario web, tienda, llamada, doble confirmación, respuesta a un mensaje) y la versión del texto que la persona aceptó. Cada fila es un hecho, y la tabla solo agrega.

> **Laboratorio interactivo: ¿Se le puede escribir?**
>
> Quince contactos reales del proyecto, con historiales distintos de permisos, tal como están el lunes 7 de diciembre de 2026. Elige un contacto, un canal y un propósito, y mira si se le puede escribir y cuál es la fila del historial que lo decide. Prueba con Julio Rivero (WhatsApp retirado), con Héctor Salinas (correo confirmado a las 13:33), con Álvaro Zapata (un correo «pendiente» que nunca se confirmó) y con Bruno Maldonado, que no tiene ni una fila. Después enciende el cuadro de los quince y cuenta cuántos tienen WhatsApp, cuántos correo.
>
> Quince contactos reales del proyecto, tal como están el lunes 7 de diciembre de 2026, con su historial de permisos (cada fila es un hecho con fecha, canal, propósito, origen). El estado vigente es la última fila de cada canal y propósito. La regla del laboratorio: marketing necesita un «otorgado» vigente en ese canal (un «pendiente» de correo es una promesa sin confirmar y no cuenta); la publicidad en audiencias necesita su propio permiso; los avisos de servicio (una cita, un corte) se apoyan en el contrato y exigen una cuenta activa o suspendida, no un permiso de marketing.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html#14-lab-1

Dos hallazgos del laboratorio que se repiten en todo el CRM. **Un «pendiente» no es un permiso**: es una promesa sin confirmar. En el proyecto, 123 de los 866 contactos con alguna fila de correo siguen pendientes. **Sin registro tampoco es permiso**: 74 de los 1.199 contactos no tienen ni una fila, y para el marketing no existen. No se supone nada: o hay una fila `otorgado` vigente, o no se escribe.

Mientras tanto, lo que no es marketing (la cita de instalación, el aviso de corte, el cobro de una factura) se apoya en el contrato y no necesita el permiso de marketing. La línea entre las dos cosas es angosta: un mensaje de «tu factura vence» es de servicio; uno de «tu factura vence, y por cierto, sube a 500» ya es marketing y lleva el permiso. Cuando se mezclan, la parte de marketing manda.

## Registrar el consentimiento, y la doble confirmación

Un consentimiento que no se puede probar es un consentimiento que no existe: el RGPD pide que el responsable pueda demostrar que la persona consintió (artículo 7.1), y que retirarlo sea tan fácil como darlo (artículo 7.3). Para eso, cada fila guarda cuatro cosas, además del estado:

1. **Cuándo**: la fecha y la hora exactas.
2. **Por dónde**: el origen (el formulario web, la tienda, la llamada, el enlace de confirmación, la respuesta «BAJA»).
3. **Qué leyó**: la versión del texto (`v1.0`, `v1.1`, `v2.0`). Si el texto legal cambia, los permisos anteriores siguen siendo los del texto anterior.
4. **Con qué clic**: una casilla **no marcada de antemano**. Una casilla ya marcada no es una decisión de la persona.

La **doble confirmación** (*double opt-in*) agrega un paso: después del formulario, el CRM manda un correo con un enlace, y el permiso de correo no pasa a `otorgado` hasta que la persona hace clic. Evita registros con correos mal escritos, de otra persona o puestos por un robot, y deja una segunda prueba con fecha. Héctor Salinas lo vivió el 16 de enero de 2026, y la figura sigue lo que dejó en la base.

*Diagrama: **La doble confirmación de Héctor Salinas.** A la 1:12 llena el formulario y marca la casilla del correo y la del SMS: el CRM escribe dos filas, correo `pendiente` y SMS `otorgado`, y le manda un correo con un enlace. Durante doce horas el correo sigue pendiente y no se le puede escribir por ahí. A las 13:33 hace clic en el enlace y el CRM agrega una tercera fila, correo `otorgado`, con origen `doble_confirmacion`. La fila pendiente no se borra.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html#14-diagrama-2))

El historial **solo se agrega**: nunca se edita una fila para «corregirla». Cuando Julio respondió «BAJA» a un mensaje de WhatsApp el 9 de junio, el CRM no borró su permiso de enero; agregó una fila nueva, `retirado`. El estado **vigente** es la última fila de cada canal y propósito, y el historial completo es la prueba de lo que pasó. Con ese diseño se pueden responder dos preguntas distintas: «¿se le puede escribir hoy?» (la última fila) y «¿se le podía escribir el 20 de octubre?» (la última fila hasta ese día), que es la que pide un auditor.

*Diagrama: **Cinco filas, un estado vigente.** La línea de tiempo de Julio Rivero durante 2026: SMS otorgado el 1 de enero y nunca retirado; WhatsApp otorgado en tienda el 17 de enero y retirado el 9 de junio; correo pendiente a las 12:05 y otorgado a las 12:30 del 17 de enero. Abajo, el estado vigente al 6 de diciembre: correo y SMS otorgados, WhatsApp retirado y la llamada sin registro. El lunes 7, el pedido de olvido agrega dos filas `retirado` (correo y SMS; la de WhatsApp ya estaba retirada).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html#14-diagrama-3))

*Esta sección tiene código; si no programas, lee los resultados de las prácticas y sigue.*

### Práctica (en la terminal): Audita los envíos contra el historial de permisos

Con el proyecto `crm-ejemplo` vas a hacer lo que haría un auditor: para cada envío de las campañas del proyecto, ver si en el momento de enviarse había un permiso vigente para ese canal. Se instala como explica el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y el `README.md`; los comandos van desde la carpeta `crm-ejemplo`, con el entorno virtual activado y la base cargada con:

```
python -m crm.cargar
```

Esta práctica solo lee. Los tres comandos son:

```
python -m cap14.auditar
python -m cap14.auditar --campana robles-preventa-2026-10 --detalle
python -m cap14.auditar --contacto C-000108
```

La función que decide es una consulta: la última fila del historial hasta el momento del envío.

```
SELECT * FROM consentimientos
WHERE contacto_id = ? AND canal = ? AND proposito = 'marketing' AND fecha <= ?
ORDER BY fecha DESC, rowid DESC LIMIT 1
```

1. En la primera salida, compara las cuatro campañas: cuántos envíos tienen permiso y cuántos no.
2. En la de `robles-preventa-2026-10`, con `--detalle`, cuenta los envíos sin permiso y mira de qué tipo son: `retirado`, `pendiente` o `sin_registro`.
3. En la tercera, mira el historial de Julio: el `pendiente` del 17 de enero a las 12:05 sigue ahí aunque el correo hoy esté `otorgado`.

**Qué observar:** las tres campañas con grupo de control (televisión, recuperación y «Sube a 500») tienen todos sus envíos con permiso. La preventa de Los Robles tiene 25 de 124 envíos sin un permiso válido: 3 a quien ya había retirado WhatsApp, 16 a contactos sin registro (14 por WhatsApp y 2 por correo) y 6 por correo a quien nunca confirmó. La causa es la misma en los 25: la campaña tomó el celular o el correo de la lista y no preguntó por el estado vigente. Es el tipo de error que no se ve en ningún reporte de ventas y sí en una queja, un bloqueo de WhatsApp o una multa. Lo que hay que llevarse es la consulta, no el número: un envío se autoriza mirando la última fila del canal en ese momento, y no la existencia de un celular.

La otra mitad de la lección es la baja. Cuando alguien responde «BAJA», pulsa el enlace de «darse de baja» de un correo o se lo dice a un agente por teléfono, el CRM debe escribir `retirado` en el mismo minuto, y todo recorrido en marcha debe verificar el estado antes del siguiente paso, como lo hacen los del capítulo anterior. Una baja que llega a la plataforma de correo pero no al CRM significa que, a la semana, el WhatsApp sigue saliendo.

### Práctica (en la terminal): Confirma, y luego da de baja, a Clara Vargas

Esta práctica **escribe** en tu base: usa tu copia, y córrela una sola vez por carga (el script no es idempotente: una segunda corrida parte de las cinco filas de la primera y agrega otras dos; para volver al principio, recarga la base con el comando de abajo). Abre la **API** (*application programming interface*: la puerta por la que otros programas le piden cosas al CRM) en una segunda terminal, con el puerto 8100 por omisión:

```
python -m crm.api
```

Y corre desde la primera:

```
python -m cap14.doble_confirmacion
```

Para volver a los datos originales:

```
python -m crm.cargar
```

El script toma a Clara Vargas, que llenó el formulario el 14 de octubre y nunca confirmó el correo, y hace tres cosas por la API con el usuario `mariana`: lee su historial, registra la confirmación (`otorgado`, origen `doble_confirmacion`) y después una baja por el enlace del correo (`retirado`, origen `enlace_de_baja`).

1. Mira la primera salida: tres filas y el correo `pendiente`.
2. Mira la segunda: cuatro filas y el correo `otorgado`.
3. Mira la tercera: cinco filas y el correo `retirado`.
4. Corre la auditoría de Clara y compara con la salida del script:

```
python -m cap14.auditar --contacto C-000944
```

**Qué observar:** el número de filas solo sube. La fila `pendiente` del 14 de octubre sigue en las tres salidas y es la que prueba que el formulario fue anterior a la confirmación. Un consentimiento en el CRM es un registro con historia, no una casilla que se enciende y se apaga. Las fechas del registro son las del momento en que corres la práctica, porque la API pone la hora real.

## El centro de preferencias

Un «sí» o un «no» es una decisión muy gruesa. El **centro de preferencias** (*preference center*) es la página a la que lleva el enlace del correo y donde la persona decide en detalle: **qué temas** (ofertas, novedades de la red, avisos del barrio), **por qué canal** y **con qué frecuencia** (cada semana, cada mes, solo lo importante). Tiene tres ventajas. Baja las bajas totales, porque muchos prefieren menos mensajes antes que ninguno. Mejora los datos: el canal que la persona escoge es más fiable que el que supuso un vendedor. Y cada cambio se guarda como una fila más en el historial, con su origen.

El proyecto no trae un centro de preferencias; lo que sigue es un diseño posible. En el CRM serían dos tablas más: los **temas** (un código y un texto) y las **preferencias** de cada contacto (tema, canal, frecuencia máxima). El centro de preferencias escribe ahí y escribe en `consentimientos` cuando cambia un canal. El recorrido del capítulo anterior, antes de cada paso, mira los dos: el permiso del canal y la preferencia del tema. Y la frecuencia máxima de la persona gana sobre el tope de 30 días de la empresa, porque es más estricta.

## Derechos del titular

El **titular** (*data subject*) es la persona a la que pertenecen los datos. Sus derechos básicos son cuatro y aparecen, con otros nombres, en casi todas las leyes: **acceso** (saber qué datos se tienen), **corrección** (arreglar los que están mal), **portabilidad** (recibirlos en un formato que otro sistema pueda leer) y **supresión u olvido** (que se borren). Se suma el derecho a **oponerse al marketing directo**, que en el RGPD es absoluto: si la persona dice no, se acaba (artículo 21). El capítulo [Tus derechos sobre tus datos](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) los recorre desde el lado de la persona; aquí se miran desde el CRM.

Para la empresa, tres reglas prácticas. **Hay un plazo**: el RGPD pide responder en un mes, ampliable en casos complejos (artículo 12.3); las leyes de la región fijan otros. **Hay que verificar quién pide**: nadie debería recibir ni borrar los datos de otra persona por un correo. Y **el olvido no es absoluto**: la ley (artículo 17.3 del RGPD) permite conservar lo que se necesita para cumplir una obligación legal o defender un reclamo. Las facturas son el ejemplo.

Eso es justo lo que le pasa a Julio. Mariana verifica que quien escribió es el titular (responde desde el correo que figura en su ficha, y confirma el número de su última factura) y lanza el pedido. El proyecto tiene un *endpoint* (una dirección de la API a la que se le pide una acción) para eso, `POST /contactos/{id}/olvido`, y hay que saber qué hace y qué no:

*Diagrama: **Adónde llega el pedido de olvido.** Diez lugares donde puede estar Julio Rivero y cuatro destinos: se seudonimiza, es decir, se borran el nombre, el correo y el celular, pero el código y la dirección siguen ligados (el contacto, la cuenta, las actividades, las visitas y la bodega de datos, *data warehouse*: donde la empresa junta copias de sus sistemas para analizarlas), se borra (las plataformas de envío y las audiencias publicitarias), se conserva por una razón (el historial de permisos y las facturas, que viven en el ERP, *enterprise resource planning*: el sistema que factura y cobra) y vence solo (las copias de seguridad). Marcadas con una estrella, las dos cosas que hace el endpoint del proyecto: seudonimizar el contacto y agregar los permisos `retirado`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html#14-diagrama-4))

El endpoint borra el nombre (queda `(olvidado)`), el correo y el celular, junto con los campos normalizados, y agrega una fila `retirado`, con origen `derecho_al_olvido`, a cada canal y propósito de Julio que no estuviera ya retirado. Responde `{"anonimizado": "C-000108", "permisos_retirados": 2}`: a Julio le quedaban vigentes el correo y el SMS, porque el WhatsApp lo había retirado él en junio. La respuesta dice «anonimizado», pero en rigor es una **seudonimización parcial** (*pseudonymisation*): quitar el nombre no anonimiza, porque el código `C-000108`, la cuenta 48190 y la dirección `DIR-ACA-12-190` siguen ligados entre sí y permiten volver a la persona. La diferencia está en el capítulo [Anonimizar de verdad](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html) del curso de Protección de datos. El endpoint no hace nada más: no toca el nombre en la cuenta, ni las notas de las actividades, ni las visitas que apuntan al contacto, ni las facturas, ni lo que ya salió hacia la bodega de datos, las plataformas de envío o las audiencias. Contestarle a Julio «ya lo borramos» después de llamar solo al endpoint sería falso. El endpoint del proyecto es parcial a propósito: un CRM comercial haría más (la cuenta, las notas y las visitas están en el propio CRM), pero otros lugares (el ERP, la bodega, las plataformas, las copias de seguridad) quedan fuera de cualquier API de CRM, y eso le toca a la organización.

*Diagrama: **El pedido de olvido, paso a paso.** Se lee de arriba hacia abajo, con las flechas numeradas en orden. Cuatro participantes: Julio, Mariana, el CRM y los otros sistemas. ① Julio pide por correo que borren sus datos. ② Mariana verifica que es él. ③ Mariana llama al endpoint: el CRM borra nombre, correo y celular y retira dos permisos. ④ Mariana ordena los otros ocho lugares: cuenta, notas, visitas, bodega, envíos y audiencias se tratan; las facturas se conservan y las copias vencen solas. ⑤ Responde a Julio dentro del mes. ⑥ Guarda la constancia, sin los datos de Julio. A la derecha, las cuatro fases: verificar, ejecutar, responder y dejar constancia.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html#14-diagrama-5))

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

> **Laboratorio interactivo: Pide el olvido**
>
> Julio Rivero pide el olvido el lunes 7 de diciembre de 2026. Recorre los diez lugares donde puede estar, primero ejecutando solo lo que hace el endpoint del proyecto y después el procedimiento completo, y mira qué se borra, qué se seudonimiza, qué se conserva por ley y qué sigue identificándolo en cada paso. Termina leyendo qué respuesta honesta se le puede dar a Julio.
>
> Los diez lugares donde puede estar Julio en una empresa como Fibra Ejemplo. Los dos primeros son los que toca el endpoint `POST /contactos/C-000108/olvido` del proyecto; el resto se hace con procedimientos de la empresa, y los plazos de conservación de facturas y registros dependen de la ley de cada país: en el laboratorio son un ejemplo, no una asesoría legal. Mira qué sigue identificando a Julio cuando solo corre el endpoint.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html#14-lab-2

### Práctica (en la terminal): Pide el olvido de Julio, y mira qué quedó

Esta práctica **cambia** tu base y no se puede deshacer desde la API: el contacto queda como `(olvidado)` y no hay llamada para devolverle el nombre. Haz una copia antes (`crm.db` es un archivo) o usa una base cargada solo para esto; para volver al principio, recarga con `python -m crm.cargar`. Hay un orden: si quieres ver el historial de Julio con su nombre, corre primero la auditoría, porque después del olvido la salida cambia (el nombre sale como `(olvidado)` y el historial trae dos filas más):

```
python -m cap14.auditar --contacto C-000108
```

Abre la API en otra terminal, con el puerto 8100:

```
python -m crm.api
```

Desde la primera terminal, corre el primero, que solo mira, y luego el segundo, que llama al endpoint:

```
python -m cap14.olvido
python -m cap14.olvido --ejecutar
```

El script muestra el contacto, la cuenta, las cuatro filas de permisos más recientes y cuántas filas hay de cada tipo, antes y después de llamar a `POST /contactos/C-000108/olvido`. Después de la primera corrida de `--ejecutar`, corre `--ejecutar` una segunda vez.

1. Compara «antes» y «después» del contacto: el nombre, el correo y el celular.
2. Compara las filas de permisos: ¿qué origen tienen las nuevas?
3. Mira la línea de la cuenta: ¿cambió el nombre?
4. Mira los contadores: facturas, casos, órdenes, actividades, visitas.
5. Mira la respuesta de la API en las dos corridas de `--ejecutar`.

**Qué observar:** la primera corrida de `--ejecutar` responde `permisos_retirados: 2` y el contacto queda como `(olvidado)`, sin correo ni celular; los permisos pasan de 5 a 7 filas, con dos `retirado` nuevos (correo y SMS) de origen `derecho_al_olvido`: el de WhatsApp no se repite porque Julio ya lo había retirado. La segunda corrida responde `permisos_retirados: 0` y no agrega filas: repetir el pedido no cambia nada. Con un contacto que no existe, la API contesta 404. Pero la cuenta sigue llamándose Julio Rivero, y los contadores de facturas (5), casos (3), órdenes (3), actividades (20), visitas, toques y envíos no cambian. Dos cosas se aprenden. Una: un olvido completo es un procedimiento con varios dueños, y el CRM cubre una parte: la cuenta, las notas y las visitas están en el propio CRM y el proyecto no las toca a propósito, y el ERP, la bodega, las plataformas y las copias quedan fuera de él. Otra: parte de lo que queda es correcto (las facturas), y parte es una brecha que hay que cerrar (el nombre en la cuenta).

Cuando los diez lugares están atendidos, Mariana le responde a Julio antes del 7 de enero de 2027, y la respuesta honesta dice qué se hizo y qué no: «Borramos tu nombre, tu correo y tu celular de nuestros sistemas, retiramos todos tus permisos y te sacamos de nuestras listas de publicidad. Conservamos tus cinco facturas porque la ley nos obliga a guardarlas, sin ningún otro uso. Las copias de seguridad vencen solas, y si hubiera que restaurar una, aplicamos de nuevo tu pedido». Además guarda el registro del pedido: quién lo hizo, cuándo, qué se ejecutó, y sin los datos de Julio. Esa constancia es lo que se le muestra al regulador si Julio reclama.

## Retención y minimización

Los datos viejos son un riesgo sin beneficio. La **minimización** (*data minimization*) es pedir y guardar solo lo que se necesita; la **retención** (*retention*) es decidir cuánto tiempo se guarda cada cosa y qué pasa cuando se acaba. Cada dato en el CRM debería tener un plazo escrito. Un ejemplo de política para un operador como Fibra Ejemplo (con plazos que dependen de la ley de cada país):

- **Prospectos que no compraron**: se pueden guardar mientras haya interés vivo; pasado un año sin actividad, se borran sus datos personales o se anonimizan de verdad (quitar solo el nombre es seudonimizar, y no basta). En el proyecto, al 7 de diciembre de 2026, 19 oportunidades perdidas llevan más de 12 meses cerradas: esas serían las primeras.
- **Clientes dados de baja**: los datos de contacto se borran cuando acaba el tiempo para cobrar o reclamar; de la relación (qué plan tuvo, cuánto duró, por qué se fue) se conservan cifras agregadas para las estadísticas, no una fila por persona: una fila sin nombre, pero con barrio, plan y fechas, sigue siendo seudonimizada.
- **Facturas y registros contables**: el tiempo que exija la ley, y sin otros usos.
- **Permisos y bajas**: mientras exista el riesgo de reclamo. Son la prueba de que se respetó una baja, y se guardan aunque lo demás se anonimice.
- **Visitas y eventos de la web**: periodos cortos (meses), y después, solo agregados.

Una política de retención se cumple con un trabajo programado que corre cada noche, cuenta lo que borró y deja el registro; un documento en un cajón no cumple nada. Y la primera regla de minimización se aplica en el formulario: si no se va a usar el dato, no se pide.

El caso es que las leyes cambian y se parecen sin ser iguales. Este capítulo se queda en el CRM; las leyes del mundo y de la región (el RGPD, las leyes de la región, cuándo aplican y con qué multas) están en el capítulo [Las leyes en el mundo y en la región](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html), el diseño de sistemas que respetan la privacidad desde el principio en [Privacidad desde el diseño](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html), el tema de anonimizar de verdad (porque quitar el nombre no siempre basta) en [Anonimizar de verdad](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html) y qué hacer cuando los datos se escapan en [Cuando los datos se escapan](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html). El permiso de las cookies y del píxel, que también es un consentimiento, vuelve en el capítulo [El píxel](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html), y quién puede ver el dato dentro del CRM, en [Permisos, implantación y migración](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html).

> **Un caso real.** Un operador de fibra hasta la casa (FTTH, *fiber to the home*) de la región armó una campaña de preventa con la lista de interesados de un evento en el barrio. Marketing tomó los celulares de la lista y mandó el mensaje por WhatsApp. Pocas horas después, varios destinatarios respondieron que nunca habían pedido nada y la plataforma de mensajería limitó el número de la empresa. El problema no era la oferta sino la lista: venían de un evento, donde una persona deja su celular para un sorteo, no para recibir marketing. Después de eso, el operador puso un paso obligatorio antes de cada envío: preguntar al CRM por el estado vigente del canal, con una sola respuesta posible, sí o no.

> **En la práctica.** Antes de cada campaña, Mariana revisa cuatro líneas: de dónde salió cada contacto y con qué origen está su permiso; si cada canal usado tiene una fila `otorgado` vigente (no `pendiente`, no vacío); si el enlace de baja y el «BAJA» de WhatsApp escriben en el CRM, y no solo en la plataforma de envíos; y quién ejecuta, con qué plazo y con qué constancia, un pedido de olvido. Si alguna respuesta es «no sé», la campaña espera.

Lo que te llevas: **el consentimiento es un dato con fecha, canal y propósito; sin él, el contacto no existe para el marketing.**

### Pruébate

- **¿Por qué el correo de Héctor Salinas quedó «pendiente» doce horas, y qué se podía hacer con él en ese tiempo?**
  Respuesta: Porque el permiso de correo solo pasa a otorgado cuando la persona hace clic en el enlace de confirmación (doble confirmación). Mientras tanto no se le puede mandar marketing por correo, aunque sí por SMS si ese permiso ya estaba otorgado.
- **Julio aceptó SMS en enero y retiró WhatsApp en junio. ¿Se le puede escribir por SMS en diciembre?**
  Respuesta: Sí, si no pidió olvido: el estado vigente de cada canal es la última fila de ese canal. Pero el 7 de diciembre pide el olvido, el CRM agrega una fila retirado a cada canal que seguía vigente, y desde entonces no.
- **¿Por qué el historial de consentimientos solo se agrega y nunca se corrige una fila?**
  Respuesta: Porque es la prueba de lo que pasó y cuándo; si se editara, se perdería. El estado vigente se calcula con la última fila, y «hace dos meses» con la última fila hasta esa fecha.
- **¿Qué base legal se usa para avisar a un cliente activo que técnicos visitarán su casa mañana, y por qué no necesita permiso de marketing?**
  Respuesta: El contrato: el aviso es necesario para prestar el servicio contratado, y no es una oferta.
- **Después de llamar a `POST /contactos/{id}/olvido`, ¿qué sigue identificando a la persona?**
  Respuesta: El nombre en la cuenta, las notas de actividades, las visitas ligadas al contacto, lo que ya salió a la bodega de datos, las plataformas de envío y las audiencias; y las facturas, que se conservan por ley. El endpoint solo seudonimiza el contacto (borra nombre, correo y celular) y retira los permisos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue el caso Planet49 y qué cambió en la manera de pedir el consentimiento en la Unión Europea?
   Pista: busca «Planet49 Tribunal de Justicia casilla premarcada cookies».
2. ¿Cómo se mantiene una lista de supresión (*suppression list*) para que restaurar una copia de seguridad o recargar la bodega no reviva a quien pidió el olvido, y qué guarda esa lista?
   Pista: busca «GDPR erasure backups restore suppression list».
3. ¿Cómo se pide el consentimiento para las cookies de analítica y publicidad, y qué es un banner de consentimiento válido?
   Pista: busca «cookie consent banner requirements ePrivacy».
4. ¿Qué leyes de protección de datos tiene tu país y qué dicen sobre el marketing directo y las bajas?
   Pista: busca el nombre de tu país junto con «ley de protección de datos personales» y «marketing directo».
5. ¿Qué es el *soft opt-in* y en qué países se permite escribir a un cliente existente sin un permiso nuevo?
   Pista: busca «soft opt-in existing customers ePrivacy».

### Para saber más

- [RGPD, artículo 6: licitud del tratamiento (inglés)](https://gdpr-info.eu/art-6-gdpr/) · referencia
- [RGPD, artículo 7: condiciones para el consentimiento (inglés)](https://gdpr-info.eu/art-7-gdpr/) · referencia
- [RGPD, artículo 17: derecho de supresión (inglés)](https://gdpr-info.eu/art-17-gdpr/) · referencia
- [RGPD, artículo 21: derecho de oposición (inglés)](https://gdpr-info.eu/art-21-gdpr/) · referencia
- [Política de WhatsApp Business (inglés)](https://business.whatsapp.com/policy) · referencia
- [Guías para remitentes de Gmail (inglés)](https://support.google.com/a/answer/81126) · referencia
- [RFC 8058: baja con un clic en los correos (inglés)](https://www.rfc-editor.org/rfc/rfc8058) · referencia
- [Protección de datos: el curso completo](https://aaramirez.github.io/proteccion-de-datos/) · lectura
