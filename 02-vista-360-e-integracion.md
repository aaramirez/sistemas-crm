---
titulo: "La vista 360: integrar sistemas y cuidar la calidad de los datos"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 02 de 21"
url: https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La vista 360: integrar sistemas y cuidar la calidad de los datos

*Una sola ficha con todo lo que se sabe de un cliente no se compra: se arma conectando sistemas y cuidando que cada persona exista una sola vez. Este capítulo explica quién es dueño de cada dato, cómo se conectan los sistemas y cómo se evitan los duplicados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html.

En el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) vimos que Carmen terminó con tres fichas. Este capítulo resuelve ese problema del CRM de Fibra Ejemplo: cómo mostrar todo lo que se sabe de un cliente en una sola ficha, de dónde sale cada pedazo y cómo se evita que una misma persona exista tres veces.

## La vista 360: qué se muestra y de qué sistema viene cada pedazo

> **Imagínalo así.** El tablero de un auto junta en un solo lugar la velocidad, el combustible, la temperatura del motor y la presión de las llantas. Pero el conductor no mide nada: cada dato lo mide un sensor distinto, y el tablero solo los muestra. Si un sensor falla, el tablero miente con total seguridad. La vista 360 del cliente es ese tablero: lo que muestra viene de sensores (sistemas) distintos, y su calidad depende de ellos.

La **vista 360** (*360-degree customer view*) es la ficha del cliente que junta, en una pantalla, todo lo que la empresa sabe de él: quién es, qué contrató, cuánto debe, qué problemas tuvo, qué se habló y qué se le va a ofrecer. Se llama «360» porque pretende mostrar el cliente por todos lados, no solo por el lado de la venta.

Para que sirva, la ficha tiene una disposición que repetiremos en todos los laboratorios del curso: arriba, una cabecera con el nombre, el número de cuenta, el plan y el estado de ciclo de vida; a la izquierda, los datos y los puntajes; a la derecha, la línea de tiempo con todo lo que pasó.

Lo importante es que **la ficha es una vista, no un depósito**. De los pedazos de la ficha de Carmen, solo una parte nace en el CRM: sus datos de contacto, los casos, las notas y sus puntajes. El plan y el precio vienen del **ERP** (*Enterprise Resource Planning*, el sistema que lleva el pedido, la factura y el inventario) y la facturación; la dirección y el estado del servicio, del **OSS** (*Operations Support Systems*, los sistemas que manejan la red); la visita, de la fuerza de campo; las llamadas, del centro de contacto. Un agente que mira la pantalla ve todo junto, pero cada pedazo tiene un dueño distinto.

*Diagrama: **La ficha 360 de Carmen y sus fuentes.** En el centro, la ficha en el CRM con cinco bloques: contacto y permisos, plan precio y saldo, dirección y servicio, línea de tiempo y puntajes. A la izquierda, tres sistemas que le aportan: la web y los pedidos (el pedido PC-48213), el ERP y la facturación (plan, precio y saldo) y el OSS (dirección, estado del servicio y equipo de la casa). A la derecha, la fuerza de campo (instalación y reparación) y Contacto Uno (llamadas y chats). Las líneas continuas son copias que llegan por eventos; las punteadas, datos que se consultan en el momento y no se copian.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-diagrama-1))

Abre la ficha de Carmen y recórrela. Haz clic en cada dato y en cada renglón de la línea de tiempo, y mira qué sistema es el dueño y cada cuánto se copia.

> **Laboratorio interactivo: ¿De dónde viene cada dato?**
>
> La ficha 360 de Carmen Díaz (cuenta 48214), con la disposición que usan los demás laboratorios del curso: cabecera, datos y puntajes a la izquierda, línea de tiempo a la derecha. Haz clic en cualquier dato o renglón para ver su dueño, de qué sistema viene y cada cuánto se copia. Con los botones de colores filtras la ficha por sistema, y con «Mostrar el dueño de cada dato» pintas cada pedazo con el color de su sistema. Fíjate en cuántos pedazos son del CRM y cuántos no, y en cuáles el CRM ni siquiera guarda copia.
>
> Todo lo que se ve es de Carmen Díaz (cuenta 48214), con los datos del proyecto del curso. Los puntajes dicen «sin calcular» porque se calculan en capítulos posteriores.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-lab-1

## Un dueño por dato: el cliente comercial en el CRM, el producto, el precio y el saldo en el ERP y la facturación, la red en el OSS

La regla que ordena todo lo demás es corta: **cada dato tiene un solo dueño**, el sistema donde nace y donde se corrige. Los otros sistemas pueden guardar una **copia**, pero con el identificador del dueño y sin editarla. Cuando dos sistemas creen ser dueños del mismo dato, tarde o temprano dicen cosas distintas, y nadie sabe cuál es la verdad.

En Fibra Ejemplo el reparto es este:

| Dato | Dueño | Qué guardan los demás |
|---|---|---|
| Persona, contactos, fuente y campaña, etapa, casos, permisos y puntajes | **CRM** | Una copia del correo o del celular con el id del contacto (`C-000003`) |
| Plan, precio, descuentos, pedido, factura y saldo | **ERP y facturación** | El CRM guarda el número de pedido (`PC-48213`) y un resumen («al día», «en mora») |
| Dirección, cobertura, caja y puerto, equipo de la casa (**ONT**, *Optical Network Terminal*, el aparato que recibe la fibra) y activación | **OSS** | El CRM guarda el identificador de la dirección (`DIR-ACA-14-214`) y la consulta cuando hace falta |
| La visita: técnico, hora y cierre | **Fuerza de campo** | El CRM sigue el estado de la orden (`OT-61384`) |
| La llamada y su grabación | **Contacto Uno** | El CRM guarda el resumen y la referencia, no el audio |

El **cliente** se identifica en todos los sistemas con el mismo número de cuenta, el 48214 de Carmen; la dirección, con `DIR-ACA-14-214`; el pedido, con `PC-48213`. Esos identificadores son el pegamento de la integración: sin ellos, cada sistema tendría que adivinar de quién habla el otro. El curso [Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/02-fuente-de-verdad.html) dibuja el mismo principio para todo el operador, con el nombre de «fuente de verdad».

*Diagrama: **Quién es dueño de qué.** Una tabla con diez datos de Fibra Ejemplo en las filas y cinco sistemas en las columnas (CRM, ERP y facturación, OSS, fuerza de campo y Contacto Uno). Un círculo lleno marca al dueño; un círculo vacío, a quien guarda una copia o una referencia. Cada fila tiene exactamente un círculo lleno. Se lee por filas: «el plan y el precio son del ERP, y el CRM guarda una copia».* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-diagrama-2))

Esto vale en cualquier empresa. En una aseguradora, el CRM es dueño de quién es el cliente y qué se le ofreció; la póliza, la prima y los siniestros son de los sistemas de pólizas y de reclamos. En una escuela, el CRM sabe quién preguntó por el curso; las notas son del sistema académico.

## Tres maneras de conectarse: API, *webhooks* y eventos

Para que el CRM muestre el plan de Carmen sin ser su dueño, tiene que enterarse de lo que pasa en el ERP. Hay tres maneras, y las tres se usan en el mismo sistema:

1. **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): el CRM **pregunta** y el otro sistema responde. Es como llamar por teléfono a la panadería para saber si hay pan: la respuesta es de ese momento. Sirve para consultar cuando hace falta: «¿llega la fibra a esta dirección?». Si se pregunta todo el tiempo, «¿cambió algo?», se gasta mucho para saber casi siempre «no».
2. ***Webhook*** (gancho web): el otro sistema **avisa**. Cuando el pedido cambia de estado, el ERP hace una petición **HTTP** (*HyperText Transfer Protocol*, el idioma con el que hablan navegadores y APIs) a una dirección que el CRM le dio, con el dato del cambio. Es como el timbre de la puerta: no hay que estar mirando. El que recibe tiene que verificar que el aviso viene de quien dice (con una **firma**) y aguantar que el mismo aviso llegue dos veces.
3. **Evento en una cola** (*event*, *message queue*): el sistema que cambia **publica** un mensaje en una cola, y los que lo necesitan, el CRM, la bodega de datos, el servicio de WhatsApp, lo **leen a su ritmo**. Es como el buzón del edificio: cada vecino recoge su correo cuando puede. Es lo que conviene cuando muchos sistemas necesitan enterarse de lo mismo y ninguno debe frenar a los demás.

*Diagrama: **Tres maneras de conectar dos sistemas.** Tres paneles. En el primero, la API: el CRM pregunta «GET /pedidos/PC-48213» y el ERP responde el estado; cada pregunta vuelve a recibir la respuesta del momento. En el segundo, el webhook: el ERP hace «POST /eventos-pedido» al CRM con la firma en la cabecera `X-Firma`; el CRM responde 200 y, si no hay respuesta, el ERP reintenta. En el tercero, la cola: el ERP publica un evento y tres suscriptores (el CRM, la bodega de datos y el servicio de WhatsApp) lo leen cada uno a su ritmo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-diagrama-3))

En el proyecto del curso, la API del CRM firma los avisos de sus *webhooks* con **HMAC-SHA256** (*Hash-based Message Authentication Code*, código de autenticación de mensajes): una cuenta matemática que mezcla el cuerpo del aviso con un secreto que solo conocen el CRM y el receptor. Si alguien cambia una letra del cuerpo o no sabe el secreto, la firma no coincide. Cómo se diseñan las APIs, las colas, la firma y la idempotencia a fondo está en el curso [Backend y APIs](https://aaramirez.github.io/backend/).

*Esta sección tiene código; si no programas, lee el primer párrafo de la práctica y salta al laboratorio de la sección siguiente.*

### Práctica (en la terminal): Recibe los avisos del CRM en un servicio en Python

Vas a levantar un pequeño servicio que recibe los *webhooks* del CRM, verifica su firma y muestra qué datos traen. Twenty y Odoo tienen la misma función (Twenty en su configuración de API y *webhooks*, Odoo con acciones automatizadas que llaman a una dirección; mira sus documentaciones en `https://docs.twenty.com` y `https://www.odoo.com/documentation/18.0/`); aquí la haces con el CRM del proyecto, que no necesita Docker ni cuentas. Hace falta el proyecto instalado como se explicó en el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html). Abre **tres terminales** en la carpeta `crm-ejemplo`, cada una con el entorno virtual activado.

En la primera, levanta el CRM:

```
python -m crm.api
```

En la segunda, levanta el receptor (queda esperando avisos):

```
python -m cap02.receptor
```

En la tercera, registra el receptor como *webhook* y cambia un contacto:

```
python -m cap02.registrar
```

El receptor valida la firma con este código, que es el mismo cálculo con el que el CRM la fabrica:

```
def firma_valida(cuerpo: bytes, firma: str | None) -> bool:
    esperada = "sha256=" + hmac.new(SECRETO.encode(), cuerpo, hashlib.sha256).hexdigest()
    return bool(firma) and hmac.compare_digest(esperada, firma)
```

1. En la tercera terminal verás que el CRM aceptó el registro (201) y los dos cambios del contacto `C-000003` (Carmen).
2. En la segunda terminal aparece un aviso por cada cambio.
3. Cambia el valor de `SECRETO` en `cap02/receptor.py`, reinicia el receptor y vuelve a correr el paso 3: el receptor rechaza los avisos con «la firma no coincide».
4. Mira `crm/api.py`, en la función `avisar_webhooks`: el aviso sale después de responder, y si el receptor está caído, el CRM lo ignora.

Cada vez que repitas el registro (también en el paso 3), recarga la base con `python -m crm.cargar` y reinicia el receptor: cada corrida registra un *webhook* más, y el receptor descarta los avisos con un cuerpo idéntico a uno que ya vio (los marca «AVISO REPETIDO»).

El receptor imprime esto por cada aviso:

```
AVISO contacto.cambiado 165fdc7c91a7: C-000003 'Carmen Díaz' correo='carmen.diaz@ejemplo.com' celular='(09) 555-0199'
  campos que trae: canal_preferido, celular, celular_norm, contacto_id, correo, correo_norm, creado, cuenta_id, nombre, nombre_norm, rol, zona
```

**Qué observar:** que el aviso trae **el registro completo** y no solo el campo que cambió, así que el receptor no sabe qué cambió si no compara con lo que ya tenía. Que la huella del cuerpo es distinta en cada aviso porque el contenido cambia, y que ese cuerpo repetido sería el mismo aviso: por eso conviene identificar cada aviso, como se verá en la sección siguiente. Y que el receptor no confía en nadie: sin firma válida, no procesa nada.

## Sincronizar en dos sentidos: identificadores externos, conflictos y reintentos que no duplican

Los datos no viajan en un solo sentido. El CRM le manda al ERP la venta ganada; el ERP le devuelve los estados del pedido. Cada ida y vuelta tiene tres problemas clásicos:

- **Reintentos.** Si el CRM manda un pedido y la respuesta se pierde, no sabe si el ERP lo creó. Si reintenta a ciegas, puede crear dos pedidos. La solución es la **idempotencia** (*idempotency*): que repetir una petición dé el mismo resultado que hacerla una sola vez. El que llama manda una **clave** (por ejemplo, `op-10413-v1`, una por intención de crear «este» pedido), y el que recibe la recuerda: si llega otra petición con la misma clave, devuelve el pedido que ya había creado. Así lo hace un ERP real; el ERP simulado del proyecto no implementa esta clave, y la figura y el laboratorio muestran lo que haría uno de verdad.
- **Duplicados y desorden.** Los avisos se repiten y llegan fuera de orden. Cada evento lleva un **identificador** único (`evento_id`) para no aplicarlo dos veces y una **secuencia** (1 `pedido_creado`, 2 `orden_en_curso`, 3 `instalacion_hecha`, 4 `servicio_activo`) para descartar el que llega tarde con un estado ya superado.
- **Conflictos.** Si el correo de Carmen se edita a la vez en el CRM y en el ERP, cada sistema le manda su cambio al otro y los dos se pisan. La defensa es la regla del dueño: el correo es del CRM, y el ERP no lo edita.

Los **identificadores externos** (*external IDs*) hacen todo esto posible: la oportunidad `OP-10413` guarda el pedido `PC-48213`, y el pedido guarda `OP-10413`. Así cada sistema puede decir «de qué hablo» sin adivinar por el nombre. Sin ellos, el único camino es comparar textos, que es justo lo que falla en el resto del capítulo.

*Diagrama: **Sincronizar sin duplicar.** Secuencia entre el CRM y el ERP, de arriba abajo. ① El CRM manda el pedido de `OP-10413` con la clave `op-10413-v1`. ② El ERP crea `PC-48213`, pero la respuesta se pierde. ③ El CRM reintenta con la misma clave. ④ El ERP reconoce la clave y devuelve el pedido que ya existe, sin crear otro. ⑤ El CRM guarda `PC-48213` en la oportunidad. ⑥ El ERP publica el evento `E-1`, secuencia 2. ⑦ El CRM lo aplica. ⑧ El mismo evento llega otra vez: el CRM lo reconoce y no hace nada. A la derecha, dos recuadros resumen las dos defensas: la clave de idempotencia y el id con secuencia de cada evento, y una nota avisa de que el simulador del proyecto no implementa la clave.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-diagrama-4))

Ahora rompe la integración a propósito y mira cuáles defensas la sostienen.

> **Laboratorio interactivo: Rompe la sincronización**
>
> Ganas la venta de Carmen y el CRM se la manda al ERP. Marca qué sale mal (el ERP apagado, una respuesta perdida, un aviso duplicado o en desorden, una edición en los dos lados) y corre la simulación sin ninguna defensa: cuenta los pedidos, los avisos que recibe Carmen y el estado final. Después activa las defensas una por una (reintentos, identificadores externos con clave y secuencia, un dueño por dato) y mira cuál arregla cuál falla. Fíjate en que reintentar sin clave es peor que no reintentar.
>
> Es una simulación con reglas fijas, no un servidor: cada falla produce el mismo resultado cada vez. En el proyecto del curso, el ERP simulado tiene los interruptores `duplicar`, `desordenar` y `fallar_reserva`; la clave de idempotencia de aquí la simula este laboratorio como lo haría un ERP real, y el simulador del proyecto no la implementa. Las secuencias de los avisos son 2, 3 y 4, como en el texto (la 1 es «pedido creado»).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-lab-2

## Cómo nacen los duplicados, y normalizar antes de comparar

Los duplicados no son un descuido de nadie: son la consecuencia natural de tener muchas puertas de entrada. Carmen entró primero por un anuncio de Facebook (`C-000001`, «Carmen Diaz», sin tilde, correo con mayúscula); después llamó a Contacto Uno (`C-000002`, «Carmen Díaz R.», solo con celular); y por último contrató por la web (`C-000003`). Los tres registros son ella, y el sistema no lo vio. Los orígenes típicos de un duplicado son:

- **Varios canales** sin buscar antes de crear: el formulario, la llamada, la tienda y la web crean cada uno su ficha.
- **Variantes de escritura:** «Carmen Díaz», «CARMEN DIAZ», «Carmen Diaz R.»; `Carmen.Diaz@ejemplo.com` y `carmen.diaz@ejemplo.com`; `(09) 555-0199`, `0995550199` y `+593 9 555 0199`.
- **Datos incompletos:** una ficha con solo el correo y otra con solo el celular no tienen nada en común que compararse.
- **Importaciones y migraciones** que cargan una lista sin mirar lo que ya hay.

Antes de comparar, hay que **normalizar** (*normalize*): llevar cada dato a una forma canónica, para que dos escrituras de lo mismo se vean iguales. El proyecto del curso lo hace así, en `crm/normalizar.py`:

| Dato | Escrito en la ficha | Normalizado |
|---|---|---|
| Correo | ` Carmen.Diaz@Ejemplo.com ` | `carmen.diaz@ejemplo.com` (minúsculas, sin espacios) |
| Celular | `(09) 555-0199` o `+593 9 555 0199` | `095550199` (solo dígitos; el prefijo del país se cambia por el 0) |
| Nombre | `CARMEN DÍAZ R.` | `carmen diaz r` (sin tildes, sin puntos, minúsculas, un solo espacio) |
| Dirección | `Los Sauces, Mz. 14 C 214` | `los sauces manzana 14 casa 214` (abreviaturas expandidas) |

```
def celular(texto: str) -> str:
    digitos = re.sub(r"\D", "", texto or "")
    if digitos.startswith("593") and len(digitos) == 11:
        digitos = "0" + digitos[3:]
    return digitos
```

La normalización se guarda **al lado** del dato original (el CRM tiene `correo` y `correo_norm`): el original se muestra, el normalizado se compara. Normalizar con cuidado no cambia lo que la persona escribió; solo prepara la comparación. Y se hace **en la entrada**, antes de guardar: es mucho más barato evitar un duplicado que deshacerlo.

## Coincidencia exacta y difusa, y fusionar: qué registro sobrevive y qué campo gana

Con los datos normalizados, hay dos clases de comparación:

- **Coincidencia exacta** (*exact match*): dos fichas tienen el mismo correo normalizado, o el mismo celular normalizado. Es muy confiable, pero no perfecta: un celular compartido entre dos familiares da una coincidencia exacta entre personas distintas.
- **Coincidencia difusa** (*fuzzy match*): se mide cuánto se parecen dos textos, de 0 a 100. Sirve cuando no hay un dato exacto en común: «Carmen Díaz» y «Carmen Díaz R.» (92) son probablemente la misma persona; «Norma Ramos» y «Norma Ríos» (86: mismo nombre de pila, apellidos distintos) quedan en la zona gris. La biblioteca `rapidfuzz` calcula estos parecidos; el más usado para nombres es `token_sort_ratio`, que ordena las palabras antes de comparar, así que «Díaz Carmen» y «Carmen Díaz» valen 100.

El umbral es una decisión del negocio. Si es bajo, se unen personas distintas, y **una fusión equivocada es peor que un duplicado que se escapa**: mezcla dos historias, dos consentimientos y dos saldos. Si es alto, se escapan los duplicados. Por eso, en la práctica: lo exacto se puede fusionar casi solo; lo difuso se manda a una lista para que lo revise una persona.

**Fusionar** (*merge*) es elegir un **registro sobreviviente** y pasarle lo mejor de los otros. Hay que decidir, campo por campo, quién gana:

- el nombre y el correo, del registro verificado (el de la clienta con cuenta, o el que confirmó con doble confirmación);
- el celular, el más reciente;
- la fuente y la campaña, la **más antigua** para el primer toque, y la más reciente para el último;
- las actividades, los casos y los consentimientos de todas las fichas pasan al sobreviviente (nada se pierde), y los registros descartados quedan marcados como fusionados, con un enlace al que sobrevivió, para poder deshacer.

*Diagrama: **De tres fichas a una.** De izquierda a derecha, cuatro etapas. Primero, las tres fichas de Carmen: `C-000001` (Facebook, solo correo), `C-000002` (llamada, solo celular) y `C-000003` (web, correo y celular). Segundo, normalizar: correo en minúsculas, celular solo con dígitos, nombre sin tildes ni puntos. Tercero, comparar: el mismo correo normalizado une la 001 con la 003; el mismo celular, la 002 con la 003; el nombre difuso confirma el parecido. Cuarto, fusionar. Abajo, el registro maestro (*golden record*): nombre y correo del registro con cuenta, celular el más reciente, fuente de más antigua a más reciente (Facebook y después Google) y el historial de las tres fichas reasignado al sobreviviente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-diagrama-5))

Ahora ajusta tú el umbral sobre doscientos contactos del proyecto y mira qué se gana y qué se pierde.

> **Laboratorio interactivo: Caza duplicados**
>
> Doscientos contactos de Fibra Ejemplo, entre ellos las tres fichas de Carmen y otros veinte pares de duplicados sembrados. Mueve el umbral de parecido del nombre y mira los aciertos, los duplicados que se escapan y las fusiones equivocadas. Prueba primero sin normalizar y después normalizando. Desactiva «contar el mismo correo o celular» y mira qué pasa. Busca el umbral con el que no unas a nadie por error, y cuántos duplicados te cuesta.
>
> Los 200 contactos son del proyecto del curso: 43 pertenecen a los 22 pares de duplicados sembrados y 157 se eligieron al azar. Hay 23 pares verdaderos: los 22 sembrados y el par de las dos fichas sueltas de Carmen entre sí, que son la misma persona.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html#02-lab-3

*Esta sección tiene código; si no programas, lee los resultados de la práctica y sigue.*

### Práctica (en la terminal): Agrupa posibles duplicados con rapidfuzz, con y sin normalizar

Vas a buscar duplicados entre los 1.199 contactos del proyecto y a medir el resultado contra los 22 pares que el generador sembró a propósito. Con el CRM cargado (`python -m crm.cargar`) y el entorno virtual activado:

```
python -m cap02.duplicados
python -m cap02.duplicados --sin-normalizar
python -m cap02.duplicados --umbral 70
```

El programa compara todos los pares de contactos: correo normalizado igual, celular normalizado igual o nombre normalizado parecido (`rapidfuzz.fuzz.token_sort_ratio`) por encima del umbral. El corazón es esta comparación:

```
if ca and ca == cb:
    pares[(a, b)] = "correo"
elif ta and ta == tb:
    pares[(a, b)] = "celular"
elif fuzz.token_sort_ratio(na, nb) >= umbral:
    pares[(a, b)] = "nombre"
```

1. Con normalización y umbral 85, los 22 pares plantados se encuentran: 9 por correo, 9 por celular y 4 solo por el nombre (los que no comparten ni correo ni celular).
2. Con `--sin-normalizar` se encuentran solo 14 y se escapan 8.
3. Con `--umbral 70` se encuentran los 22, pero el programa propone más de cuatro mil pares: casi todos, personas distintas con un nombre de pila en común.
4. Mira al final de cada salida los dos pares de Carmen: sin normalizar, el par con el correo escrito distinto solo lo encuentra por el parecido del nombre.

La salida con normalización es:

```
Contactos comparados: 1199  (normalizando antes de comparar, umbral de nombre 85)
Pares plantados: 22   pares que el programa propone: 113
  acertados: 22   escapados: 0   propuestos de más: 91
  por qué los propone: celular 9, correo 9, nombre 95
```

**Qué observar:** cuánto cambia la deduplicación al normalizar antes de comparar: de 14 a 22 aciertos, sin cambiar nada más. También que «propuestos de más» no son todos errores: el par `C-000001` y `C-000002`, las dos fichas sueltas de Carmen, aparece entre ellos porque no estaba en la lista de pares plantados, aunque es la misma persona. Y que los demás son homónimos parciales («Norma Ramos» y «Norma Ríos»): por eso lo difuso se revisa a mano.

## MDM de clientes: el registro maestro (*golden record*) cuando varios sistemas tienen al mismo cliente

Hasta aquí los duplicados estaban dentro de un mismo sistema. Pero el cliente existe también en el ERP, en la facturación, en el centro de contacto y en la bodega de datos, cada uno con su propia ficha. La disciplina que se ocupa de eso es el **MDM** (*Master Data Management*, gestión de datos maestros): mantener, para cada entidad importante (el cliente, el producto, la dirección), **un registro maestro** (*golden record*) que sea la versión de referencia.

Un MDM de clientes hace cuatro cosas:

1. **Identifica**: decide que la ficha del CRM, la del ERP y la del centro de contacto son la misma persona, y las enlaza con un identificador maestro (para Fibra Ejemplo, el número de cuenta).
2. **Reconcilia**: cuando los sistemas dicen cosas distintas, aplica **reglas de supervivencia** (*survivorship rules*), las mismas que vimos para fusionar: de cada dato gana el sistema que es su dueño.
3. **Distribuye**: devuelve el registro maestro a los sistemas que lo necesitan.
4. **Gobierna**: alguien responde por la calidad, con indicadores como el porcentaje de fichas duplicadas, de correos inválidos o de direcciones sin normalizar.

Hay tres estilos, de menor a mayor esfuerzo: un **registro** (el MDM solo lleva la tabla de equivalencias entre identificadores), una **coexistencia** (el maestro y cada sistema se actualizan entre sí) y un **sistema central** (el maestro es el único lugar donde se edita el dato). Un CRM suele ser el maestro de la persona comercial; un ERP, del cliente fiscal. En muchas empresas pequeñas, «el MDM» es simplemente la regla del dueño y una tabla de equivalencias bien llevada.

## Plataformas de integración del mercado (iPaaS) como ejemplos, y cuándo escribir el conector

Conectar dos sistemas a mano da mucho trabajo repetido: llamar a la API, autenticarse, reintentar, convertir los campos, guardar un registro de lo que pasó. Las **iPaaS** (*Integration Platform as a Service*, plataforma de integración como servicio) traen esas piezas hechas y se configuran con pantallas. Como **ejemplos públicos del mercado**: MuleSoft, Workato, Boomi, Zapier, Make, Microsoft Power Automate y, de código abierto, n8n. Los CRM comerciales traen además conectores propios hacia las aplicaciones más populares.

¿Cuándo usar una y cuándo escribir el conector en código?

| Conviene una iPaaS cuando… | Conviene escribir el conector cuando… |
|---|---|
| El flujo es sencillo (un campo, un aviso) y cambia seguido | El flujo tiene reglas propias del negocio (reservas, reintentos con claves) |
| Quien lo mantiene no programa | Hay mucho volumen o requisitos de velocidad |
| Hay un conector ya hecho para los dos sistemas | Los datos son sensibles y no deben pasar por un tercero |
| Se prueba una idea antes de comprometerse | El conector es parte del producto y necesita pruebas automáticas |

Aun con una iPaaS, los principios del capítulo valen igual: un dueño por dato, identificadores externos, reintentos que no duplican y normalizar antes de comparar. Una plataforma no arregla un modelo de datos sin dueños.

> **Un caso real.** Un operador de fibra hasta la casa (**FTTH**, *Fiber To The Home*) de la región tenía su CRM, su facturación y su centro de contacto conectados por un proceso nocturno que copiaba los clientes de uno a otro. Cuando un cliente se mudaba, el agente corregía la dirección en el CRM y a la mañana siguiente el proceso la pisaba con la antigua, que seguía en la facturación. Pasaron meses hasta que alguien notó el patrón: el proceso copiaba en ambos sentidos y no había un dueño de la dirección. La solución fue declarar un dueño por dato, hacer que las copias fueran de un solo sentido y mandar el aviso del cambio por un evento con identificador, en lugar de recopiar todo cada noche.

Lo que te llevas: **cada dato tiene un solo dueño; los demás sistemas guardan copias con el identificador del dueño, y la calidad se defiende en la entrada.**

### Pruébate

- **¿Qué significa que la ficha 360 sea «una vista y no un depósito»?**
  Respuesta: Que muestra datos de varios sistemas en una pantalla, pero cada pedazo sigue teniendo un solo dueño; el CRM guarda copias de los demás con el identificador del dueño.
- **¿Qué diferencia hay entre consultar una API y recibir un *webhook*?**
  Respuesta: En la API el CRM pregunta y obtiene la respuesta del momento; en el *webhook* el otro sistema avisa cuando algo cambia, y quien recibe debe verificar la firma y tolerar avisos repetidos.
- **¿Por qué reintentar un pedido sin clave de idempotencia puede crear dos pedidos?**
  Respuesta: Porque si la respuesta se perdió, el CRM no sabe que el ERP ya lo creó; sin una clave que el ERP recuerde, el segundo intento se trata como un pedido nuevo.
- **¿Para qué sirven el identificador y la secuencia de un evento?**
  Respuesta: El identificador evita aplicarlo dos veces; la secuencia permite descartar uno viejo que llega tarde.
- **¿Por qué normalizar antes de comparar, y por qué se guarda aparte del dato original?**
  Respuesta: Porque «Carmen.Diaz@Ejemplo.com» y «carmen.diaz@ejemplo.com» son iguales para una persona pero no para una máquina; el original se muestra y el normalizado se compara.
- **¿Por qué una fusión equivocada cuesta más que un duplicado que se escapa?**
  Respuesta: Porque mezcla dos historias, dos consentimientos y dos saldos de personas distintas, y es difícil de deshacer; un duplicado solo duplica trabajo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una función *hash* y por qué cambiar una sola letra del texto cambia por completo el resultado?
   Pista: busca «función hash SHA-256 explicada».
2. ¿Qué es un reintento con espera creciente (*exponential backoff*) y por qué no se reintenta un aviso cada segundo?
   Pista: busca «exponential backoff y jitter».
3. ¿Qué es una cola de mensajes muertos (*dead-letter queue*) y qué se hace con los avisos que caen ahí?
   Pista: busca «dead letter queue explicada».
4. ¿Qué es CDC (*Change Data Capture*, captura de cambios) y en qué se diferencia de copiar todo cada noche?
   Pista: busca «change data capture explicado».
5. ¿Qué es la normalización Unicode NFD y por qué permite quitar las tildes de una palabra?
   Pista: busca «Unicode NFD y marcas diacríticas».

### Para saber más

- [Fuente de verdad, capítulo 2 de Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/02-fuente-de-verdad.html) · lectura
- [El CRM dentro del BSS (Business Support Systems, sistemas de soporte al negocio), capítulo 3 del curso BSS](https://aaramirez.github.io/bss/03-crm.html) · lectura
- [Backend y APIs: REST, webhooks e idempotencia](https://aaramirez.github.io/backend/) · curso
- [Documentación de rapidfuzz (inglés)](https://rapidfuzz.github.io/RapidFuzz/) · documentación
- [Master data management (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Master_data_management) · lectura
