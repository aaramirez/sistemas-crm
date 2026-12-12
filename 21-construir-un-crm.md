---
titulo: "Construir un CRM pequeño en Python"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 21 de 21"
url: https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Construir un CRM pequeño en Python

*En veinte capítulos aprendiste qué hace un CRM. Este abre el proyecto `crm-ejemplo` pieza por pieza: la base de datos, la API, las reglas, la factibilidad, los eventos del pedido y los permisos, con el código real, para que puedas elegir uno, configurarlo o construirlo sabiendo qué hay adentro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html.

Este capítulo resuelve una duda que queda al final de cualquier curso de CRM: «¿qué hay adentro?». Nicolás Mena, el administrador del CRM y desarrollador de sistemas comerciales de Fibra Ejemplo, construyó uno pequeño para entender los grandes y para probar las ideas del curso sin tocar los datos de nadie. Es el proyecto `crm-ejemplo` que usaste en las prácticas de los capítulos anteriores, y aquí se abre entero.

No se trata de que construyas tu propio CRM (en el capítulo 20 viste por qué casi nunca conviene). Se trata de que, al ver que un CRM es un modelo de datos con reglas, permisos y eventos, el siguiente que elijas, configures o integres deje de ser una caja negra.

## Qué construir y qué no

> **Imagínalo así.** Un maquetista que construye una casa a escala no pone las cañerías en cada pared: pone las cinco cosas que hacen que se entienda cómo es una casa. El CRM pequeño es una maqueta. Tiene los mecanismos que definen a un CRM (contactos que no se duplican, oportunidades con criterios de etapa, un reloj de SLA, avisos firmados, permisos por zona), y deja afuera lo que vuelve grande a uno comercial, que es la pantalla bonita, la integración con el correo, las automatizaciones sin código y mil rincones más.

El alcance de la maqueta está dicho en el README del proyecto, y conviene leerlo como una promesa de lo que **no** hace:

- **Sí:** el modelo de datos en SQL; una API REST (rutas de recursos con verbos HTTP) en FastAPI; reglas del negocio como funciones puras; factibilidad consultada a un servicio vecino; un pedido que sale hacia el ERP y estados que vuelven; avisos (*webhooks*) firmados con HMAC (una firma que solo puede producir quien tiene la clave compartida); permisos por rol y por zona; pruebas automáticas.
- **No:** un inicio de sesión (la cabecera `X-Usuario` hace de identidad), la auditoría de lo que se exporta, un importador de datos, una pantalla completa (solo un kanban en una página HTML de lectura), la sincronización con el correo ni con el calendario, la creación de la cuenta al ganar una venta (la cuenta de cliente la crea quien factura; aquí las cuentas vienen de la carga), ni una ruta para anotar en la lista de espera, ni llaves foráneas en el esquema (las relaciones las cuidan el código y la carga). Los avisos firmados con HMAC se vieron en el [capítulo 02](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) y el derecho al olvido en el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html); aquí solo se cuentan.

*Diagrama: **El CRM pequeño y sus vecinos.** En el centro, una caja grande «CRM de Fibra Ejemplo» con una API de FastAPI y una base SQLite. A la izquierda, quienes la llaman: las personas (Tadeo, Ciro, Lucía, Victoria) por la API o por el kanban, y los programas (el modelo de abandono, la migración) con un usuario de integración. A la derecha, tres simuladores de los sistemas vecinos: el inventario de red, que responde a `GET /factibilidad/{dir}`; el ERP, que recibe `POST /pedidos` cuando se gana una venta y devuelve `POST /eventos-pedido`; y WhatsApp, para los avisos. Abajo, los avisos salientes firmados (*webhooks*) hacia cualquier servicio registrado. Una línea punteada marca lo que el proyecto deja afuera: inicio de sesión, auditoría de exportaciones y pantalla completa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html#21-diagrama-1))

El paquete `crm/` tiene ocho archivos de Python y uno de SQL:

| Archivo | Qué hace |
|---|---|
| `esquema.sql` | las tablas |
| `db.py` | abre la base y ayuda a consultarla |
| `cargar.py` | borra la base y la llena con los CSV de `datos/` |
| `normalizar.py` | deja correo, celular, nombre y dirección en forma comparable |
| `reglas.py` | las reglas del negocio, sin base de datos |
| `permisos.py` | roles y zonas |
| `api.py` | la API de FastAPI que une todo lo anterior |
| `resumen.py` | las cifras principales de los datos (lo usan los scripts, no la API) |
| `__init__.py` | las rutas del proyecto y los acentos en la terminal |

*Diagrama: **Quién usa a quién dentro del paquete.** En el centro, `api.py`. De él salen flechas hacia `db.py` (que abre la base SQLite `crm.db` y consulta), `permisos.py` (roles y zonas), `reglas.py` (las reglas de negocio) y `normalizar.py` (correo, celular y nombre), y hacia afuera, hacia el inventario y el ERP con `httpx`. `cargar.py`, a la izquierda, usa `db.py` y `normalizar.py` y lee los CSV de `datos/`. `reglas.py` y `normalizar.py` no importan nada del resto del proyecto: son funciones puras. Abajo a los lados, sin flechas, `resumen.py` (las cifras de los datos) y `__init__.py` (las rutas del proyecto). Una nota al pie dice que `datos/generar_datos.py` usa solo esas dos para producir los CSV, y que las pruebas de `tests/` ejercitan el paquete completo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html#21-diagrama-2))

Mira la dirección de las flechas, porque ahí está la primera lección de diseño. `reglas.py` y `normalizar.py` **no saben** que existe una base de datos ni una API: reciben datos y devuelven un resultado. Eso permite probarlas sin levantar nada y reutilizarlas (el generador de datos las usa para producir los CSV, y los scripts de las prácticas las importan). La API es la capa delgada que consulta la base, pregunta a las reglas y devuelve la respuesta.

## El modelo en SQL

**Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.** El modelo del CRM es `crm/esquema.sql`, un archivo de 21 tablas: 13 son las del CRM (el diagrama de abajo muestra solo esas) y 8 guardan los datos de los otros capítulos (direcciones, lista de espera, visitas, toques, campañas, envíos, facturas y uso). El núcleo son tres cosas que conoces desde el capítulo 01, y de ellas cuelga el resto:

```
CREATE TABLE cuentas (cuenta_id TEXT PRIMARY KEY, nombre TEXT, tipo TEXT, direccion_id TEXT, casa INTEGER, zona TEXT, plan TEXT, ...,
    -- campos que el CRM calcula y otros programas escriben por la API (capítulos 10, 11, 18 y 19)
    segmento TEXT, rfm TEXT, clv REAL, riesgo_abandono REAL, riesgo_mora REAL, reincidente INTEGER DEFAULT 0);

CREATE TABLE contactos (contacto_id TEXT PRIMARY KEY, cuenta_id TEXT, nombre TEXT, correo TEXT, celular TEXT, rol TEXT, canal_preferido TEXT, creado TEXT,
    zona TEXT, correo_norm TEXT, celular_norm TEXT, nombre_norm TEXT);       -- los tres últimos sirven para buscar y para deduplicar

-- Prospecto y oportunidad son el mismo registro con un tipo distinto (como crm.lead en Odoo).
CREATE TABLE oportunidades (op_id TEXT PRIMARY KEY, tipo TEXT, contacto_id TEXT, cuenta_id TEXT, direccion_id TEXT, zona TEXT, fuente TEXT,
    utm_source TEXT, utm_medium TEXT, utm_campaign TEXT, utm_content TEXT, ..., etapa TEXT, producto TEXT, monto_mensual REAL, ...,
    vendedor TEXT, factibilidad TEXT, cierre_esperado TEXT, estado_pedido TEXT DEFAULT '');
```

Cuatro decisiones de este modelo valen para cualquier CRM:

- **Prospecto y oportunidad son una sola tabla.** Una columna `tipo` dice si es `prospecto` o `oportunidad`. Es el modelo de `crm.lead` de Odoo (lo viste en el capítulo 01) y evita copiar datos cuando un prospecto se califica: solo cambia de tipo.
- **Las columnas normalizadas se guardan.** `correo_norm`, `celular_norm` y `nombre_norm` se calculan una vez, al guardar, con `normalizar.py`. Las dos primeras llevan un índice (`contactos_correo` y `contactos_celular`); así buscar un duplicado por correo o celular es una consulta de milisegundos y no un recorrido de toda la tabla. `nombre_norm` no tiene índice: sirve para comparar nombres parecidos, no para buscar rápido.
- **Los campos que otros calculan tienen su lugar.** `riesgo_abandono`, `clv` o `rfm` son columnas de la cuenta que escribe un programa externo (el modelo del capítulo 19, el RFM del 18), no el CRM.
- **Los cambios son filas nuevas.** `historial_etapas` guarda el paso de cada oportunidad por cada etapa, con su `desde` y su `hasta`, y `consentimientos` guarda cada cambio de permiso como una fila: el estado vigente es la última. Es lo que permite medir cuánto tarda cada etapa y demostrar cuándo se dio un permiso.

*Diagrama: **El modelo de datos del CRM pequeño.** Trece cajas (las tablas del CRM; el esquema tiene 21), unidas por líneas de uno a muchos. `cuentas` (una por hogar o empresa) tiene muchos `contactos`; un contacto puede no tener cuenta (es solo un prospecto). `contactos` tiene muchas `oportunidades` (un solo registro para prospecto y oportunidad, con su `tipo`), muchos `consentimientos` y muchas `actividades`. Cada `oportunidades` tiene muchas filas en `historial_etapas` y en `eventos_pedido` (los estados que llegan del ERP). `cuentas` tiene muchos `casos`, y cada caso tiene muchas `pausas_caso` y puede dar origen a `ordenes`. Aparte, sin relaciones: `usuarios` (con su rol y sus zonas), `webhooks` y `segmentos`. Una nota indica que el esquema muestra solo las 13 tablas del CRM y que no declara llaves foráneas (*foreign keys*: columnas que apuntan a la fila de otra tabla y que la base obliga a que exista): las relaciones se cumplen en el código y en la carga.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html#21-diagrama-3))

Otra decisión que se ve en el código y no en el diagrama: **las fechas son texto** con formato `AAAA-MM-DD HH:MM`. SQLite no tiene un tipo de fecha propio, y como el texto con ese formato se ordena y se compara igual que el tiempo, un `ORDER BY creada DESC` funciona. En un motor como PostgreSQL usarías el tipo `timestamp`. Cómo se diseñan las tablas está en [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/).

La carga (`cargar.py`) es corta, y es la que usaste en cada práctica: borra la base, crea el esquema, lee cada CSV, calcula las columnas normalizadas de los contactos y cierra con los segmentos, que son consultas guardadas con nombre:

```
SEGMENTOS = [
    ("activos", "Clientes con servicio", "baja IS NULL"),
    ("solo_internet", "Clientes activos sin televisión", "baja IS NULL AND tv = 'no'"),
    ("morosos", "Clientes suspendidos por una factura vencida", "estado_ciclo = 'suspendido'"),
    ...
]
```

Un segmento es una condición SQL con un nombre (capítulo 11). La API la ejecuta con `GET /segmentos/{nombre}`.

## La API con FastAPI

Una **API** (*application programming interface*, interfaz de programación) es la puerta por la que otros programas hablan con el CRM, y una **API REST** expresa cada cosa como un recurso con una dirección y un verbo (`GET /contactos`, `POST /oportunidades`, `PUT /oportunidades/{id}/etapa`). **FastAPI** es una biblioteca de Python que convierte funciones en rutas y valida lo que llega con modelos de **Pydantic**. El diseño de APIs a fondo está en [«Backend y APIs»](https://aaramirez.github.io/backend/temario.html).

Los cuerpos de las peticiones son clases con sus campos y tipos, y FastAPI rechaza con 422 lo que no los cumple:

```
class OportunidadNueva(BaseModel):
    contacto_id: str
    direccion_id: str
    producto: str = "Hogar 200"
    monto_mensual: float = 30.0
    fuente: str = "web"
    utm_source: str = ""
    ...
```

Y las rutas son funciones. La más importante del flujo comercial, buscar antes de crear, es la de contactos:

```
@app.post("/contactos")
def crear_contacto(c: ContactoNuevo, respuesta: Response, fondo: BackgroundTasks, u=Depends(quien), con=Depends(get_db)):
    permisos.exigir(u, "contactos:escribir")
    correo, celular = normalizar.correo(c.correo), normalizar.celular(c.celular)
    if not (correo or celular):
        raise HTTPException(422, "Hace falta un correo o un celular.")
    previo = db.uno(con, "SELECT * FROM contactos WHERE (? <> '' AND correo_norm = ?) OR (? <> '' AND celular_norm = ?) ORDER BY contacto_id LIMIT 1",
                    (correo, correo, celular, celular))
    if previo:                                           # ya lo conocemos: se devuelve el que existe, no se crea otro
        visible = permisos.ve_zona(u, previo["zona"])
        return {"creado": False, "contacto": previo if visible else {"contacto_id": previo["contacto_id"]}}
    ...
    respuesta.status_code = 201
```

Hay tres piezas de FastAPI en esas pocas líneas que se repiten en toda la API. `Depends(quien)` es una **dependencia**: una función que corre antes y le entrega a la ruta el usuario que llama (o responde 401 si no existe); `Depends(get_db)`, la conexión a la base, que se cierra sola al terminar. `HTTPException` responde un error con su código y su mensaje. Y `BackgroundTasks` agenda un trabajo para **después de responder**: así el aviso al *webhook* no hace esperar a quien creó el contacto, y si el aviso falla, no rompe la creación.

La primera línea de cada ruta es la misma: `permisos.exigir(u, "...")`. Esa disciplina es la que hace que los permisos del capítulo 20 no dependan de que alguien se acuerde de ellos (el filtro de zona, en cambio, no cubre todas las escrituras: se ve más abajo).

El resto de la API son las rutas que viste en las prácticas: contactos, oportunidades, actividades, cuentas, casos, eventos del pedido, *webhooks*, segmentos y factibilidad. La lista completa, con su descripción, está en el README del proyecto, y FastAPI genera una página de documentación interactiva en `/docs` de cada servicio, con la que puedes probar cada ruta sin escribir código.

## Reglas del negocio: puntaje, etapas, pronóstico y reloj del SLA

`crm/reglas.py` reúne todo lo que el negocio decide, como funciones puras. Es el archivo que más cambia con el tiempo y el más fácil de probar. Cuatro reglas lo resumen.

**Criterios de etapa** (capítulo 06). Una oportunidad solo avanza de a una etapa, y cada paso tiene su condición de salida:

```
def puede_pasar(op: dict, etapa_nueva: str) -> tuple[bool, str]:
    """Criterios de salida de cada etapa. Devuelve (se puede, motivo si no)."""
    ...
    if ETAPAS.index(etapa_nueva) != ETAPAS.index(actual) + 1:
        return False, f"Desde «{actual}» solo se pasa a «{ETAPAS[ETAPAS.index(actual) + 1]}» o a «Perdida»."
    if etapa_nueva == "Calificado" and not (op.get("correo") or op.get("celular")):
        return False, "Para calificar hace falta un correo o un celular del contacto."
    if etapa_nueva in ("Factibilidad confirmada", "Propuesta") and op.get("factibilidad") != "si":
        return False, f"No se pasa a «{etapa_nueva}» sin factibilidad confirmada: la dirección debe tener cobertura."
    if etapa_nueva == "Ganada" and not (op.get("monto_mensual") or 0) > 0:
        return False, "Para ganar la oportunidad hace falta el monto mensual."
    return True, ""
```

Devuelve una pareja: si se puede y, si no, **el motivo en palabras**. Esa elección importa: la API lo devuelve tal cual en el 422, y el vendedor lee por qué no puede, no un «error de validación».

**Pronóstico ponderado** (capítulo 06): la suma de monto × probabilidad de cada oportunidad abierta, sin contar las que no se pueden entregar (factibilidad `no`). Con la probabilidad configurada en cada etapa (10, 25, 65 y 85 %), el pronóstico de las 330 oportunidades abiertas es de US$4.783,20 al mes.

**Puntaje del prospecto** (capítulo 03): puntos por perfil y por comportamiento, que caducan: valen completos 14 días y bajan en línea recta hasta cero a los 60.

```
GRACIA_DIAS, CADUCIDAD_DIAS = 14, 60   # vale completo 14 días y baja en línea recta hasta cero a los 60

def factor_caducidad(dias: float) -> float:
    if dias <= GRACIA_DIAS:
        return 1.0
    return max(0.0, 1.0 - (dias - GRACIA_DIAS) / (CADUCIDAD_DIAS - GRACIA_DIAS))
```

**El reloj del SLA** (capítulo 09): cuenta horas hábiles (lunes a sábado, de 8 a 20), no cuenta las pausas y no corre el domingo. Es la regla más intrincada, y su idea cabe en una función que recorre los tramos hábiles uno por uno y va restando horas hasta que se acaban:

```
def vencimiento(abierto: datetime, horas: float, pausas: Sequence[tuple[datetime, datetime]] = ()) -> datetime:
    """Cuándo se cumplen `horas` hábiles desde que se abrió el caso, sin contar las pausas."""
    restante = timedelta(hours=horas)
    for x, y in _tramos(abierto, list(pausas)):
        if y - x >= restante:
            return x + restante
        restante -= y - x
    raise ValueError("el calendario hábil se terminó antes de cumplir las horas")
```

Un caso de prioridad alta abierto el lunes 7 de diciembre a las 9:00 vence su primera respuesta a las 10:00 y su resolución a las 17:00; abierto un viernes a las 18:00, la resolución de 8 horas vence el sábado a las 14:00, porque quedan 2 horas el viernes y 6 el sábado. Esas son, casi palabra por palabra, dos pruebas del proyecto.

## Factibilidad y lista de espera

La factibilidad (capítulo 04) se le pregunta al inventario de red, no se inventa. En el proyecto, el inventario es un simulador (`servicios/inventario.py`, puerto 8101), y la ruta del CRM que lo consulta guarda la respuesta en la oportunidad:

```
@app.post("/oportunidades/{op_id}/factibilidad")
def confirmar_factibilidad(op_id: str, u=Depends(quien), con=Depends(get_db)):
    """Le pregunta al inventario de red si la fibra llega a la dirección y guarda la respuesta en la oportunidad."""
    permisos.exigir(u, "oportunidades:escribir")
    op = oportunidad_visible(con, u, op_id)
    r = consultar_inventario(op["direccion_id"])
    valor = "si" if r["cobertura"] == "si" and r.get("puertos_libres", 0) > 0 else ("todavia_no" if r["cobertura"] == "en_construccion" else "no")
    con.execute("UPDATE oportunidades SET factibilidad = ? WHERE op_id = ?", (valor, op_id))
```

Tres respuestas posibles, `si`, `no` y `todavia_no`, y las tres se guardan: un «no» también es un dato. Es lo que alimenta el pronóstico (lo que no se puede entregar no pesa) y la regla de etapa (sin `si`, no hay Propuesta). Y lo que en los capítulos 04 y 05 llamaste demanda sin cobertura son las oportunidades con `no` o `todavia_no`, en Los Robles, Villa Sol y El Mirador.

Una honestidad sobre el recorte: la tabla `lista_espera` existe en el esquema y se carga desde `lista_espera.csv` (148 anotados: 112 de Los Robles, 18 de Villa Sol y 18 de El Mirador), pero la API **no tiene** una ruta para anotar a alguien. Es el primer ejercicio que se te ocurrirá si quieres seguir construyendo: una ruta `POST /lista-de-espera` que se llame cuando la factibilidad sea `no` y haya permiso para avisar.

El inventario es un vecino que puede estar apagado, y la función que lo llama lo tiene en cuenta: si no responde, el CRM contesta 502 («El inventario de red no responde») y no se inventa un «sí». Esa es otra regla de diseño, y vale para la factibilidad: **cuando el vecino de quien depende una respuesta falla, el CRM falla de forma honesta (502), no con un valor por omisión.**

## La venta ganada como evento hacia el ERP, y los estados que vuelven

Cuando una oportunidad pasa a «Ganada», el trabajo del CRM termina: le avisa al ERP con un pedido y espera. El aviso sale **después de responder**, con la misma `BackgroundTasks`, y si el ERP no contesta, el CRM no se cae (aunque, como verás, tampoco se entera).

```
def avisar_erp(op: dict) -> None:
    """La venta ganada sale del CRM hacia el ERP. Ahí termina el trabajo del CRM: los estados vuelven por /eventos-pedido."""
    if not ERP_URL:
        return
    try:
        httpx.post(f"{ERP_URL}/pedidos", json={k: op[k] for k in ("op_id", "direccion_id", "producto", "monto_mensual", "contacto_id")}, timeout=3)
    except httpx.HTTPError:
        pass
```

Mira el `except … pass`: es un **límite de la maqueta**, no un ejemplo a seguir. Si el ERP no contesta, el aviso se pierde en silencio, sin reintento ni registro, y la venta queda ganada en el CRM sin pedido en el ERP. Un CRM real usaría una cola con reintentos o el patrón de la **bandeja de salida** (*outbox*): el aviso se guarda en una tabla, en la misma transacción que la venta, y un proceso aparte lo envía una y otra vez hasta que el ERP confirma.

El ERP simulado responde creando el pedido y mandando de vuelta cuatro eventos: `pedido_creado` (secuencia 1), `orden_en_curso` (2), `instalacion_hecha` (3) y `servicio_activo` (4). La ruta que los recibe, `POST /eventos-pedido`, resuelve los dos problemas clásicos de la integración por eventos con un identificador y un número, y es la pieza más reveladora del proyecto:

```
if db.uno(con, "SELECT 1 AS x FROM eventos_pedido WHERE evento_id = ?", (e.evento_id,)):
    return {"resultado": "duplicado", "aplicado": False}            # el mismo evento otra vez: no hace nada
...
mayor = db.uno(con, "SELECT MAX(secuencia) AS m FROM eventos_pedido WHERE op_id = ? AND aplicado = 1", (e.op_id,))["m"] or 0
aplicar = e.secuencia > mayor                                          # un evento viejo que llega tarde se guarda pero no retrocede el estado
```

- **Idempotencia:** el `evento_id` es la clave primaria de `eventos_pedido`. Si el mismo evento llega dos veces (el ERP reintentó porque no oyó la respuesta), la segunda se reconoce y no hace nada.
- **Tolerancia al desorden:** cada evento trae una `secuencia`. Si llega el 3 antes que el 2, el 2 se guarda pero **no retrocede** el estado, porque su secuencia es menor que la mayor ya aplicada.

*Diagrama: **Los estados del pedido que vuelven, con fallas.** Tres participantes: el CRM, el ERP y la oportunidad `OP-11199`. Uno: el CRM avisa al ERP con `POST /pedidos` al ganar la venta. Dos: el ERP devuelve cuatro eventos al CRM con `POST /eventos-pedido`, con `evento_id` y `secuencia`. Tres, tres variantes. En la normal, los estados 1, 2, 3 y 4 se aplican y la oportunidad queda en `servicio_activo`. Con un duplicado, el segundo `EV-…-1` responde «duplicado» y no cambia nada. Con desorden, el evento 3 llega antes que el 2: el 3 se aplica y el 2 se guarda como «fuera de orden» sin retroceder el estado; el 4 lo lleva a `servicio_activo`. A la derecha, la tabla `eventos_pedido` con la columna `aplicado` en cada caso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html#21-diagrama-4))

Cada evento aplicado deja también una actividad en la línea de tiempo («El pedido PC-70001 está en «servicio_activo»»), que es lo que el vendedor y el agente de atención ven en la ficha. El ERP simulado se puede romper a propósito (`POST /opciones?duplicar=true&desordenar=true`) para ver estas dos protecciones en acción: es lo que probaste en el capítulo 07.

## Usuarios, roles, permisos y una pantalla mínima

Los permisos son los del capítulo 20, sin cambios: un rol da permisos por recurso, y el vendedor además ve solo su zona. Aquí interesa dónde se aplican: en **cada** ruta, con la misma línea al inicio, y en las consultas de lista, con `filtro_zona`. Un solo lugar para el permiso y un solo lugar para el filtro, o se olvida en alguna ruta. Y en el proyecto sí se olvida en una: `POST /actividades` solo exige el permiso `actividades:escribir`, así que Tadeo puede anotar una actividad en la cuenta 48500, que no ve (responde 201). Es un límite de la maqueta; un CRM real filtraría también las escrituras por zona.

La pantalla del proyecto es la más pequeña posible, y vive en `cap21/kanban.py`, que no es parte del CRM sino un cliente más de la API: llama a `GET /oportunidades` y a `GET /pronostico` con el usuario que le digas, y escribe una página HTML con una columna por etapa abierta. Lo que ve cada usuario es lo que su rol y su zona le dejan ver: es la misma API.

```
abiertas = [o for o in httpx.get(f"{crm}/oportunidades", params={"limite": 5000}, headers=cabecera, timeout=10).json() if o["etapa"] in COLUMNAS]
pronostico = httpx.get(f"{crm}/pronostico", headers=cabecera, timeout=10).json()
```

Que la pantalla sea un cliente más de la API y no una parte con acceso especial es otra decisión que merece repetirse: **si la pantalla puede hacer algo que la API no puede, hay una puerta trasera.**

### Práctica (en la terminal): Levanta el CRM con sus vecinos y recorre una venta

Con el proyecto `crm-ejemplo` vas a levantar el CRM con el inventario y el ERP simulados, a seguir una venta nueva de punta a punta, y a ver el kanban con los permisos de dos usuarios. Necesitas el proyecto instalado como explica el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html), el entorno virtual activado y la terminal en la carpeta `crm-ejemplo`. Primero carga la base y levanta los tres servicios, cada uno **en su propia terminal** (con el entorno activado), en este orden:

```
python -m crm.cargar
python -m servicios.inventario
python -m servicios.erp
python -m crm.api
```

Los tres escuchan en los puertos por omisión (8101, 8102 y 8100) y se encuentran entre ellos: el CRM le avisa al ERP en el 8102 y el ERP le devuelve los estados al CRM en el 8100. En una cuarta terminal, corre el recorrido y mira la pantalla:

```
python -m cap21.recorrido
python -m cap21.kanban --como tadeo
python -m cap21.kanban --como ciro
```

El recorrido hace, en este orden: consulta la cobertura de la casa 206 de la manzana 13, crea el contacto de Paola Cevallos (y lo vuelve a «crear» con otro formato), abre su oportunidad con los UTM de la campaña `promo-web-2025-12`, la califica, intenta saltarse una etapa, pregunta la factibilidad, la lleva a Propuesta y a Ganada, espera los cuatro eventos del ERP y abre un caso para Carmen. Al final imprime lo que quedó en cuatro tablas. Cada comando de `cap21.kanban` escribe un archivo `cap21/kanban-<usuario>.html`: ábrelo con el navegador. Si quieres ver cada petición con su documentación, abre `http://127.0.0.1:8100/docs`.

**Qué observar:** el contacto nuevo responde **201** y el segundo intento, con el celular en otro formato, **200** con el mismo `C-001200`: se buscó antes de crear. El salto de Calificado a Propuesta responde **422** con el motivo en palabras; después de pedir la factibilidad (`si`, con 11 puertos libres en la caja `NAP-ACA-13`), las dos etapas pasan. Al ganarla, la respuesta de la API todavía dice `estado_pedido: ''` y un instante después el pedido `PC-70001` ya está en `servicio_activo`, con cuatro filas en `eventos_pedido` y cuatro actividades en la línea de tiempo: el aviso al ERP y los estados de vuelta ocurren **después** de responder. El caso de Carmen es uno nuevo, no la luz roja de octubre: `CS-20608`, prioridad alta, cola `soporte_tecnico`, y vence su primera respuesta a las 10:00 y su resolución a las 17:00 del lunes 7 de diciembre. En el kanban, Tadeo ve 97 oportunidades abiertas y un pronóstico de US$3.003,35 al mes (solo ACA-1); Ciro, las 330 y US$4.783,20: es la misma API con otro rol.

> **Laboratorio interactivo: El recorrido completo**
>
> Una venta nueva de Las Acacias, paso a paso. En cada paso mira la petición a la API, la respuesta, las filas que aparecen en la base de datos y el evento que sale hacia otro sistema. Son las mismas peticiones y las mismas respuestas de la práctica.
>
> Es la salida real de `python -m cap21.recorrido` con la base cargada: la venta de Paola Cevallos (`OP-11199`, `C-001200`) en Las Acacias, y el caso de Carmen (cuenta 48214). Los identificadores y las horas cambian en cada corrida y solo los dos de ejemplo se repiten; la forma no cambia.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html#21-lab-1

## Pruebas, y cuándo conviene dejar de construir

Un CRM sin pruebas no es un CRM: es una apuesta. El proyecto trae **47 pruebas** (`python -m pytest -q`, unos 25 segundos): 18 de reglas, 15 de la API, 9 de permisos y 5 de normalización. Se escriben con **pytest**, y la idea es la misma en cualquier lenguaje: cada prueba arma una situación, ejecuta algo y afirma lo que debe pasar.

```
def test_no_se_pasa_a_propuesta_sin_factibilidad_confirmada():
    ok, motivo = reglas.puede_pasar(op("Factibilidad confirmada", factibilidad="todavia_no"), "Propuesta")
    assert not ok and "factibilidad" in motivo
    assert reglas.puede_pasar(op("Factibilidad confirmada"), "Propuesta") == (True, "")
```

Hay dos tipos. Las pruebas de **reglas** y de **normalización** son de funciones puras, no necesitan nada más y corren en milisegundos. Las de la **API** usan `TestClient` de FastAPI, que llama a la aplicación sin levantar ningún servidor, con una base de datos nueva cargada de los CSV por cada prueba (`conftest.py`) y sin llamar al ERP. Un ejemplo es la de Carmen: aunque llegue con otro formato de celular, `POST /contactos` devuelve su ficha más antigua.

Las pruebas hacen su trabajo cuando cambias algo, y por eso la práctica siguiente rompe una regla a propósito.

> **Laboratorio interactivo: Las reglas en vivo**
>
> La regla que impide pasar a «Propuesta» sin factibilidad confirmada, con las pruebas reales del proyecto. Elige otra versión de la regla (sin ella, floja, invertida) y mira qué pruebas pasan de verde a rojo y qué mensaje da cada una.
>
> Son seis pruebas del proyecto (`tests/test_reglas.py` y `tests/test_api.py`), reducidas a lo esencial y traducidas a JavaScript; la regla es la misma de `crm/reglas.py`. En el proyecto corren 47 pruebas; al borrar la regla de verdad fallan dos: la de la regla y la de la API que la usa (es la práctica de arriba).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html#21-lab-2

### Práctica (en la terminal): Rompe una regla y mira qué pruebas la notan

Con el proyecto en la carpeta `crm-ejemplo` y el entorno virtual activado, corre todas las pruebas y confirma que pasan:

```
python -m pytest -q
```

Ahora abre `crm/reglas.py`, busca en la función `puede_pasar` las dos líneas que empiezan con `if etapa_nueva in ("Factibilidad confirmada", "Propuesta")` y bórralas (la condición y su `return`). Guarda y vuelve a correr:

```
python -m pytest -q
```

Cuando termines, restaura las dos líneas y corre las pruebas otra vez: deben volver a pasar las 47.

**Qué observar:** al borrar la regla, de 47 pruebas fallan 2 y pasan 45: `test_no_se_pasa_a_propuesta_sin_factibilidad_confirmada` (la de la regla pura, que esperaba un «no» y recibió un «sí») y `test_se_pasa_a_propuesta_solo_con_factibilidad` (la de la API, que esperaba un 422 y recibió un 200). Las dos protegen el mismo hecho desde dos capas: la regla y la ruta que la usa. Las otras 45 no se enteran, y eso es lo bueno de las pruebas pequeñas: sabes qué rompiste. Sin la regla, un vendedor podría llevar a Propuesta una dirección de Los Robles, donde no hay red, y prometerle al cliente algo imposible.

### Cuántas piezas de un CRM comercial aparecieron

El objetivo era ver cuántas piezas de un CRM comercial caben en un servicio de pocos cientos de líneas:

*Diagrama: **Qué tiene el CRM pequeño y qué tiene uno comercial.** Una tabla de dos columnas con una fila por pieza. A la izquierda, lo que el proyecto tiene, con su archivo: contactos sin duplicar (`normalizar.py` y `POST /contactos`), oportunidades con etapas y criterios (`puede_pasar`), pronóstico ponderado (`pronostico_ponderado`), puntaje con caducidad (`puntaje_prospecto`), SLA con horas hábiles y pausas (`vencimiento`), factibilidad por servicio (`/factibilidad`), eventos del pedido idempotentes (`/eventos-pedido`), *webhooks* firmados (`firmar`), permisos por rol y por zona (`permisos.py`), campos calculados por otros (`/cuentas/{id}/campos`), segmentos guardados (`segmentos`) y derecho al olvido (`/olvido`). A la derecha, lo que un CRM comercial agrega y el proyecto deja afuera: inicio de sesión único y doble factor, auditoría de cambios y exportaciones, pantallas y vistas configurables, sincronización con el correo y el calendario, constructor de recorridos y automatizaciones sin código, informes y tableros, aplicación móvil, varias empresas en un mismo sistema, respaldos y alta disponibilidad, y un mercado de integraciones.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html#21-diagrama-5))

Doce piezas del lado izquierdo y diez del derecho, y en cada una, una lección (dos del lado izquierdo no tienen sección en este capítulo: los avisos firmados y el derecho al olvido, en los capítulos 02 y 14). La columna de la derecha es la razón de que casi nadie construya el suyo: no es que cada pieza sea difícil, es que son muchas, y hay que mantenerlas todas durante años. Además, el proyecto hace cuatro cosas que un sistema de verdad no haría. Calcula el identificador siguiente con `MAX(...) + 1`, lo que con dos peticiones simultáneas puede dar el mismo número (se arregla con una secuencia o un UUID); usa SQLite, que escribe de a un proceso por vez; toma al usuario de una cabecera; y no declara llaves foráneas. A eso se suma el aviso al ERP, que si falla se pierde sin reintento.

**¿Cuándo se deja de construir?** Cuando la lista de la derecha empieza a aparecer en las peticiones de la gente («¿y el correo?, ¿y que lo vea desde el celular?»). Ese día se compara el costo de hacerlo uno mismo contra el de adoptar un CRM existente, con las cuatro preguntas del capítulo 20, y casi siempre gana adoptar. Lo que no se pierde es lo aprendido: ahora sabes qué pedir (idempotencia en los eventos, normalización antes de comparar, permisos por registro, un lugar para los campos calculados) y cómo desconfiar de un vendedor de software que no sabe contestar cómo evita un duplicado.

> **Un caso real.** Un operador FTTH de la región construyó, para salir del paso, un pequeño sistema de seguimiento de ventas con una base de datos y unas pantallas. Funcionó bien durante un año con diez usuarios. Al segundo año las peticiones eran las de siempre: ver el historial desde el celular, mandar un correo desde la ficha, exportar a una hoja, restringir por zona, avisar a un vendedor cuando un prospecto escribe. Cada una era un mes de trabajo, el programador que lo había escrito se fue, y nadie entendía el código. La empresa migró a un CRM de código abierto con una migración ensayada y una tabla de equivalencias. Lo aprendido al construirlo (qué es un contacto, qué es una etapa, cómo se evita un duplicado) fue lo que hizo que la migración saliera bien. La lección: construir enseña a elegir.

> **En la práctica.** En otra empresa se ve igual. Una empresa de paneles solares escribe en un cuaderno de Python la regla «no se cotiza sin visita técnica»; una aseguradora, la que impide emitir una póliza sin la declaración de salud; una academia de cursos, la que no deja inscribir a un estudiante sin pago; una mueblería, la que no promete entrega sin existencias. En todas, la regla es una función pura con su motivo en palabras, una prueba que la protege y una ruta de la API que la usa: justo lo que muestra este capítulo.

Lo que te llevas: **un CRM es un modelo de datos con reglas, permisos y eventos; entender eso permite elegir uno, configurarlo o construirlo.**

### Pruébate

- **¿Por qué `reglas.py` y `normalizar.py` no importan nada del resto del proyecto?**
  Respuesta: Porque son funciones puras: reciben datos y devuelven un resultado. Así se prueban sin levantar nada, y las reutilizan el generador de datos y los scripts de las prácticas.
- **¿Por qué prospecto y oportunidad son una sola tabla con una columna `tipo`?**
  Respuesta: Para no copiar los datos cuando un prospecto se califica: cambia de tipo y conserva su historia. Es el modelo de `crm.lead` de Odoo.
- **Un evento del ERP llega dos veces y otro llega fuera de orden. ¿Cómo lo resuelve `/eventos-pedido`?**
  Respuesta: El `evento_id` es clave primaria: el duplicado se reconoce y no se aplica. La `secuencia` lleva el orden: un evento con secuencia menor a la ya aplicada se guarda como «fuera de orden» sin retroceder el estado.
- **¿Para qué sirve `BackgroundTasks` en la ruta que gana una venta?**
  Respuesta: Para avisar al ERP después de responder: quien movió la etapa no espera, y si el ERP falla el cambio de etapa no se deshace.
- **¿Por qué la pantalla del kanban es un cliente de la API y no una parte del CRM con acceso especial?**
  Respuesta: Para que vea exactamente lo que el rol y la zona del usuario permiten. Si la pantalla pudiera algo que la API no, habría una puerta trasera.
- **¿Cuál es el límite del CRM pequeño que lo hace inadecuado para producción, aunque sus reglas sean buenas?**
  Respuesta: Entre otros: el usuario viene de una cabecera sin inicio de sesión, no audita exportaciones, SQLite escribe de a un proceso, no hay llaves foráneas, el aviso al ERP se pierde si falla y los identificadores se calculan con `MAX + 1`, lo que puede repetirlos con peticiones simultáneas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una transacción en una base de datos y qué propiedades da ACID?
   Pista: busca «ACID transaction database».
2. El proyecto usa `MAX + 1` y dice que una secuencia lo arregla. ¿Qué hace una secuencia (`SEQUENCE` en PostgreSQL, `AUTOINCREMENT` en SQLite) para que dos peticiones simultáneas no reciban el mismo número?
   Pista: busca «database sequence concurrency».
3. ¿Qué es una migración de esquema (*schema migration*) y cómo se evoluciona una base sin perder datos?
   Pista: busca «database schema migrations Alembic».
4. ¿Qué es OpenAPI y cómo genera FastAPI su página `/docs`?
   Pista: busca «FastAPI OpenAPI docs».
5. ¿Qué diferencia hay entre una prueba unitaria, una de integración y una de extremo a extremo?
   Pista: busca «testing pyramid».
6. Al verificar la firma de un aviso, ¿por qué se recomienda comparar con `hmac.compare_digest` y no con `==`?
   Pista: busca «constant time comparison hmac compare_digest timing attack».

### Para saber más

- [FastAPI: tutorial (inglés)](https://fastapi.tiangolo.com/tutorial/) · referencia
- [pytest: documentación (inglés)](https://docs.pytest.org/en/stable/) · referencia
- [SQLite: lenguaje SQL y llaves foráneas (inglés)](https://www.sqlite.org/foreignkeys.html) · referencia
- [El modelo crm.lead de Odoo en GitHub (inglés)](https://github.com/odoo/odoo/blob/18.0/addons/crm/models/crm_lead.py) · código
- [Twenty: CRM de código abierto, documentación (inglés)](https://docs.twenty.com) · referencia
- [SuiteCRM: documentación (inglés)](https://docs.suitecrm.com) · referencia
