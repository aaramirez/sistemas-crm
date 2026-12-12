---
titulo: "Permisos, implantación y migración"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 20 de 21"
url: https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Permisos, implantación y migración

*El CRM de Fibra Ejemplo ya sabe mucho de cada cliente, y por eso hay que decidir quién lo ve, cómo se elige y se configura el sistema y cómo llega a él la historia que hoy vive en una hoja de cálculo. Este capítulo migra esa hoja sin duplicar a nadie y sin que un vendedor vea la zona de otro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html.

Este capítulo resuelve dos problemas del día en que Fibra Ejemplo pone su CRM en marcha. El primero: Tadeo vende en ACA-1 y Berta en ACA-2, y cada uno debe ver sus clientes y no los del otro, mientras Ciro, el gerente comercial, los ve todos. El segundo: las ventas puerta a puerta de los primeros meses viven en una hoja de cálculo de 64 filas, sucia a propósito, y hay que pasarlas al CRM sin duplicar a Carmen, a Elena ni a nadie.

Los dos problemas son de Nicolás Mena, el administrador del CRM y desarrollador de sistemas comerciales. Y los dos se resuelven con la misma idea: **un CRM es una base de datos con reglas sobre quién la toca**, y llegar a él es un programa que se ensaya, no un archivo que se sube.

## El edificio con tarjetas

> **Imagínalo así.** Un edificio de oficinas da una tarjeta a cada persona. La tarjeta de Tadeo abre el piso 3, la de Berta el piso 4, la del gerente los dos y la del contador el piso de finanzas. Pero eso no basta: dentro del piso 3 hay una sala de servidores que solo abren dos personas, y en el escritorio de Tadeo hay un cajón con llave. Las tarjetas son los **permisos**: qué pisos (objetos), qué puertas dentro del piso (registros) y qué cajones (campos). Y hay una regla de oro para quien reparte tarjetas: nadie recibe más de lo que su trabajo necesita, y cuando alguien cambia de piso, se le quita la anterior.

## Permisos en tres niveles: objeto, registro y campo

Un **permiso** (*permission*) responde a la pregunta «¿puede este usuario hacer esto con aquello?». En un CRM esa pregunta se contesta en tres niveles, de lo grueso a lo fino:

1. **Objeto** (*object*): ¿puede este rol leer o escribir *oportunidades*? Es la pregunta del piso. Se resuelve con un **rol** (*role*), un paquete de permisos con nombre: vendedor, gerente, marketing, soporte, integración y erp (el del ERP).
2. **Registro** (*record*): dentro de las oportunidades, ¿cuáles puede ver? Aquí entran el **propietario** (*owner*) del registro (quien lo creó o a quien se asignó), la **jerarquía de roles** (*role hierarchy*: el gerente ve lo de su equipo), los **equipos** (*teams*) y los **territorios** (*territories*: ACA-1, ACA-2, Los Robles) y las **reglas de compartir** (*sharing rules*), que abren una excepción: «marketing ve todas las oportunidades, pero solo para leer».
3. **Campo** (*field*): dentro de una oportunidad que sí puedo ver, ¿puedo ver o cambiar el campo del sueldo del vendedor, el costo de adquisición o el celular del cliente? Es el cajón con llave.

Los sistemas del mercado dan estas tres capas con nombres propios. Odoo las llama derechos de acceso a un modelo (`ir.model.access`), reglas de registro (`ir.rule`) y grupos en un campo; lo explica en [su referencia de seguridad](https://www.odoo.com/documentation/18.0/developer/reference/backend/security.html) y en la página de [derechos de acceso](https://www.odoo.com/documentation/18.0/applications/general/users/access_rights.html). Salesforce habla de perfiles, conjuntos de permisos, reglas de uso compartido y seguridad a nivel de campo; HubSpot, Dynamics 365 y Zoho, de roles y equipos con sus variantes. Los nombres y los planes cambian con el tiempo: a la fecha de este curso (diciembre de 2026), revisa la documentación del producto que vayas a usar.

El diseño detrás de esos nombres es el de **RBAC** (*role-based access control*, control de acceso por roles) para el primer nivel, y **ABAC** (*attribute-based access control*, por atributos) para el segundo: «puedes ver este registro si su zona está entre las tuyas» es una regla sobre atributos. Cómo se programan los dos está en [«Backend y APIs»](https://aaramirez.github.io/backend/temario.html).

### Los tres niveles en el CRM pequeño del proyecto

**Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.** El proyecto `crm-ejemplo` implementa los tres niveles en un archivo corto, `crm/permisos.py`. El objeto es un diccionario de roles, donde cada permiso se escribe `recurso:acción`:

```
PERMISOS = {
    "gerente": {"*"},
    "vendedor": {"contactos:leer", "contactos:escribir", "oportunidades:leer", "oportunidades:escribir",
                 "actividades:leer", "actividades:escribir", "cuentas:leer", "factibilidad:leer"},
    "marketing": {"contactos:leer", "oportunidades:leer", "cuentas:leer", "cuentas:escribir", "segmentos:leer",
                  "consentimientos:leer", "consentimientos:escribir", "actividades:leer", "factibilidad:leer"},
    "soporte": {"contactos:leer", "cuentas:leer", "cuentas:escribir", "casos:leer", "casos:escribir",
                "actividades:leer", "actividades:escribir"},
    "integracion": {"contactos:leer", "contactos:escribir", "oportunidades:leer", "oportunidades:escribir",
                    "eventos:escribir", "webhooks:escribir", "factibilidad:leer", "cuentas:leer"},
    "erp": {"eventos:escribir"},
}
```

El registro es una zona. Un vendedor tiene una lista de zonas en `datos/usuarios.csv` (`ACA-1;ACA-2` para Andrés, que atiende la tienda; `ACA-1` para Tadeo; `ROB;SOL;MIR` para Octavio, que vende en los barrios sin red), y el resto de los roles, un asterisco:

```
def zonas(usuario: dict) -> list[str] | None:
    """Las zonas que el usuario puede ver; None si las ve todas. Solo el vendedor está limitado a la suya."""
    if usuario["rol"] != "vendedor" or usuario["zonas"] == "*":
        return None
    return usuario["zonas"].split(";")

def filtro_zona(usuario: dict, columna: str = "zona") -> tuple[str, list]:
    """Un pedacito de SQL para agregar a un WHERE: ('zona IN (?,?)', ['ACA-1', ...]) o ('1=1', [])."""
```

Ese pedacito de SQL es lo que hace `ir.rule` en Odoo: se agrega a cada consulta de lista, para que el filtro sea de la base de datos y no del código que se acuerde de aplicarlo. El campo es el tercer nivel: `PATCH /cuentas/{id}/campos` solo acepta `segmento`, `rfm`, `clv`, `riesgo_abandono`, `riesgo_mora` y `reincidente`; cualquier otro campo da 422.

La API devuelve un código distinto en cada capa, y eso es parte del diseño:

*Diagrama: **Las cuatro puertas de una petición.** De arriba hacia abajo, una petición `PUT /oportunidades/OP-10987/etapa` atraviesa cuatro puertas. La primera: ¿quién eres? Sin la cabecera `X-Usuario` o con un usuario que no existe, responde 401 («Falta la cabecera X-Usuario.» o «No existe el usuario …»). La segunda, el objeto: ¿el rol tiene `oportunidades:escribir`? Marketing no lo tiene: 403 con el mensaje `El rol «marketing» no tiene el permiso «oportunidades:escribir».` La tercera, el registro: ¿la oportunidad es de tu zona? Berta pidiendo la de Tadeo, que es de ACA-1, recibe 404 (`No existe esa oportunidad (o no es de tu zona).`): no se le confirma ni que existe. La cuarta, el campo y la regla de negocio: ¿puedes cambiar eso? Un campo fuera de la lista da 422 y una etapa que no se cumple, 422 con el motivo. Si pasa las cuatro, se aplica el cambio y queda en la línea de tiempo. A la derecha, el rol de cada puerta en el código: `quien()`, `permisos.exigir()`, `permisos.ve_zona()` y `reglas.puede_pasar()`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-diagrama-1))

Que un registro de otra zona dé 404 y no 403 es una decisión de seguridad: un 403 dice «existe, pero no puedes», que ya le da información a quien explora. Lo mismo vale para la API de un CRM de verdad cuando se lee o se cambia un registro por su identificador: lo que el usuario no puede ver no debe distinguirse de lo que no existe. Hay un límite que el proyecto acepta: «buscar antes de crear» sí filtra existencia. Si Tadeo intenta crear un contacto con el celular de uno de ACA-2, `POST /contactos` responde 200 con `creado: false` y solo el identificador del contacto: no le muestra la ficha, pero le confirma que ese cliente ya existe. Es el precio de no duplicar. Crear un contacto en otra zona, o una oportunidad en una dirección ajena, da 403 y no 404.

Y lo mejor del diseño es que **la API respeta las mismas reglas que la pantalla**: no existe una puerta trasera para el programa del analista. Cualquier programa que llame a la API (la migración de este capítulo, el modelo de abandono del [capítulo 19](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html)) lo hace con un usuario, y un usuario tiene un rol.

*Diagrama: **Quién puede hacer qué en el CRM pequeño.** Una tabla con seis filas de roles (gerente, vendedor, marketing, soporte, integración y erp) y ocho columnas de recursos (contactos, oportunidades, cuentas, casos, actividades, consentimientos, eventos y webhooks, y factibilidad). Cada celda dice «leer», «leer y escribir» o queda vacía. El gerente tiene todas las celdas llenas con un asterisco. El vendedor lee y escribe contactos, oportunidades y actividades, lee cuentas y factibilidad, y no ve casos. Marketing lee oportunidades, contactos y actividades, y lee y escribe cuentas (para los puntajes) y consentimientos. Soporte lee y escribe casos y actividades. Integración lee y escribe contactos y oportunidades y, con el gerente, registra eventos del pedido y webhooks. El rol erp, el del usuario del ERP, solo escribe eventos del pedido. Una nota debajo recuerda que solo el vendedor está además limitado por su zona.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-diagrama-2))

> **Laboratorio interactivo: ¿Qué ve cada uno?**
>
> Configura los roles de vendedor, gerente, marketing y soporte de Fibra Ejemplo (hasta dónde ven, hasta dónde editan, qué campos ven y si pueden exportar) y mira la misma lista de oportunidades desde cada usuario. La configuración de partida trae varios errores (falla 4 de las 6 comprobaciones): hay roles que ven más de lo que su trabajo pide y otros que pueden llevarse toda la cartera con el celular del cliente. Encuéntralos y corrígelos sin dejar a nadie sin poder trabajar.
>
> Las 24 oportunidades abiertas son filas reales del proyecto (nombres y celulares de ejemplo). «Propias» son las del vendedor que las lleva; «su zona», las de las zonas de su fila en `usuarios.csv` (Tadeo ACA-1, Berta ACA-2, Octavio ROB, SOL y MIR). En el CRM pequeño, soporte no tiene permisos sobre oportunidades y marketing las lee sin editarlas; aquí lo configuras tú.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-lab-1

## Inicio de sesión único, doble factor, usuarios de integración y auditoría

Un permiso solo vale si se sabe de verdad quién es el usuario. El proyecto lo simplifica con la cabecera `X-Usuario`: cualquiera que la escriba es ese usuario. Es práctico para aprender y es peligroso en producción, y el README del proyecto lo dice: en un CRM de verdad sería un inicio de sesión. Un CRM real agrega tres piezas:

- **Inicio de sesión único** (*single sign-on*, SSO): el empleado entra con la cuenta de la empresa (la del directorio, que administra TI) y el CRM le cree a ese proveedor de identidad mediante un estándar de identidad como SAML (*Security Assertion Markup Language*) u OpenID Connect (OIDC). Así, cuando alguien deja la empresa, se le da de baja en un lugar y pierde el acceso a todo, incluido el CRM. Sin SSO, la baja de un vendedor depende de que alguien se acuerde del CRM. El intercambio tiene pasos, y el CRM nunca ve la clave:

*Diagrama: **Cómo entra un empleado con la cuenta de la empresa.** De izquierda a derecha, tres participantes: el empleado con su navegador, el CRM y el directorio de la empresa (el proveedor de identidad). Uno: el empleado abre el CRM. Dos: el CRM no le pide clave y lo manda a identificarse en el directorio. Tres: el empleado se identifica ante el directorio con su clave y un segundo factor. Cuatro: el directorio devuelve una constancia firmada de quién es. Cinco: el empleado la entrega al CRM. Seis: el CRM comprueba la firma y abre la sesión con el rol de esa persona. A la derecha, tres fases: pedir entrada, identificarse y entrar. Se lee de arriba hacia abajo, siguiendo los números.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-diagrama-7))

- **Doble factor** (*two-factor authentication*, 2FA): además de la clave, un código del celular o una llave física. Un CRM guarda los datos de todos los clientes; una clave robada no debería bastar.
- **Usuarios de integración** (*service accounts*): los programas también son usuarios. En el proyecto, `svc-erp` es el usuario con el que el ERP avisa los estados del pedido, y `nicolas`, con rol de integración, hace las cargas. Un usuario de integración recibe **solo** lo que su trabajo necesita: `svc-erp` tiene su propio rol, `erp`, con un único permiso, `eventos:escribir`, y nada más (si pide la lista de oportunidades, recibe 403). Si se filtra su clave, lo peor que se puede hacer es mandar estados falsos, no llevarse la cartera.

Además de los tres niveles de permisos hay una capa que no impide nada, pero permite enterarse: la **auditoría** (*audit trail*). Quién cambió qué y cuándo, qué usuario exportó cuántos clientes y desde qué lugar. Un cambio de etapa del proyecto deja una fila en `actividades` (`cambio_etapa`), con el momento y el texto «Pasa de Calificado a Propuesta»; las exportaciones no existen en el proyecto, y en un CRM real son lo que más conviene registrar, porque exportar es la forma más fácil de llevarse la cartera a la competencia. Las normas de protección de datos (en [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/)) también piden saber quién accedió a datos personales.

## Comprar, alquilar, código abierto o construir

Antes de configurar nada hay una decisión de fondo: ¿de dónde sale el CRM? Hay cuatro caminos, que cada empresa pesa según su tamaño, su dinero y su gente:

- **Comprar** una licencia y ponerlo en servidores propios (*on-premise*). Es el camino clásico de Siebel en los años noventa; hoy es raro, y se justifica cuando los datos no pueden salir de la empresa.
- **Alquilar en la nube** (*software as a service*, SaaS): se paga por usuario al mes y el proveedor se encarga de los servidores y de las actualizaciones. Salesforce, HubSpot, Dynamics 365 y Zoho son ejemplos del mercado. Es el camino más rápido y el más común.
- **Código abierto** (*open source*) alojado por uno mismo o por un proveedor: Odoo, SuiteCRM y Twenty son ejemplos. No hay licencia por usuario, pero sí hay quien instale, actualice y respalde. El código se puede cambiar (y a veces, eso es la trampa).
- **Construir** uno a la medida, como el del [capítulo 21](https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html). Da control total y cuesta lo que cuesta mantener durante años un producto que no es el negocio de la empresa.

*Diagrama: **Cuatro caminos para tener un CRM.** Una tabla de cuatro columnas (comprar, alquilar en la nube, código abierto, construir) y seis criterios en filas, cada celda con uno a cuatro puntos: rapidez para empezar, control sobre los datos, libertad para personalizar, costo inicial bajo, esfuerzo de mantenimiento bajo y madurez de las funciones. Alquilar saca puntaje alto en rapidez, mantenimiento y madurez, y bajo en control y libertad. Construir es el opuesto: máximo control y libertad, mínimo en rapidez, costo inicial y mantenimiento. Código abierto queda en el medio, con control y libertad altos y mantenimiento propio. Comprar se parece a código abierto pero con costo inicial alto. Una nota dice que los puntos son una guía para discutir y no una medida.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-diagrama-3))

Cuatro preguntas ordenan la decisión. ¿Qué tan parecido es nuestro proceso al de cualquier empresa que vende? Si es muy parecido (captar, calificar, cotizar, cerrar), un CRM del mercado resuelve el 80 % y construir es un desperdicio. ¿Quién va a mantenerlo? Un sistema sin dueño envejece en meses. ¿Dónde pueden vivir los datos? Las leyes de protección de datos de cada país a veces lo deciden. Y ¿cuánto cuesta cambiar de opinión? Migrar de un CRM a otro es, como verás abajo, un proyecto en sí mismo.

## Del proceso al sistema: configurar antes de programar

Elegido el sistema, la tentación es programarle lo que falta. El orden correcto es el inverso: **primero se escribe el proceso** (las etapas del embudo, quién califica, cuándo se pasa a Propuesta, qué cuenta como caso resuelto), **después se configura** el sistema con sus propias herramientas (etapas, campos, reglas, vistas, automatizaciones) y **solo al final se programa** lo que la configuración no alcanza.

Cada línea de código a la medida es una **deuda de personalizaciones** (*customization debt*): hay que probarla en cada actualización, la entiende solo quien la escribió y complica el cambio de proveedor. La pregunta que sirve para frenar una personalización es: «¿qué proceso cambiaría si no la tuviéramos?». Si la respuesta es «ninguno, solo sería más cómodo», se pospone.

En el CRM de Fibra Ejemplo, la regla «no se pasa a Propuesta sin factibilidad confirmada» es una configuración del proceso: un criterio de salida de etapa. En un CRM comercial se hace con una regla de validación; en el proyecto es una función de cinco líneas (el [capítulo 21](https://aaramirez.github.io/sistemas-crm/21-construir-un-crm.html) la desarma). Lo importante es que el proceso estaba escrito antes de la regla.

## La migración: de la hoja de cálculo al CRM

Una **migración de datos** (*data migration*) es pasar la información de un sistema viejo al nuevo, y casi siempre sale mal por un motivo: se trata como un archivo que se sube una vez. En realidad es un programa que se escribe, se ensaya muchas veces y se corre al final. Sus pasos son seis:

1. **Inventario de fuentes.** ¿Dónde vive hoy cada dato? En Fibra Ejemplo hay una hoja de ventas puerta a puerta, el sistema de la tienda y los correos de atención. Cada una tiene un dueño y una fecha de corte.
2. **Mapeo de campos.** Cada columna vieja corresponde a un campo nuevo, a ninguno o a varios. La hoja tiene `nombre`, `telefono`, `correo`, `direccion`, `plan`, `fecha`, `vendedor` y `notas`. El CRM tiene contacto, oportunidad y dirección.
3. **Limpieza.** La hoja está sucia a propósito y se arregla en el código, no a mano, para que sea repetible.
4. **Carga en orden de dependencias.** Primero lo que no depende de nada y después lo que apunta a lo anterior.
5. **Tabla de equivalencias** (*crosswalk*): para cada registro viejo, el identificador que recibió en el sistema nuevo. Sin ella no se puede repetir la carga sin duplicar, ni hablar con el ERP de un cliente cuyo número antes era otro.
6. **Reconciliación** (*reconciliation*). Contar: cuántas filas entraron, cuántas se rechazaron y por qué, cuántas ya existían.

*Diagrama: **La migración de la hoja vieja, paso a paso.** De izquierda a derecha. La hoja de cálculo (64 filas) entra al programa de migración. Uno: se limpia cada fila (nombre en orden, celular y correo normalizados, plan, fecha y dirección). Dos: se descartan las filas repetidas dentro de la hoja (4). Tres: se consulta la tabla de equivalencias; si la fila ya fue migrada, se salta. Cuatro: se llama a `POST /contactos`, que busca antes de crear: 200 con el contacto que ya existe (44 filas, clientes que ya estaban en el CRM) o 201 con uno nuevo (16). Cinco: a los nuevos se les crea una oportunidad en etapa «Nuevo» con `POST /oportunidades`. Seis: se guarda en `equivalencias.csv` el resultado de cada fila. Una flecha de vuelta indica que una segunda corrida pasa por la tabla y no vuelve a crear nada. Si el CRM responde 403, la fila queda marcada como rechazada y se reintenta en la siguiente corrida.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-diagrama-4))

### Limpiar: lo que hace el proyecto con la hoja

**Esta sección tiene código; si no programas, lee los dos primeros párrafos y salta al laboratorio.** Las filas de `datos/hoja_vieja.csv` traen todos los males del mundo real:

```
nombre,telefono,correo,direccion,plan,fecha,vendedor,notas
OCHOA IGNACIO,09 555 0362,ignacio.ochoa@ejemplo.com,Mz 14 Casa 224,200mb,2026-01-11,tadeo,
norma ortiz ,(09) 555-1380,norma.ortiz@ejemplo.com,Mz 30 Casa 479,200mb,27/12/2025,Andres,pagó en efectivo
IVÁN RAMOS,555-1369, IVAN.RAMOS@EJEMPLO.COM ,mza. 7 c/ 98 Las Acacias,h500,31/01/2026,tadeo,pidió voz
```

Hay nombres en mayúsculas, en minúsculas con un espacio al final y con el apellido primero; el celular en seis formatos, algunos sin el `09` inicial; correos con espacios y en mayúsculas; el plan escrito de cuatro maneras (`h500`, `500mb`, `Hogar 500`, `500`); dos formatos de fecha; el vendedor como `Andres`, `andrés` o `andres`; y la dirección escrita de tres maneras. El programa `cap20/migrar.py` arregla cada una con una función pequeña, y `cap20/test_limpiar.py` las prueba. Una de las más interesantes es la del nombre invertido, porque no hay una regla universal: aquí se usa el correo para saber el orden.

```
def nombre_en_orden(nombre: str, correo: str) -> str:
    """'OCHOA IGNACIO' con el correo ignacio.ochoa@... es 'Ignacio Ochoa': el correo dice en qué orden va el nombre."""
    limpio = " ".join(nombre.split()).title()
    partes = limpio.split()
    local = normalizar.correo(correo).split("@")[0].split(".")
    sin = [normalizar.sin_tildes(p).lower() for p in partes]
    if len(partes) == 2 and len(local) == 2 and sin == local[::-1] != local:
        return f"{partes[1]} {partes[0]}"
    return limpio
```

Y la del celular de 7 dígitos (`555-1369`), que perdió su `09` inicial al teclearlo: se le agrega, y la suposición queda escrita en el código y en la documentación de la migración, porque es una decisión del negocio y no del programador. Lo que no se puede arreglar con una regla (un nombre sin correo y con el apellido primero) se deja como está y se anota para revisión humana.

### Buscar antes de crear, y recordar con la tabla de equivalencias

Dos garantías hacen que la carga se pueda repetir. La primera es de la API, que ya conoces de los capítulos [02](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) y [03](https://aaramirez.github.io/sistemas-crm/03-prospectos.html): `POST /contactos` busca por correo y celular normalizados antes de crear, y devuelve **200** con el contacto que ya existe o **201** con el nuevo. La segunda es de la migración: una tabla `equivalencias.csv` con la clave de cada fila de la hoja (su correo, o su celular si no tiene correo) y el contacto y la oportunidad que recibió.

```
if f_["clave"] in tabla and tabla[f_["clave"]]["resultado"] != "rechazada":
    cuenta["ya_migradas"] += 1                      # la tabla de equivalencias lo recuerda: no se vuelve a crear
    continue
...
r = httpx.post(f"{crm}/contactos", json={...}, headers=cabecera, timeout=5)
```

La primera garantía protege a las personas (no se crean dos Carmen); la segunda protege a las oportunidades (que no tienen una clave natural: crear dos para la misma persona sería posible sin ella). Juntas, repetir la carga no cambia nada. Es el mismo principio de **idempotencia** (*idempotency*) que el CRM aplica a los eventos del ERP en el [capítulo 07](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html): hacer la misma operación dos veces deja el mismo resultado que hacerla una.

### Práctica (en la terminal): Migra la hoja vieja respetando las zonas

Con el proyecto `crm-ejemplo` vas a migrar `datos/hoja_vieja.csv` al CRM por su API, primero con los permisos de un vendedor (que solo puede crear en su zona) y después con los del usuario de integración, y a comprobar que repetir la carga no duplica nada. Necesitas el proyecto instalado como explica el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html), el entorno virtual activado y la terminal en la carpeta `crm-ejemplo`. Abre dos terminales: en la primera deja el CRM andando (después de cargar la base) y en la segunda corres la migración.

```
python -m crm.cargar
python -m crm.api
```

En la segunda terminal:

```
python -m cap20.migrar --ensayo
python -m cap20.migrar --como tadeo
python -m cap20.ver tadeo berta octavio ciro
python -m cap20.migrar
python -m cap20.migrar
python -m cap20.ver tadeo berta octavio ciro
```

El primer comando es un **ensayo**: solo mira, no escribe nada. El segundo migra con los permisos de Tadeo, el vendedor de ACA-1. El tercero muestra cuántas oportunidades ve cada usuario. El cuarto migra lo que faltó con el usuario de integración (`nicolas`, por omisión). El quinto repite la carga y el último vuelve a contar. Al terminar queda `cap20/equivalencias.csv`: ábrelo con un editor de texto.

**Qué observar:** el ensayo dice 64 filas, 4 repetidas dentro de la hoja, 44 personas que ya existían en el CRM (clientes que la hoja registraba y el CRM también) y 16 nuevas. Con los permisos de Tadeo se crean 11 y se **rechazan 5**: son casas de ACA-2, que no es su zona, y la API responde 403. Tadeo ve entonces 11 oportunidades de la hoja, Berta 0 y Ciro 11. La corrida con el usuario de integración crea las 5 que faltaban y salta las otras 55 porque la tabla las recuerda; la siguiente corrida salta las 60 y no crea nada: el total queda en 16 oportunidades de la hoja. Al final cada usuario ve lo suyo: Tadeo 11, Berta 5, Octavio 0 y Ciro las 16. La API respeta las mismas reglas que la pantalla. Una limitación honesta: la fecha de cada venta de la hoja (de 2025 y principios de 2026) no se puede conservar en la oportunidad, porque la API del proyecto pone la fecha de hoy al crearla; por eso la fecha original se guarda en la tabla de equivalencias. Decidir esto antes de migrar, no después, es parte de planear.

### El orden de carga

Lo último que decide una migración es el orden. Un registro que apunta a otro (una oportunidad que apunta a un contacto) no puede cargarse antes de que el otro exista, o queda huérfano o se rechaza. Esa columna que apunta a la fila de otra tabla se llama **llave foránea** (*foreign key*), y una base de datos real puede obligar a que la fila apuntada exista. El orden sale de las dependencias:

*Diagrama: **Quién necesita a quién.** Un grafo de dependencias con siete tablas en tres columnas. En la primera, las que no dependen de nadie: usuarios (14 filas) y direcciones (933). En la segunda: cuentas (233), que apuntan a una dirección, y contactos (1.199), que apuntan a una cuenta si la tienen (235 sí y 964 son solo prospectos). En la tercera: oportunidades (1.198), que necesitan contacto, dirección y vendedor; actividades (6.480), que cuelgan de un contacto y a veces de una cuenta; y consentimientos (3.133), que cuelgan de un contacto. Las flechas van de la tabla que depende a la que necesita. Una nota dice que la base de ejemplo no declara llaves foráneas y carga en cualquier orden, pero un CRM real las exige y rechaza la fila huérfana.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-diagrama-5))

> **Laboratorio interactivo: Ordena la carga**
>
> Siete tablas de la migración (usuarios, direcciones, cuentas, contactos, oportunidades, actividades y consentimientos) con las filas reales del proyecto. Muévelas con las flechas para ponerlas en un orden, corre la carga y mira cuántas filas entran y cuántas se rechazan por apuntar a algo que todavía no existe.
>
> Las filas son las de los CSV del proyecto (14 usuarios, 933 direcciones, 233 cuentas, 1.199 contactos, 1.198 oportunidades, 6.480 actividades y 3.133 consentimientos). Una fila se rechaza si apunta a algo que todavía no se cargó: una oportunidad apunta a un contacto, una dirección, un vendedor y a veces una cuenta; un contacto, a veces, a una cuenta. La base de ejemplo no declara llaves foráneas (*foreign keys*: columnas que apuntan a una fila de otra tabla y que la base obliga a que exista) y aceptaría igual la fila huérfana; un CRM real las exige. El laboratorio no encadena los rechazos (una oportunidad cuyo contacto se rechazó también fallaría).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-lab-2

## Pruebas, ensayo general y el corte

Una migración se ensaya sobre una **copia** del sistema nuevo, tantas veces como haga falta, y cada ensayo mide lo mismo: cuántas filas entraron, cuántas se rechazaron y por qué, y qué muestra de registros se ve igual en el sistema viejo y en el nuevo. Un ensayo que falla no es un fracaso: es la razón de ensayar. Antes del corte hay tres cosas:

- **El ensayo general** (*dress rehearsal*): una corrida completa, con las mismas personas, en el mismo orden y con el mismo reloj que tendrá el día real, para saber cuánto dura de verdad.
- **El congelamiento** (*freeze*): desde cierta hora nadie edita en el sistema viejo, o lo que se edite se anota aparte, para que no queden cambios sin migrar.
- **El plan de vuelta atrás** (*rollback*): qué se hace si al día siguiente se descubre un error grave. Con una tabla de equivalencias, volver atrás es borrar solo lo que la tabla marca como creado por la migración (las filas con `resultado = nueva`) y repetir. Ojo: la tabla también lista las 44 filas `ya_existia`, que son clientes reales del CRM, y esas no se borran nunca. El proyecto no trae esa ruta de vuelta atrás: su API no tiene borrado, así que en la práctica se restaura la copia.

El **corte** (*cutover*) es el momento en que el sistema nuevo pasa a ser el oficial. Puede ser **de una vez** (*big bang*): todos pasan el mismo día; es más limpio y más arriesgado. O **por equipos** (*phased*): primero un equipo piloto y después los demás. En Fibra Ejemplo, el corte natural es por zona: primero Tadeo (ACA-1), después Berta (ACA-2) y por último Octavio y los barrios sin red. La corrida del paso anterior, primero como Tadeo y después con el usuario de integración, es exactamente ese corte en miniatura.

*Diagrama: **Ensayos, congelamiento y corte.** Una línea de tiempo de seis semanas. Semanas 1 y 2: dos ensayos sobre una copia, con la lista de problemas que sale de cada uno (nombres invertidos, celulares sin el 09, direcciones que no existen). Semana 3: corregir y ensayar otra vez; la tasa de filas rechazadas baja de un ensayo a otro. Semana 4: el ensayo general, con cronómetro. Semana 5, viernes: se congela la hoja vieja; sábado: el corte de la zona ACA-1, y el lunes los vendedores trabajan en el CRM. Semana 6: ACA-2 y los barrios sin red, y se mantiene la hoja de solo lectura durante un mes. Debajo, una franja marca la ventana de vuelta atrás, que se cierra cuando la reconciliación coincide.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html#20-diagrama-6))

### Práctica (en la terminal): Rompe los permisos y mira qué pruebas lo notan

Las reglas de zona están protegidas por pruebas (`tests/test_permisos.py`). Para sentir qué protege cada prueba, vas a romper a propósito la función que limita al vendedor a su zona y a ver cuáles fallan. Desde la carpeta `crm-ejemplo`, con el entorno virtual activado:

```
python -m pytest tests/test_permisos.py -q
```

Ahora abre `crm/permisos.py` y agrega `return None` como **primera línea** de la función `zonas` (arriba de la línea `if usuario["rol"] != "vendedor" ...`). Guarda y corre otra vez:

```
python -m pytest tests/test_permisos.py -q
```

Cuando termines, deshaz el cambio (borra esa línea) y vuelve a correr las pruebas: deben pasar las nueve.

**Qué observar:** con el cambio, 4 de las 9 pruebas fallan y las otras 5 pasan: `test_el_vendedor_ve_solo_su_zona`, `test_un_vendedor_no_abre_la_oportunidad_de_otra_zona`, `test_un_vendedor_no_crea_en_otra_zona` y `test_la_matriz_de_permisos`. Las cinco que no notan nada miran otros niveles: el 401 sin cabecera, que el gerente y marketing ven todo, el 403 de marketing al escribir, el 403 de soporte al vendedor y el de los webhooks. Una sola línea de código dejó a todos los vendedores ver todas las zonas y el programa no se quejó: solo las pruebas lo hicieron. Por eso los permisos se prueban con la misma seriedad que las ventas.

## La adopción y el gobierno

Un CRM perfecto que nadie usa es una hoja de cálculo cara. La **adopción** (*adoption*) es que la gente lo use todos los días, y se decide en tres frentes que no son técnicos:

- **Capacitación para el trabajo, no para el menú.** Se enseña «cómo atiendo a un prospecto que llegó por WhatsApp», con casos reales de Las Acacias, y no «dónde está el botón de crear».
- **Menos campos obligatorios.** Cada campo obligatorio es un minuto del vendedor y un dato falso cuando el vendedor tiene prisa. Se exigen solo los que alguien usa (la fuente, la zona, el contacto) y el resto se llena con lo que el sistema ya sabe.
- **Medir el uso.** Cuántos prospectos se crean en el CRM y cuántos siguen llegando por la hoja; cuántas actividades se registran por vendedor; cuánto tarda el primer contacto. Es un indicador, no un castigo.

El **gobierno** (*governance*) es quién decide los cambios al sistema. Sin él, cada jefe pide un campo y el CRM se llena de cien campos que nadie recuerda para qué sirven. Funciona un comité chico (Nicolás, Mariana, Ciro y un vendedor) que se reúne cada mes con tres reglas: un campo nuevo necesita un dueño, un uso y una fecha de revisión; un campo que nadie usa en seis meses se retira; y un permiso se pide con su motivo y se revisa cada año.

> **Un caso real.** Un operador FTTH de la región migró sus ventas a un CRM nuevo con una carga hecha en una noche: se subió el archivo de la hoja, el sistema dio «éxito» y el lunes los vendedores empezaron a trabajar. A las dos semanas apareció el problema: cientos de clientes estaban duplicados, porque la hoja los tenía con el celular en dos formatos y el sistema nuevo no normalizaba antes de comparar. Además, los vendedores de una zona veían a los clientes de otra, porque el rol «vendedor» se había copiado de un ambiente de pruebas. Corregirlo costó un mes de trabajo manual y una disculpa a los clientes que recibieron dos avisos. En la siguiente migración, la del módulo de órdenes, el mismo equipo ensayó cuatro veces sobre una copia, guardó una tabla de equivalencias, y pasó por zonas. La lección: el éxito de una carga no es que termine, sino que se pueda repetir y que se pueda probar.

> **En la práctica.** En otra empresa se ve igual. Una empresa de paneles solares migra sus cotizaciones de una hoja y debe decidir si el instalador de una ciudad ve las cotizaciones de otra; una aseguradora distingue lo que ve un agente (sus pólizas) de lo que ve el área de siniestros (los reclamos de todos); una academia de cursos migra sus alumnos de tres plataformas y descubre al mismo estudiante con tres correos; una mueblería elige entre alquilar un CRM y usar el módulo que ya trae su ERP. Las cuatro preguntas (quién ve, de dónde sale, en qué orden se carga y cómo se repite) son las mismas.

Lo que te llevas: **privado por omisión y abierto por regla; una migración es un programa que se ensaya varias veces, no un archivo que se sube una vez.**

### Pruébate

- **¿Qué diferencia hay entre un permiso de objeto, de registro y de campo? Da un ejemplo de cada uno.**
  Respuesta: El de objeto dice si un rol puede leer o escribir un tipo de registro (oportunidades); el de registro, cuáles de ellos puede ver (solo los de su zona); el de campo, qué columnas de un registro que sí ve puede leer o cambiar (solo `riesgo_abandono`, `segmento`, `rfm`, `clv`, `riesgo_mora` y `reincidente` de una cuenta).
- **¿Por qué un vendedor que pide una oportunidad de otra zona recibe 404 y no 403?**
  Respuesta: Porque el 403 confirma que el registro existe; el 404 no distingue lo que no existe de lo que no se puede ver, y así no se le da información a quien explora. (Buscar antes de crear sí filtra existencia: es un límite aceptado.)
- **¿Por qué el usuario del ERP (`svc-erp`) tiene un rol propio, `erp`, con solo el permiso `eventos:escribir`?**
  Respuesta: Por el mínimo privilegio: si su clave se filtra, lo peor que puede pasar es que alguien mande estados falsos, no que se lleve la cartera de clientes.
- **¿Cuándo conviene construir un CRM en lugar de alquilar uno?**
  Respuesta: Cuando el proceso es muy distinto del de cualquier empresa que vende, los datos no pueden salir de la empresa, y hay un equipo que lo mantenga durante años. Si el proceso es parecido al de otras empresas, un CRM del mercado cubre casi todo.
- **Una migración se corre dos veces por error. ¿Qué evita que Carmen quede duplicada?**
  Respuesta: Dos cosas: el CRM busca por correo y celular normalizados antes de crear (200 con el contacto existente), y la tabla de equivalencias recuerda qué filas ya se migraron.
- **¿Qué pasa si cargas las oportunidades antes que los contactos en un CRM con llaves foráneas?**
  Respuesta: Las oportunidades apuntan a contactos que todavía no existen y se rechazan (o quedan huérfanas). El orden de carga sale de las dependencias: primero lo que no depende de nada.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es OpenID Connect y qué diferencia hay entre autenticación y autorización?
   Pista: busca «OpenID Connect autenticación autorización».
2. ¿Qué son SAML y SCIM, y por qué un CRM con SSO sigue necesitando dar de alta y de baja a los usuarios?
   Pista: busca «SCIM provisioning usuarios».
3. ¿Qué es una escalada de privilegios (*privilege escalation*) y qué configuración de roles mal pensada permitiría una en un CRM?
   Pista: busca «privilege escalation vulnerability examples».
4. Al borrar un contacto que tiene oportunidades, ¿qué diferencia hay entre `ON DELETE CASCADE`, `ON DELETE SET NULL` y `ON DELETE RESTRICT`, y cuál elegirías para el CRM?
   Pista: busca «SQLite foreign key actions ON DELETE».
5. ¿Qué es el costo total de propiedad (*TCO*) de un software y qué costos se olvidan al comparar «alquilar» contra «construir»?
   Pista: busca «total cost of ownership software».

### Para saber más

- [Seguridad en Odoo: derechos de acceso, reglas de registro y permisos de campo (inglés)](https://www.odoo.com/documentation/18.0/developer/reference/backend/security.html) · referencia
- [Derechos de acceso en Odoo (inglés)](https://www.odoo.com/documentation/18.0/applications/general/users/access_rights.html) · lectura
- [Importar y exportar datos en Odoo (inglés)](https://www.odoo.com/documentation/18.0/applications/essentials/export_import_data.html) · lectura
- [OWASP: control de acceso roto, el primer riesgo del Top 10 (inglés)](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) · lectura
- [SQLite: llaves foráneas (inglés)](https://www.sqlite.org/foreignkeys.html) · referencia
