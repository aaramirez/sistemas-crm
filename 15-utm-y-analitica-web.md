---
titulo: "UTM y analítica web: de dónde viene cada visita"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 15 de 21"
url: https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# UTM y analítica web: de dónde viene cada visita

*El CRM sabe quién compró; la analítica web sabe qué miró antes de comprar. Entre las dos está una etiqueta pequeña, el UTM, que dice de qué anuncio vino la visita. Este capítulo enseña a armarla bien, a guardarla en el prospecto el mismo día y a no perderla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html.

**El problema que resuelve en el CRM de Fibra Ejemplo:** el CRM tiene un campo «fuente» en cada oportunidad, y de 1.198 oportunidades del proyecto, 448 no tienen ni fuente ni medio de UTM, 1.070 no tienen campaña y 85 de las que se ganaron no dicen de dónde vinieron. Sin ese dato, marketing no sabe qué anuncio funcionó y finanzas no sabe qué anuncio pagar. Este capítulo muestra cómo el dato nace en el enlace, viaja por la página y el formulario y se queda guardado en la ficha. *En otra empresa es lo mismo con otros nombres: una escuela en línea que quiere saber qué canal trajo a cada alumno, una tienda de muebles que quiere saber qué anuncio llevó gente a la sala de ventas, una clínica que quiere saber qué campaña llenó la agenda de enero.*

Es el martes 15 de septiembre de 2026. Mariana Lozano pone el reporte de la semana en la pantalla y se encuentra con tres líneas que no deberían existir: `facebook / paid_social` con 203 visitas, `fb / paid-social` con 8 y `Facebook / paid-social` con 1. Son la misma campaña. Alguien escribió «fb» en vez de «facebook», otro puso el guion donde iba el guion bajo, y el reporte, que no se equivoca, las cuenta por separado. Pero hay un problema peor: de las 1.014 visitas del proyecto que sí traen UTM, 888 no dicen a qué campaña pertenecen. Para saber a cuál, hay que ir a preguntarle a quien armó el enlace, si se acuerda.

> **Imagínalo así.** Piensa en un sobre con remitente. Un sobre sin remitente se abre igual, pero no sabes a quién contestar; un sobre con un remitente mal escrito («J. Perez», «Juan P.», «Perez Juan») acaba en tres cajones distintos. Un UTM es el remitente que la campaña pone en cada carta antes de mandarla: de quién viene, por qué medio y con qué motivo. No cambia lo que dice la carta ni a dónde llega, pero cuando la carta vuelve convertida en un cliente, permite saber quién la mandó. Y se escribe siempre igual, porque quien los junta en un cajón es una máquina, y para ella «FB» y «facebook» son dos personas.

## Anatomía de un UTM

Un **UTM** (*Urchin Tracking Module*, el nombre que le puso la empresa que lo inventó antes de que Google la comprara) es un conjunto de parámetros que se agregan al final de una dirección web. Cuando la persona hace clic, la dirección llega con esas etiquetas y la página (o la herramienta de analítica) las lee. Son cinco:

- `utm_source`: **quién** manda la visita (facebook, google, tiktok, volante).
- `utm_medium`: **qué tipo de canal** es (paid_social, cpc, email, qr).
- `utm_campaign`: **cuál campaña** (acacias-lanzamiento-2025-11).
- `utm_content`: **cuál anuncio o versión** dentro de la campaña (video-vecinos, carrusel-planes).
- `utm_term`: la palabra clave, solo para búsquedas de pago.

Las tres primeras son las que no pueden faltar. La cuarta sirve para comparar dos anuncios de la misma campaña, y la quinta, para saber qué buscaba la persona.

*Diagrama: **Una dirección, cuatro etiquetas.** La página de Fibra Ejemplo y los cuatro UTM de la campaña de lanzamiento de Las Acacias, cada uno con lo que dice: `utm_source=facebook` (quién), `utm_medium=paid_social` (qué canal), `utm_campaign=acacias-lanzamiento-2025-11` (cuál campaña) y `utm_content=video-vecinos` (cuál anuncio). Abajo, un quinto parámetro opcional, `utm_term`, y una advertencia: `fbclid` y `gclid` los agrega la plataforma sola y no son UTM.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html#15-diagrama-1))

Los UTM son **solo etiquetas**: no hacen nada por sí solos. Si nadie los lee, la visita llega igual y se pierden. Y como las agrega una persona, lo único que la máquina sabe de ellas es lo que dicen sus letras, mayúsculas incluidas.

## Convenciones de nombres y el constructor de enlaces

Una convención de nombres es la parte aburrida y la que más se nota. Las de Fibra Ejemplo son cuatro:

1. **Todo en minúsculas.** Los reportes distinguen mayúsculas: `Facebook` y `facebook` son filas distintas.
2. **Sin espacios ni tildes.** Un espacio se convierte en `%20` o en `+` dentro de la dirección, y ninguna de las dos formas se lee bien.
3. **Guion en la campaña, guion bajo en el medio.** `acacias-lanzamiento-2025-11`, `paid_social`. Es una convención como cualquier otra, y vale por ser la misma en todos lados.
4. **Vocabulario cerrado.** Hay una lista corta de fuentes y medios permitidos, y quien necesite uno nuevo lo pide. En Fibra Ejemplo: de fuente, google, facebook, instagram, tiktok, whatsapp, volante, correo, sms (mensajes de texto cortos) y referido; de medio, cpc, paid_social, social (publicaciones sin pago en redes), whatsapp, qr, email, sms y referido.

La campaña lleva un nombre que dice **qué, dónde y cuándo** (`robles-preventa-2026-10`), para que dentro de un año se entienda sin preguntarle a nadie. Y hay una regla que se rompe más de lo que parece: **nunca se pone un UTM en un enlace de la propia página**. Un botón del menú que lleve a otra sección con `?utm_source=menu` hace que la herramienta de analítica lea `menu` como la fuente de la visita y reemplace la real: la persona que venía de un anuncio de Google queda registrada como llegada «desde el menú». En Google Analytics 4 (GA4) eso no abre una sesión nueva (una **sesión**, *session*, es una visita completa de una persona al sitio, de la primera página a la última; la [documentación](https://support.google.com/analytics/answer/11242841) dice que no se inicia otra al encontrar una fuente nueva), pero sí pisa la fuente de esa visita; en Universal Analytics, la versión anterior, además se abría una sesión nueva.

El **constructor de enlaces** (*URL builder*; una URL es la dirección web completa de una página, *uniform resource locator*) es una página donde se escriben las etiquetas y devuelve la dirección completa, con las comas y los símbolos bien codificados. Hay uno de Google y todas las plataformas de publicidad tienen el suyo; son cómodos, pero **no conocen el vocabulario de tu empresa**: te dejan escribir `Facebook` o `paid social` sin objetar. Por eso muchas empresas mantienen una hoja de cálculo con el catálogo de campañas, y todos los enlaces salen de ahí.

> **Laboratorio interactivo: El constructor de UTM**
>
> Arma un enlace para la preventa de Los Robles de Fibra Ejemplo. Parte del enlace bien armado y comete los errores típicos: mayúsculas, un espacio, «fb» en vez de «facebook», un guion en vez del guion bajo, y un UTM en un enlace interno. Mira la lista de revisión y el reporte de visitas de la semana: cuándo tu enlace se suma a una fila que ya existía, cuándo la parte en dos y cuándo le quita visitas a otro canal.
>
> El vocabulario cerrado de Fibra Ejemplo: fuentes google, facebook, instagram, tiktok, whatsapp, volante, correo, sms y referido; medios cpc, paid_social, social (publicaciones sin pago), whatsapp, qr, email, sms y referido; todo en minúsculas, sin espacios, con guion en la campaña y guion bajo en el medio. El reporte de abajo es inventado pero tiene el tamaño de una semana de Las Acacias: tu enlace trae 40 visitas. Los reportes de analítica distinguen mayúsculas de minúsculas, así que cada variante es una fila distinta. Ojo: la tabla agrupa solo por fuente y medio; los errores de la campaña o del contenido (mayúsculas, espacios) marcan «Ojo» en la lista pero no se ven aquí, porque parten el reporte por campaña, que no se muestra.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html#15-lab-1

### Práctica (en el navegador): Arma un enlace con el constructor de Google

Abre el [constructor de URL de campañas de Google Analytics](https://ga-dev-tools.google/ga4/campaign-url-builder/) (está en inglés: *website URL* es la dirección de la página; *campaign source*, *medium*, *name*, *term* y *content* son los UTM de este capítulo; *campaign ID* es un identificador de la campaña publicitaria, `utm_id`).

1. En *website URL* escribe `https://www.fibraejemplo.example/robles`. En *campaign source*, `facebook`; en *campaign medium*, `paid_social`; en *campaign name*, `robles-preventa-2026-10`; en *campaign content*, `carrusel-planes`. Copia la dirección generada.
2. Ahora cambia la fuente a `Facebook` y el medio a `paid social`, y el nombre a `Robles Preventa 2026-10`. Copia la dirección otra vez.
3. Compara las dos con la de la figura 1 de este capítulo.

**Qué observar:** el constructor arma lo que le escribas, sin objetar (la salida de abajo se comprobó con un navegador sin interfaz el 11 de diciembre de 2026; la página de Google puede cambiar). En el segundo intento la fuente sale con mayúscula (`utm_source=Facebook`) y los espacios salen como `+` (`utm_medium=paid+social`, `utm_campaign=Robles+Preventa+2026-10`). Cada uno de esos enlaces, publicado, crearía una fila distinta en el reporte. El constructor es una comodidad; la disciplina es tuya, y se cumple dejando salir los enlaces de un solo catálogo.

## Etiquetado automático y manual

Los UTM son **etiquetado manual**: alguien los escribe. Las plataformas de publicidad tienen también **etiquetado automático** (*auto-tagging*): agregan solas un identificador a cada clic, y ese identificador no dice nada legible, solo que «este clic existió»:

- **`gclid`** (*Google Click ID*): lo agrega Google Ads.
- **`fbclid`** (*Facebook Click ID*): lo agrega Meta a los enlaces que salen de sus apps.
- **`ttclid`**: el equivalente de TikTok.

Un identificador de clic sirve para algo que el UTM no puede: la plataforma de anuncios lo reconoce, y con él se le puede devolver «este clic terminó en una venta» (el capítulo [El píxel](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html) cuenta cómo). Para eso hay que guardarlo, junto con la fecha. En los datos del proyecto, 441 visitas traen `gclid` y 610 traen `fbclid`.

Los dos no se excluyen: lo habitual es usar los dos a la vez. El identificador automático es el que entiende la plataforma; el UTM es el que entiende **tu** reporte, y el que le permite al CRM contar la campaña en sus propias palabras. Y como en la analítica de Google el etiquetado automático puede chocar con el manual, conviene revisar en la documentación de cada herramienta cuál manda cuando los dos están.

## Del enlace al prospecto

Hasta aquí el UTM vive en una dirección. Para que llegue al CRM hay que seguir seis pasos, y en cada uno puede perderse.

1. **El anuncio** sale con el enlace etiquetado.
2. **El clic** lleva a la dirección con los UTM y el `fbclid`. Algunos acortadores de enlaces y algunas redirecciones quitan los parámetros.
3. **La página** lee los UTM y los guarda. Un lugar típico es el almacenamiento del navegador (`localStorage`, un espacio donde la página guarda datos en el navegador de la persona, o una *cookie*, un archivito con el mismo fin): el **primer toque** se guarda la primera vez y no se sobrescribe; el **último toque** se actualiza en cada visita con etiquetas.
4. **El formulario** lleva los UTM en **campos ocultos** (*hidden fields*): campos que la persona no ve y que se envían con el resto de los datos.
5. **El servicio** que recibe el formulario limpia y valida los valores contra el vocabulario cerrado.
6. **El CRM** guarda el contacto, la oportunidad con los `utm_*` y los identificadores, y una nota con el último toque.

*Diagrama: **Del anuncio al prospecto, y dónde se pierde.** Seis pasos de izquierda a derecha: el anuncio de Facebook con su enlace, el clic con la dirección etiquetada, la página que lee y guarda el primer toque, el formulario con campos ocultos y la casilla de consentimiento sin marcar, el servicio puente que limpia y valida, y el CRM que guarda el contacto, la oportunidad y una nota. Debajo de cada paso, qué se pierde si falla. Abajo, la regla que lo resume: lo que no se anotó cuando llegó la visita no se puede reconstruir el día de la venta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html#15-diagrama-2))

Los dos toques tienen sentido distinto. El **primer toque** (*first touch*) es el anuncio que presentó al cliente a la empresa; el **último toque** (*last touch*) es el que estaba cuando decidió. Carmen Díaz es el ejemplo del proyecto: entra el 15 de noviembre de 2025 por un anuncio de Facebook («video-vecinos»), llama a Contacto Uno (el centro de atención por teléfono) cinco días después, y el 3 de diciembre vuelve por un anuncio de búsqueda de Google, deja sus datos y compra. Dos toques, dos campañas. Cuál se lleva el mérito es el tema del capítulo [Atribución e indicadores](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html); aquí lo que importa es que los **dos** estén guardados.

*Diagrama: **Los tres toques de Carmen.** Facebook el 15 de noviembre de 2025 a las 21:12 (campaña `acacias-lanzamiento-2025-11`), una llamada a Contacto Uno el 20 de noviembre y Google el 3 de diciembre a las 20:04 (campaña `promo-web-2025-12`), con la compra de US$52,00 registrada por el servidor el 5 de diciembre. Si el reporte usa el primer toque, el crédito es de Facebook; si usa el último, de Google.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html#15-diagrama-3))

El proyecto lo guarda así. La oportunidad tiene los campos `utm_source`, `utm_medium`, `utm_campaign` y `utm_content`, más `primer_toque` y `ultimo_toque`. Una tabla `toques` guarda la secuencia completa de cada contacto, con la fecha y el canal. Los datos de Carmen están ahí: Facebook, llamada y Google. Pero la API (*application programming interface*, la puerta por la que otros programas le piden cosas al CRM) del proyecto, cuando se crea una oportunidad, copia la fuente a los dos campos, el primero y el último, y no hay una llamada para cambiarlos después. Por eso, en la práctica de abajo, el **último toque** viaja como una nota en la línea de tiempo del contacto, con su referencia a la oportunidad. Es una limitación del proyecto de ejemplo, y es honesta: en otros CRM los toques suelen guardarse en campos o en objetos propios, y habría que conectarlos con la página.

> **Laboratorio interactivo: Del clic al prospecto**
>
> Carmen ve un anuncio de Facebook. Elige cómo sigue: llena el formulario de inmediato, vuelve otro día directo, vuelve desde otro aparato o vuelve desde un anuncio de Google. Apaga y enciende las piezas de la página (guardar el primer toque en el navegador, los campos ocultos, la limpieza de valores, un anuncio con «FB / paid-social») y mira qué valores quedan en la ficha del prospecto y cuándo el origen se pierde para siempre.
>
> Es la misma lógica de la página de aterrizaje y del servicio puente de la práctica (`cap15/pagina` y `cap15.servicio`). El primer toque va en los campos `utm_*` de la oportunidad; el último toque queda como una nota en la línea de tiempo, porque la oportunidad del proyecto solo tiene un juego de campos. Cuando la persona vuelve por otro dispositivo, el navegador nuevo no sabe nada de la primera visita.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html#15-lab-2

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

### Práctica (en la terminal): Monta una página de aterrizaje que envía al CRM

Con el proyecto `crm-ejemplo` vas a servir una página local, abrirla con UTM, llenar el formulario y ver el prospecto en el CRM. Hacen falta **cuatro terminales** con el entorno virtual activado, desde la carpeta `crm-ejemplo` (el proyecto se instala como explica el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y el `README.md`). Esta práctica **escribe** en tu base: usa tu copia. Si no está cargada, hazlo antes:

```
python -m crm.cargar
```

La API del CRM, en la primera terminal:

```
python -m crm.api
```

El servicio puente, en la segunda (puerto 8106):

```
python -m cap15.servicio
```

La página, en la tercera, con el servidor de archivos de Python (puerto 8120):

```
python -m http.server 8120 --bind 127.0.0.1 --directory cap15/pagina
```

La cuarta terminal queda libre para el último paso.

El puente existe por dos razones. Una: la página corre en un navegador, y el navegador no deja que una página llame a la API de otro origen (otro puerto o dominio) si esa API no lo permite; esa política se llama CORS (*cross-origin resource sharing*). Dos: la API del CRM decide quién eres con la cabecera `X-Usuario`, y esa identidad la pone un programa de servidor, el puente, no una página que cualquiera puede abrir y editar. El puente recibe el formulario, limpia los UTM con el vocabulario cerrado (`cap15/utm.py`) y habla con el CRM: crea el contacto y la oportunidad con el primer toque, registra el consentimiento (la casilla de correo queda `pendiente` hasta la doble confirmación) y deja una nota con el último toque y los identificadores de clic. La página es un `index.html` y un `app.js` de menos de cien líneas, sin librerías. El pedazo que decide qué se guarda es este:

```
if (url) {                       // llegó con UTM
  if (!guardado('fe_primer_toque')) localStorage.setItem('fe_primer_toque', JSON.stringify(toque));
  localStorage.setItem('fe_ultimo_toque', JSON.stringify(toque));
}
```

1. Abre en el navegador esta dirección (una sola línea; observa que el anuncio salió sucio, con «FB», guion en el medio y espacios en la campaña): `http://127.0.0.1:8120/?utm_source=FB&utm_medium=paid-social&utm_campaign=Acacias%20Lanzamiento&utm_content=video-vecinos&fbclid=IwAR0prueba`
2. Mira el panel de la derecha: la URL, lo guardado en el navegador y lo que viajaría con el formulario.
3. Pulsa «Consultar cobertura», llena el nombre, el celular y un correo, marca la casilla del correo y envía. El mensaje trae el código de la oportunidad (por ejemplo `OP-11199`) y los avisos del puente.
4. Pulsa «Volver otro día, sin UTM», llena otro nombre y celular y envía otra vez.
5. Pulsa «Borrar lo guardado (otro navegador)», llena otro nombre y celular y envía una tercera vez.
6. En la cuarta terminal, con el entorno activado, corre:

```
python -m cap15.ver_prospecto
```

**Qué observar:** el primer prospecto tiene `source=facebook`, `medium=paid_social` y `campaign=acacias-lanzamiento`, corregidos por el puente (el aviso dice qué cambió), con el `fbclid` en la nota del último toque y el correo `pendiente`. El segundo, que volvió sin UTM, **conserva el primer toque** porque la página lo guardó la primera vez. El tercero, que llegó desde «otro navegador» sin nada guardado, quedó con los cuatro `utm_*` vacíos y `primer_toque=web`: el origen no se recupera desde la página ni desde el CRM, porque nadie lo anotó cuando llegó (otros registros, como los del servidor web, podrían ayudar a atribuirlo, con límites: ver «Para investigar»). Dos detalles más: la campaña salió con minúsculas y guion, y el puente no pudo arreglar `Acacias Lanzamiento` hasta `acacias-lanzamiento-2025-11`, porque eso no es una letra mal puesta sino un dato que faltaba.

La moraleja práctica son tres reglas: guardar el primer toque **en la entrada** y no después; llenar siempre los campos ocultos; y hacer que el servicio que recibe el formulario sea el único que escribe en el CRM, con la limpieza de valores adentro. La limpieza no reemplaza el vocabulario cerrado: lo refuerza. Y el consentimiento viaja en el mismo formulario: la casilla del correo empieza sin marcar y escribe una fila `pendiente`, como vimos en el capítulo [Consentimiento y privacidad](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html). Los identificadores de clic y el visitante son datos personales: se guardan con la base legal que corresponde.

## Analítica web con Google Analytics 4

La **analítica web** (*web analytics*) mide lo que ocurre dentro de la página. **Google Analytics 4** (GA4) es la más usada; **Matomo** y **Plausible** son alternativas de código abierto que se pueden alojar en servidores propios, y la elección suele depender de la privacidad y del costo. Los tres funcionan con la misma idea.

En GA4 todo es un **evento** (*event*): algo que la persona hizo en la página, con un nombre y unos **parámetros** que lo describen. `page_view` (se vio una página) se mide automáticamente; `generate_lead` (dejó sus datos) es un evento recomendado por Google; y los demás se definen. Los eventos que importan al negocio se marcan como **eventos clave** (*key events*, antes llamados «conversiones»): para Fibra Ejemplo, dejar los datos y la compra. En los datos del proyecto los eventos tienen otros nombres, que son los del píxel (`PageView`, `ViewContent`, `CoberturaConsultada`, `Lead`, `Purchase`), y el capítulo [El píxel](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html) los explica.

Un **embudo** (*funnel*) cuenta cuánta gente llega a cada paso de un camino, y dónde se cae. GA4 tiene una *exploración de embudo* donde se eligen los pasos y se ve el porcentaje que pasa de uno al siguiente. El de Fibra Ejemplo tiene cuatro pasos: entrar a la página, consultar la cobertura, dejar los datos y comprar. Con los eventos de `visitas.csv`, contando por visitante los que cumplen los pasos **en orden**:

*Diagrama: **El embudo de la página.** Cuatro barras horizontales con los visitantes que llegan a cada paso en orden: 1.508 entran a la página, 440 consultan la cobertura después, 293 dejan sus datos después de consultar y 24 compran después. Debajo, una advertencia: hay 851 eventos de dejar datos en total, y 558 de ellos no tienen una consulta de cobertura anterior con el mismo identificador de visitante.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html#15-diagrama-4))

El embudo cerrado cuenta una cosa; los números totales, otra. Hay 851 eventos de `Lead` y 79 de `Purchase`, pero solo 293 y 24 pasan por el camino completo. Las razones posibles son varias (un visitante que cambia de identificador, gente que llega por WhatsApp o por un volante y no usa la página de cobertura, ventas que se registran desde el servidor sin visita previa), y por eso un embudo se lee junto con los totales y no solo.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

### Práctica (en la terminal): Revisa los UTM de un año de visitas

El script lee `datos/visitas.csv` (los eventos de la página) y compara el reporte tal cual con el reporte después de aplicar el vocabulario cerrado. Solo lee.

```
python -m cap15.revisar_utm
python -m cap15.revisar_utm --oportunidades
```

1. En la primera salida, mira cuántas combinaciones distintas hay tal cual y cuántas después de normalizar.
2. Lee la lista de valores fuera del vocabulario: ¿qué variantes se repiten?
3. Mira la línea «sin ningún UTM» y la de «con UTM pero sin campaña».
4. Corre la segunda y compara: ¿tienen las oportunidades los mismos errores?

**Qué observar:** de 1.509 `PageView`, 1.014 traen UTM y 495 no traen ninguno; esas 495 no se pueden recuperar con certeza. De las 1.014, 888 no dicen la campaña. Hay 25 combinaciones de fuente y medio tal cual y 9 después de normalizar, y 62 `PageView` (106 en todas las visitas) traen valores fuera del vocabulario (`WhatsApp`, `fb / paid-social`, `Google / ppc`, `IG`…). Normalizar suma, por ejemplo, 13 visitas a `google / cpc` que el reporte contaba aparte. Las oportunidades no tienen valores sucios (el CRM las recibió ya limpias), pero 448 de 1.198 no tienen ningún UTM. La limpieza arregla lo que se escribió mal; no inventa lo que nunca se escribió.

## Unir la analítica con el CRM

La analítica sabe qué hizo un **visitante** anónimo; el CRM sabe qué compró una **persona**. Para unirlas hace falta un puente, y son tres:

1. **El identificador del visitante viaja con el formulario.** La cookie de la analítica (en GA4, `client_id`, el identificador que pone al navegador de cada visitante) se manda como campo oculto y se guarda en el prospecto. En los datos del proyecto, el visitante `v-c4a7e210` es Carmen.
2. **El contacto vuelve a la analítica.** GA4 acepta un identificador de usuario (`user_id`, el que tú le mandas) para reconocer a la misma persona en varios aparatos; se manda el identificador del CRM, nunca el correo ni el nombre.
3. **Las ventas ganadas vuelven.** Cuando el CRM registra una venta, se manda a la analítica (por el *Measurement Protocol* de GA4, la puerta con que recibe eventos desde un servidor) como un evento, con el mismo identificador. Así los reportes de campañas pueden ver ventas reales y no solo formularios. Es el mismo mecanismo de las conversiones del lado del servidor, que el capítulo [El píxel](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html) explica con más calma.

Además, los eventos de la analítica se pueden **exportar a la bodega de datos** (*data warehouse*, donde se juntan copias de los sistemas para analizarlas; GA4 lo permite con BigQuery, el almacén de datos de Google), y ahí se cruzan con el CRM, el ERP (el sistema que factura y cobra) y la facturación, sin que ninguna herramienta lo haga sola. El resultado es lo que le interesa a finanzas: cuánto costó cada anuncio y cuánto ganó la venta que trajo.

*Diagrama: **Cómo se unen la analítica y el CRM.** A la izquierda la analítica web, que conoce a un visitante anónimo por una cookie; a la derecha el CRM, que conoce a una persona por su contacto. Tres puentes entre las dos: el identificador del visitante viaja con el formulario, el contacto vuelve como identificador de usuario y las ventas ganadas vuelven como conversiones. Abajo, la bodega de datos recibe los eventos de la analítica, y una advertencia: cada puente exige permiso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html#15-diagrama-5))

Cada puente mueve datos personales, y el permiso que se pidió para el correo no cubre el que se pidió para las cookies de analítica. Las herramientas lo contemplan con un **modo de consentimiento** (*consent mode*): la etiqueta de analítica se entera de lo que la persona aceptó y se ajusta. El mecanismo se explica en [el capítulo del píxel](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html), y el Reglamento General de Protección de Datos (RGPD) y las leyes de la región, en el capítulo [Las leyes en el mundo y en la región](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html) del curso de Protección de datos.

> **Un caso real.** Un operador de fibra hasta la casa (FTTH, *fiber to the home*) de la región pagó una campaña en una red social durante un mes y el reporte del CRM la mostraba como la peor: casi ninguna venta con esa fuente. Revisaron los enlaces y encontraron que los anuncios salían con las etiquetas bien puestas, pero el formulario de contacto de la página no tenía campos ocultos: los UTM llegaban a la página y se quedaban ahí. Las ventas de esa campaña estaban en el CRM como «web» a secas. Poner los campos ocultos fue cosa de una tarde; las ventas del mes anterior no se pudieron reclasificar, porque nadie había guardado de dónde habían venido.

> **En la práctica.** Antes de publicar una campaña, Mariana revisa cuatro cosas: que el enlace salga del catálogo y use el vocabulario cerrado; que la página abra con ese enlace y el panel muestre los UTM; que un formulario de prueba deje la fuente, el medio y la campaña en la ficha del prospecto; y que el identificador del clic (`fbclid`, `gclid`) quede guardado junto a la fecha. Si alguna falla, la campaña espera: arreglarlo después no recupera las visitas que ya pasaron.

Lo que te llevas: **un UTM bien armado viaja del anuncio al formulario y se queda en el prospecto; si no se guarda en la entrada, no se puede recuperar con certeza.**

### Pruébate

- **¿Por qué `Facebook / paid-social` y `facebook / paid_social` salen como dos filas distintas en un reporte?**
  Respuesta: Porque la herramienta distingue mayúsculas y compara letra por letra: para ella son dos valores distintos, aunque para una persona sean lo mismo. Por eso se usa un vocabulario cerrado y todo en minúsculas.
- **¿Por qué no se pone un UTM en un enlace de la propia página?**
  Respuesta: Porque la analítica lee ese UTM como la fuente de la visita y reemplaza la real: quien venía de un anuncio queda registrado como llegado desde ese enlace interno.
- **¿En qué se diferencian el primer toque y el último toque, con Carmen?**
  Respuesta: El primer toque es el anuncio de Facebook que la presentó a la empresa; el último es el de Google, que estaba cuando se decidió. Son dos campañas, y un reporte puede dar el crédito a una o a la otra.
- **Una persona hace clic en un anuncio, mira la página, y vuelve dos días después escribiendo la dirección. ¿Qué hay que haber hecho para no perder el UTM?**
  Respuesta: Haberlo guardado en la primera visita, en el navegador (almacenamiento local o cookie), y mandarlo como campo oculto con el formulario. Si vuelve desde otro aparato, el dato no está y se pierde.
- **¿Por qué el servicio que recibe el formulario debe limpiar los UTM antes de guardarlos?**
  Respuesta: Porque una vez en el CRM, un valor sucio parte los reportes, y no hay quien lo arregle a mano en miles de filas. Arreglarlo en la entrada lo hace una sola vez.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Si el UTM manual y el etiquetado automático de Google Ads dicen cosas distintas, ¿cuál manda en GA4 y cómo se cambia?
   Pista: busca «Google Ads auto-tagging vs manual tagging UTM overwrite».
2. ¿Por qué GA4 usa `utm_id` para unir los costos de las campañas que se importan con sus visitas?
   Pista: busca «GA4 import campaign cost data utm_id».
3. ¿Qué son las cookies de primera y de tercera parte y por qué la analítica con cookies de primera parte sigue funcionando cuando las de tercera desaparecen?
   Pista: busca «first-party vs third-party cookies analytics».
4. ¿Qué registros pueden ayudar a atribuir una visita que llegó sin UTM, y con qué límites?
   Pista: piensa en qué otros registros guardan las visitas (el servidor web, la analítica, el referente) y qué tan fiables son.
5. ¿Qué diferencia hay entre alojar Matomo en servidores propios y usar GA4 en cuanto a quién ve los datos?
   Pista: busca «Matomo self-hosted vs Google Analytics data ownership».

### Para saber más

- [URL builders: recoger datos de campañas con enlaces personalizados, Google Analytics (inglés)](https://support.google.com/analytics/answer/10917952) · referencia
- [Constructor de URL de campañas de Google Analytics (inglés)](https://ga-dev-tools.google/ga4/campaign-url-builder/) · herramienta
- [Campañas y fuentes de tráfico en GA4 (inglés)](https://support.google.com/analytics/answer/11242841) · referencia
- [Eventos clave en GA4 (inglés)](https://support.google.com/analytics/answer/9267568) · referencia
- [Exploración de embudo en GA4 (inglés)](https://support.google.com/analytics/answer/9327974) · referencia
- [Consent mode en sitios web y apps, Google Analytics (inglés)](https://support.google.com/analytics/answer/9976101) · referencia
- [Matomo: guías (inglés)](https://matomo.org/guide/) · referencia
- [Matomo: guía del rastreo con JavaScript para desarrolladores (inglés)](https://developer.matomo.org/guides/tracking-javascript-guide) · referencia
- [Plausible: documentación (inglés)](https://plausible.io/docs) · referencia
- [URLSearchParams, MDN (inglés)](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) · referencia
- [localStorage, MDN (inglés)](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) · referencia
- [Atribución e indicadores](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html) · lectura
