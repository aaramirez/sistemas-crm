---
titulo: "Atribución e indicadores: qué vendió y cuánto costó"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 17 de 21"
url: https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Atribución e indicadores: qué vendió y cuánto costó

*Meta dice que vendió 74 instalaciones, Google dice 37 y TikTok 22; en el CRM hay 116 ventas con algún anuncio de por medio. Este capítulo explica quién se lleva el crédito de una venta, por qué las cuentas de las plataformas no cuadran con las del negocio y cómo se define un indicador para que una empresa tenga un solo número.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html.

Este capítulo resuelve el problema que Mariana Lozano, la jefa de marketing de Fibra Ejemplo, tiene cada fin de mes: el **CRM** (*Customer Relationship Management*, el sistema que guarda a cada cliente) sabe cuántos clientes entraron y por dónde llegaron, y el **ERP** (*Enterprise Resource Planning*, el que cobra y factura) sabe cuánto pagaron, pero ninguno de los reportes de anuncios coincide con él, ni entre sí. Aquí se decide quién se lleva el crédito de cada venta y cómo se mide lo que costó.

Es el cierre de noviembre de 2026. Mariana abre tres pestañas. En el Administrador de anuncios de Meta, la plataforma de Facebook e Instagram, ve 74 instalaciones. En la cuenta de Google ve 37. En la de TikTok, 22. Suma: 133. Después abre el CRM y filtra las ventas ganadas del año que tuvieron al menos un toque de esas tres plataformas: son 116. Las demás plataformas no mienten, pero cada una cuenta a su manera, y las tres cuentan **la misma venta**. En este capítulo vas a ver por qué, cómo se reparte el crédito con cada modelo y cuántos dólares cuesta cada cliente según quién lo cuente.

> **Imagínalo así.** En un partido de fútbol, el gol lo mete un delantero, pero antes lo recuperó un volante, lo pasó un lateral y lo preparó otro con un pase largo. ¿A quién se le anota el gol? El marcador dice «gol de Pérez» y el periodista dice «fue una jugada de cuatro». Los dos tienen razón, porque responden preguntas distintas. En la publicidad pasa igual: el que remata (la búsqueda de Google antes de contratar) se lleva el marcador, el que recuperó la pelota (el anuncio que despertó el interés) casi nunca sale en la crónica, y el que dio el pase (la llamada, el volante, el mensaje de un vecino) no aparece en ningún reporte de anuncios. Decidir a quién se le cuenta el gol es lo que hace un modelo de atribución.

## Los toques de una venta: el recorrido de Carmen

Un **toque** (*touchpoint*, punto de contacto) es cada vez que un prospecto se cruza con la empresa antes de comprar: un anuncio, una búsqueda, una llamada, un volante, un mensaje de WhatsApp. La **atribución** (*attribution*) es la regla que reparte el crédito de una venta entre esos toques. El [capítulo 15](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html) mostró cómo se guardan el primer y el último toque en el prospecto; aquí se usan todos.

Carmen Díaz es el ejemplo de todo el curso. El sábado 15 de noviembre de 2025, a las 21:12, ve en Facebook el anuncio de lanzamiento de Las Acacias, hace clic y deja su correo: nace el prospecto `OP-10412`. El jueves 20 de noviembre llama a Contacto Uno para preguntar la fecha de instalación. El miércoles 3 de diciembre, a las 20:04, busca en Google, entra por un anuncio de búsqueda y contrata Hogar 500 + Voz con la promoción web: la venta `OP-10413` se gana a las 20:05, por US$ 52,00 al mes. El viernes 5 de diciembre, a las 11:05, el servicio queda activo.

Tres toques, una venta. En `datos/toques.csv` del proyecto `crm-ejemplo` están así:

| Momento | Canal | Qué fue |
|---|---|---|
| sáb 15-11-2025 21:12 | `facebook` | el anuncio `acacias-lanzamiento-2025-11` |
| jue 20-11-2025 10:32 | `llamada` | la llamada a Contacto Uno |
| mié 3-12-2025 20:04 | `google` | el anuncio de búsqueda `promo-web-2025-12` |

¿A quién se le anota la venta de Carmen? La respuesta depende del modelo, y ese es el tema de la sección siguiente.

## Modelos de atribución: primer toque, último toque, lineal, por decaimiento y basado en datos

Un **modelo de atribución** (*attribution model*) es una fórmula que reparte el 100 % de una venta entre los toques que la precedieron. Los cuatro clásicos caben en una línea cada uno.

- **Primer toque** (*first touch*): todo el crédito es del primero. Premia a quien despertó el interés, y en el ejemplo es Facebook.
- **Último toque** (*last touch*): todo el crédito es del último antes de comprar. Premia a quien cerró, y aquí es Google. Es el que usan por omisión muchos reportes, porque es el más fácil de calcular: basta guardar uno.
- **Lineal** (*linear*): el crédito se reparte por igual. Con tres toques, un tercio a cada uno. Reconoce que todos ayudaron, aunque no pesaron lo mismo.
- **Por decaimiento** (*time decay*): cada toque pesa más cuanto más cerca está de la compra. Se define con una **vida media** (*half-life*): el peso se reduce a la mitad cada cierto número de días. Con 7 días, un toque de hace 14 días pesa la cuarta parte que uno de hoy.

*Diagrama: **El recorrido de Carmen repartido de cuatro maneras.** Arriba, una línea de tiempo con tres círculos: el anuncio de Facebook del sábado 15 de noviembre a las 21:12, la llamada a Contacto Uno del jueves 20 y la búsqueda de Google del miércoles 3 de diciembre a las 20:04, que termina en la venta de US$ 52,00 al mes. Debajo, una fila por modelo y, en cada columna, una barra con la parte de la venta que se lleva ese toque. Primer toque: 100 % a Facebook. Último toque: 100 % a Google. Lineal: 33 % a cada uno. Decaimiento con vida media de 7 días: 12 % a Facebook, 19 % a la llamada y 70 % a Google. La venta es la misma en las cuatro filas; cambia quién se lleva el crédito.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-diagrama-1))

Hay un quinto modelo, el **basado en datos** (*data-driven*), que no se calcula con una regla escrita a mano. Un algoritmo compara los recorridos que terminaron en venta con los que no y estima cuánto cambia la probabilidad de comprar cuando un toque está presente o ausente; el crédito de cada toque es esa diferencia. Necesita muchos recorridos con y sin venta, por eso solo existe dentro de las plataformas que ven miles de ellos. Es el que ofrece hoy Google Analytics 4: según su ayuda oficial, consultada en diciembre de 2026, los modelos disponibles son el basado en datos, el último clic pagado y orgánico, y el último clic de los canales pagados de Google; el primer clic, el lineal, el de decaimiento y el basado en posición dejaron de estar disponibles en noviembre de 2023. Una empresa pequeña, con 257 ventas al año, no tiene datos para entrenar un modelo así, y por eso en el proyecto se calculan los otros cuatro.

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

El script `cap17/atribucion.py` carga las 257 ventas ganadas del año (233 clientes nuevos y 24 ventas de mejora o cruzadas a clientes que ya existían), une cada una con sus toques y agrega una columna por modelo. La parte central son cuatro líneas:

```
t["primer"] = (t.groupby("op_id").cumcount() == 0).astype(float)
t["ultimo"] = (t.groupby("op_id").cumcount(ascending=False) == 0).astype(float)
t["lineal"] = 1 / t.groupby("op_id").canal.transform("size")
w = 0.5 ** (t.dias / vida_media)                       # cada «vida media» pesa la mitad
t["decaimiento"] = w / w.groupby(t.op_id).transform("sum")
```

Cada columna suma 1 por venta, así que sumar por canal da las ventas que se lleva cada canal. Un modelo de atribución es una operación de agrupar y sumar; lo difícil es elegir cuál.

> **Laboratorio interactivo: ¿Quién se lleva el crédito?**
>
> Diez recorridos reales de Fibra Ejemplo, entre ellos el de Carmen y el de Elena, y después las 257 ventas del año. Cambia el modelo de atribución y mira cómo se reparten las ventas entre Facebook, Google, WhatsApp, los volantes y el resto. La marca negra de cada barra es el crédito con último toque, el modelo más usado: mira qué canales suben y cuáles bajan cuando lo dejas.
>
> Los recorridos salen de `datos/toques.csv`: cada venta ganada con sus puntos de contacto y los días que faltaban para ganar. El decaimiento pesa cada toque con 0,5 elevado a (días ÷ vida media). Con diez recorridos, el crédito se mide en ventas de esa lista; con las 257, en ventas del año.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-lab-1

### Práctica (en la terminal): Reparte las 257 ventas con cuatro modelos y calcula el costo por canal

Vas a calcular con `pandas` (una biblioteca de Python para trabajar con tablas) el crédito de cada canal con el primer toque, el último, el lineal y el decaimiento, y el costo de adquisición de cada canal con cada modelo. Necesitas el proyecto `crm-ejemplo` con el entorno virtual activado (la instalación está en el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html)); esta práctica lee los CSV de `datos/`, así que no hace falta levantar nada. Los comandos van desde la carpeta `crm-ejemplo`.

```
python -m cap17.atribucion
python -m cap17.atribucion --vida-media 3
```

El gasto por canal no está en el CRM: el proyecto trae `cap17/gasto_canal.csv` con cifras **inventadas** (por ejemplo, US$ 2.600 en Facebook y US$ 2.900 en búsqueda de Google), porque lo que cuesta un anuncio vive en la plataforma, no en la ficha del cliente.

1. Compara las columnas `primer` y `ultimo`: mira qué canales suben y cuáles bajan.
2. Mira la tabla de costo de adquisición: cuánto cambia el de TikTok y el de Google según el modelo.
3. Repite con `--vida-media 3` y mira qué canal cambia con un decaimiento más brusco.

**Qué observar:** el canal `directo` (quien escribe la dirección o llama sin que nada lo haya traído) pasa de 18 ventas con primer toque a 34 con último: es el lugar donde cae la gente que ya decidió. El `referido` hace lo contrario: 31 ventas con primer toque y 13 con último, porque suele abrir el recorrido y no cerrarlo. TikTok baja de 20 a 9 y su costo por venta sube de US$ 40,0 a US$ 88,9 según se mire el principio o el final del recorrido; en cambio la venta puerta a puerta queda en 25 con los cuatro modelos, porque casi nunca comparte recorrido con otro canal. Con el modelo lineal, Facebook se lleva 34,8 ventas y Google 23,7; Google cuesta alrededor de un 60 % más por venta que Facebook con cualquiera de los cuatro modelos (entre US$ 111,5 y US$ 123,2 contra US$ 68,4 a US$ 76,7): el modelo mueve el número, pero no cambia la conclusión. Con `--vida-media 3`, el decaimiento pesa más lo reciente: Google pasa de 23,5 a 24,5 ventas, TikTok baja de 10,8 a 9,1 y el referido de 16,5 a 14,6. Los costos son de ejemplo, pero el método es el que se usa con los números reales.

## Por qué la suma de las plataformas da más que las ventas

Volvamos a Mariana y sus tres pestañas. Cada plataforma de anuncios solo ve **sus** toques: Meta ve los clics y las visitas que pasaron por Facebook e Instagram, Google ve los que pasaron por su buscador, TikTok los suyos. Ninguna ve a las demás, ni la llamada, ni el volante. Y cada una aplica una regla generosa a su favor: si el cliente tuvo un toque suyo dentro de su **ventana de atribución** (*attribution window*, los días hacia atrás en los que se adjudica una conversión), la venta es de ella, completa. Que otra plataforma haga lo mismo con la misma venta no es un error de cuenta: es cómo está diseñado el sistema.

La venta de Carmen lo muestra mejor que cualquier tabla. Su instalación del viernes 5 de diciembre, de US$ 52,00 al mes, vuelve a Meta por la **API** de conversiones (*Application Programming Interface*, la puerta por la que un programa habla con otro; el [capítulo 16](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html) explica cómo) con la cookie `_fbc`, la que guarda el clic del anuncio, que se guardó con su primer clic. Meta ve un clic de Facebook y una conversión: «fue mía». Google ve el `gclid` (*Google click identifier*, el identificador de ese clic) del anuncio de búsqueda del 3 de diciembre y su conversión: «fue mía». Cada reporte, por separado, es verdadero. Juntos, cuentan dos ventas donde hubo una.

*Diagrama: **Una venta, dos reclamos.** Arriba, la venta de Carmen (US$ 52,00 al mes, pedido `PC-48213`, servicio activo el viernes 5 a las 11:05) con tres flechas: una a Meta, que dice «fue mía» porque recibe la conversión por la API con la `_fbc` de su primer clic; una a Google, que dice «fue mía» porque la liga a su clic del 3 de diciembre; y una al CRM y al ERP, que la cuentan una sola vez. Abajo, las barras de todo el año con los datos del proyecto: Meta reclama 74 ventas, Google 37 y TikTok 22, que suman 133; las ventas reales con algún toque pagado son 116, así que 17 se cuentan dos veces; las ventas ganadas del año son 257.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-diagrama-2))

Con los datos del proyecto la cuenta es exacta. De las 257 ventas ganadas, 116 tuvieron algún toque de Facebook, Instagram, Google o TikTok. Meta se adjudica 74 (suma Facebook e Instagram, que comparten cuenta publicitaria), Google 37 y TikTok 22: 133 en total, 17 más que las ventas reales. Y eso sin ponerle límite de días a la ventana. En los datos del proyecto, los toques pagados ocurren casi siempre más de una semana antes de ganar: con una ventana de 7 días las plataformas reclaman apenas 3 ventas; con 28 días, 113 sobre 103 ventas reales, y con 45 días, 132 sobre 115. Cuanto más larga la ventana, más reclamos y más reclamos repetidos. Esos días se miden hasta ganar la venta (el toque de Facebook de Carmen está a 18); la conversión que se envía a la plataforma es la instalación, que llega unos 2 días después, así que con ella cada toque queda 2 días más lejos.

Un detalle de 2026 que conviene saber: según el aviso del 16 de octubre de 2025 en el sitio para desarrolladores de Meta, desde el 12 de enero de 2026 su API de informes ya no devuelve las ventanas de 7 y 28 días después de ver el anuncio sin hacer clic (`7d_view` y `28d_view`, la atribución *view-through*, «por ver»); la de 1 día (`1d_view`) sigue. Qué ventanas ofrece tu cuenta hoy se comprueba en su Administrador de anuncios, no en un curso: las reglas cambian de un año a otro.

Los reportes de anuncios resumen esta cuenta en el **ROAS** (*return on ad spend*, retorno de la inversión publicitaria): el ingreso que la plataforma se adjudica dividido entre lo que se gastó en ella. Si se adjudica ventas de más, el ROAS sale inflado.

> **Laboratorio interactivo: El ROAS de la plataforma frente al del CRM**
>
> Las 257 ventas del año con sus toques. Mueve la ventana de atribución de las plataformas y mira cuántas ventas reclama cada una, cuántas se cuentan dos veces y qué ROAS reporta frente al que sale del CRM con el modelo que elijas. Busca la venta de Carmen: ¿a partir de cuántos días la reclaman Meta y Google a la vez?
>
> Las 257 ventas ganadas y sus toques salen de `datos/toques.csv`; el ingreso es el monto mensual por 12 (primer año). El gasto por plataforma es de ejemplo (`cap17/gasto_canal.csv`): Meta US$ 3.700 (Facebook e Instagram), Google US$ 2.900 y TikTok US$ 800. La plataforma se adjudica toda venta en la que tuvo un toque dentro de la ventana, sin mirar quién más participó. Los días de la ventana se miden hasta ganar la venta; la conversión que se envía a la plataforma es la instalación, unos 2 días después, así que con ella cada toque queda 2 días más lejos.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-lab-2

## Cerrar el ciclo: el ingreso real sale del CRM y del ERP, no de la plataforma

La salida de este laberinto es dejar de preguntarle a la plataforma cuánto vendió y empezar a preguntárselo al negocio. El ingreso real es el que cobra el ERP (el sistema que lleva el pedido, la factura y el pago) y el que el CRM sabe a qué prospecto, a qué campaña y a qué toques pertenece. A esto se le llama **cerrar el ciclo** (*closing the loop*): el recorrido empieza en el anuncio y termina en el pago, y alguien tiene que haber guardado el camino completo.

*Diagrama: **Cerrar el ciclo, paso a paso.** Cinco participantes: la plataforma de anuncios, el sitio web con su píxel, el CRM, el ERP y el tablero de indicadores. ① El sábado 15 de noviembre a las 21:12, Carmen hace clic en el anuncio de Facebook y llega al sitio con las etiquetas **UTM** (*Urchin Tracking Module*, las que arman la campaña) y el `fbclid` (*Facebook click identifier*, el identificador de ese clic). ② El formulario crea el prospecto `OP-10412` con su fuente y su primer toque. ③ El miércoles 3 de diciembre se gana la venta `OP-10413` y el CRM pide el pedido `PC-48213` al ERP. ④ El viernes 5 a las 11:05, el ERP avisa que el servicio quedó activo. ⑤ El CRM devuelve a la plataforma la conversión fuera de línea, `Purchase` por 52,00 dólares (flecha punteada). ⑥ El CRM y el ERP alimentan el tablero con el ingreso real y la atribución propia.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-diagrama-3))

Cerrar el ciclo exige tres cosas, y las tres ya están construidas en el curso. La primera, guardar el recorrido: las etiquetas UTM y los identificadores de clic (`fbclid` y `gclid`) en el prospecto (el [capítulo 15](https://aaramirez.github.io/sistemas-crm/15-utm-y-analitica-web.html)) y todos los toques, no solo el primero y el último. La segunda, que la venta ganada vuelva a la plataforma, para que sus algoritmos aprendan de ventas reales y no solo de formularios (el [capítulo 16](https://aaramirez.github.io/sistemas-crm/16-el-pixel.html)). La tercera, medir el ingreso con el pago del ERP y no con el valor que dice la plataforma. Una **conversión** (*conversion*, el hecho que se quiere medir: un formulario, una venta, una instalación) que se reporta por un formulario es una intención; la que se reporta por una instalación activa y una primera factura es un cliente.

En cualquier empresa que venda algo de alto valor y larga decisión, el ciclo es el mismo: una empresa de paneles solares cuenta la venta cuando se firma el contrato y se instala el primer panel, no cuando se llena el formulario de cotización; una aseguradora, cuando se paga la primera prima; una escuela de cursos, cuando el alumno entra a la primera clase. El número que se muestra al gerente es el último eslabón.

## Incrementalidad: grupos de control geográficos y modelos de mezcla de medios en una línea

Hasta aquí, todos los modelos reparten el crédito de ventas que ocurrieron. Ninguno responde la pregunta de fondo: **¿habría vendido igual sin el anuncio?** Un cliente que escribió «Fibra Ejemplo» en Google y entró por el anuncio de la marca ya había decidido antes. El último toque le da crédito al anuncio, pero la venta existía sin él. La **incrementalidad** (*incrementality*) es la venta que ocurre **gracias** a la acción y no habría ocurrido sin ella.

La forma de medirla es la del [capítulo 13](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html): un grupo de control. Con anuncios se hace por geografía: se reparten al azar las 32 manzanas de Las Acacias, en 16 con anuncios y 16 sin ellos, durante un mes. La diferencia de ventas entre los dos grupos es lo que los anuncios sumaron de verdad. Un **modelo de mezcla de medios** (*marketing mix model*, MMM) hace algo parecido con estadística sobre las series de gasto y ventas de muchas semanas, sin mirar a ningún cliente en particular; existen proyectos abiertos como Meridian, de Google, y Robyn, de Meta.

*Diagrama: **Una prueba de incrementalidad por manzanas, con números inventados para dibujar la idea.** A la izquierda, las 32 manzanas de Las Acacias como una cuadrícula: 16 coloreadas reciben anuncios y 16 en blanco son el grupo de control, repartidas al azar. A la derecha, dos barras: en un mes, las manzanas con anuncios contratan 14 hogares por cada 100 y las manzanas sin anuncios, 11. La diferencia, 3 por cada 100, es lo que los anuncios sumaron de verdad. La plataforma se habría adjudicado las 14; la prueba dice que solo 3 son de los anuncios y que las otras 11 habrían llegado igual.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-diagrama-4))

La atribución y la incrementalidad no compiten: la atribución sirve para el trabajo de cada día, porque cuesta poco y se calcula con lo que ya hay; la incrementalidad sirve para decisiones grandes (quitar o duplicar un presupuesto), porque cuesta más y responde de verdad. Cuando una y otra discrepan, gana la prueba.

## Indicadores de marketing y ventas

Con la atribución resuelta, falta nombrar los números que se miran a diario. Todos salen de la misma cadena: se gasta, llegan prospectos, algunos se califican, unos pocos compran y pagan.

- **Costo por prospecto** (*cost per lead*, CPL): gasto ÷ prospectos que llegaron. Mide cuánto cuesta que alguien levante la mano.
- **Costo de adquisición de clientes** (*customer acquisition cost*, **CAC**): gasto ÷ clientes nuevos. Mide cuánto cuesta que alguien compre.
- **Retorno de la inversión publicitaria** (*return on ad spend*, **ROAS**): ingreso ÷ gasto en anuncios. Un ROAS de 10 significa US$ 10 de ingreso por cada dólar gastado; no es ganancia, porque el ingreso no descuenta el costo de dar el servicio. El 10,8 de la figura de abajo usa los US$ 11.370 de gasto total de captación, que incluye volantes, comisiones y correo además de los anuncios: es un «ROAS sobre el gasto total de captación», no el de las plataformas.
- **Tasa de cierre** (*win rate*): ganadas ÷ (ganadas + perdidas). Ya la vio el [capítulo 06](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html) por etapa.
- **Ciclo de venta** (*sales cycle*): días desde que nace el prospecto hasta que se gana. La mediana de las ventas nuevas de Fibra Ejemplo es de 15 días.

*Diagrama: **La cadena de indicadores con los datos del proyecto.** Arriba, cinco cajas unidas por flechas: el gasto de ejemplo de US$ 11.370, 1.174 prospectos, 678 calificados, 233 clientes nuevos y US$ 122.604 de ingreso del primer año. Debajo de cada flecha, el indicador que la mide: costo por prospecto de US$ 9,7; calificación del 57,8 %; tasa de cierre del 27,6 %; ROAS sobre el gasto total de captación de 10,8. Más abajo, el CAC de US$ 48,8 por cliente nuevo y el ciclo de venta de 15 días. En la fila de abajo, los indicadores de entrega, servicio y cliente: 5 días de la venta a la activación, 10,0 % de primeras respuestas fuera de plazo y 13,7 % de abandono.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-diagrama-5))

Dos precisiones evitan los errores más comunes. La primera: **un indicador por canal no se mira solo**. En la práctica anterior (y en `python -m cap17.atribucion`), Google tiene un costo por prospecto de US$ 21,5 contra US$ 15,3 de Facebook, y un costo por venta de US$ 122,5 contra US$ 74,6 con el modelo lineal: el canal más caro por prospecto también lo es por venta, pero la brecha crece porque convierte peor. Mirar solo el costo por prospecto habría escondido la mitad de la historia. La segunda: **el gasto total ÷ clientes nuevos (US$ 48,8) y el gasto total ÷ ventas atribuidas (US$ 44,2, con las 257 ventas) no coinciden**, porque el segundo cuenta también las 24 ventas de mejora. Los dos son legítimos; solo hay que decir cuál es cuál.

## Indicadores de entrega, servicio y cliente

El marketing termina cuando el cliente compra, pero el cliente sigue ahí. Los indicadores que siguen mide el CRM con lo que ya sabe de los otros sistemas:

- **Tiempo de la venta a la activación** (*time to activate*): días entre ganar la venta y dejar el servicio funcionando. Mediana en Fibra Ejemplo: 5 días (de 2 a 8), la distancia entre las ventas que el [capítulo 07](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html) sigue y la cuadrilla que las instala.
- **Primera respuesta y SLA cumplidos** (*Service Level Agreement*, acuerdo de nivel de servicio): de los 607 casos del año, 61 (10,0 %) vencieron el plazo de primera respuesta y 58 (9,6 %) el de resolución, con las reglas del [capítulo 09](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html).
- **Retención** (*retention*) y **abandono** (*churn*): de las 233 cuentas del proyecto, 32 se dieron de baja, el 13,7 %; la retención es el complemento, 86,3 %. Pero esa cifra mezcla clientes de 12 meses con clientes de 2: por eso se calcula por **cohorte** (*cohort*), el grupo de clientes que entró el mismo mes, y por ventana, por ejemplo «cuántos siguen a los 90 días».

La conexión con la atribución es la que le da sentido a todo: un canal que trae muchos clientes que se dan de baja en seis meses no es barato, aunque su CAC lo parezca. El [capítulo 18](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html) calcula cuánto vale cada cliente, y con eso se corrige el CAC: lo que importa es cuánto vale lo que se compró frente a lo que costó conseguirlo.

## Definir el indicador una vez: fórmula, filtro, fecha de corte y dueño

El peor enemigo de los indicadores no es el cálculo, sino la definición. La tasa de cierre de Fibra Ejemplo a fines de noviembre de 2026 es 27,6 % si la calcula Ciro Bermúdez, el gerente comercial: 233 ganadas entre 844 cerradas. Es 19,8 % si la calcula Mariana: las mismas 233 entre los 1.174 prospectos que llegaron, abiertos incluidos. Y es 49,6 % si la calcula Victoria Solís, la analista de datos: 233 entre los 470 calificados que ya cerraron, quitando los que se perdieron por no responder o por dato inválido. Ninguno se equivocó. Cada uno respondió una pregunta distinta con el mismo nombre.

> **Laboratorio interactivo: Un indicador, tres números**
>
> La tasa de cierre de las ventas nuevas de Fibra Ejemplo con tres opciones de denominador, un filtro y tres maneras de elegir el período. Pulsa el nombre de cada personaje para ver su definición y después combina las opciones tú: mira por qué cada gerente de la sala tiene una cifra distinta y cuánto cambia el número cuando se cuenta por el mes de cierre o por el mes de creación.
>
> Ventas nuevas de Fibra Ejemplo al 30 de noviembre de 2026: 1.174 llegaron, 233 se ganaron, 611 se perdieron y 330 siguen abiertas (las 24 ventas de mejora a clientes que ya existían no cuentan). «Calificado» es haber pasado por esa etapa según el historial. Cada número es correcto para su definición: ninguno está mal calculado.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-lab-3

La solución es una **ficha del indicador**, un documento de una página que se escribe una vez y se publica antes de medir. Lleva cinco partes (en la figura de abajo son siete renglones, porque «nombre y fórmula» son dos y se agrega el resultado, que sale de aplicar la ficha).

1. **Nombre y fórmula**, con el numerador y el denominador dichos con palabras.
2. **Filtro**: qué entra y qué no (por ejemplo, ventas nuevas y no las de mejora a clientes que ya existen; sin los prospectos con dato inválido).
3. **Desglose**: por qué se puede abrir el número (canal, zona, vendedor).
4. **Fecha de corte y regla de madurez**: hasta cuándo se mide y cuándo un prospecto cuenta como no ganado. La tasa «por mes de creación» de septiembre a noviembre es de solo 8,2 % si se incluyen los abiertos, porque todavía no maduraron.
5. **Dueño**: la persona que responde por la definición y aprueba un cambio.

*Diagrama: **Tres cuentas, una ficha.** A la izquierda, las tres cuentas de la tasa de cierre: Ciro, con las ganadas entre las ganadas y las perdidas, obtiene 27,6 %; Mariana, con todos los que llegaron, 19,8 %; Victoria, con los calificados que ya cerraron y sin los perdidos por falta de respuesta o dato inválido, 49,6 %. A la derecha, la ficha del indicador con siete renglones: nombre, fórmula, filtro, desglose, fecha de corte, dueño y resultado de 27,6 % (233 entre 844). Los otros números no desaparecen: pasan a llamarse «cierre sobre todo lo que llegó» y «cierre de calificados».* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/17-atribucion-e-indicadores.html#17-diagrama-6))

Dónde vive la definición depende de la empresa. En una empresa pequeña puede ser una consulta guardada en el propio CRM o una hoja con las fórmulas escritas. En una grande vive en la **bodega de datos** (*data warehouse*), donde se calcula una sola vez y todos los tableros la leen; ese diseño se explica en el curso [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/). Lo que no puede pasar es que cada tablero haga su propia cuenta.

### Práctica (en la terminal): Lo que reclama cada plataforma, y el recorrido de Carmen toque por toque

Vas a contar con `pandas` cuántas ventas se adjudica cada plataforma con los toques de las 257 ventas, a comparar la suma con las ventas reales y a mirar el reparto del crédito de la venta de Carmen con cada modelo. Necesitas el proyecto `crm-ejemplo` con el entorno virtual activado (la instalación está en el [capítulo 01](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html)). Los comandos van desde la carpeta `crm-ejemplo`.

```
python -m cap17.atribucion --plataformas
python -m cap17.atribucion --op OP-10413
python -m cap17.atribucion --op OP-11039
```

1. Mira cuántas ventas reclama cada plataforma, la suma, y cuántas se cuentan dos veces.
2. Abre la venta de Carmen (`OP-10413`): lee los días que faltaban para ganar en cada toque y compara las columnas de los cuatro modelos.
3. Abre la venta de Elena (`OP-11039`, la campaña «Sube a 500» por WhatsApp): mira qué reparten los modelos cuando solo hay un toque.

**Qué observar:** el script reclama 74 ventas para Meta, 37 para Google y 22 para TikTok: 133 contra 116 ventas reales con algún toque pagado, 17 contadas dos veces, sin límite de ventana. Carmen tiene tres toques: Facebook a 18 días de ganar la venta (con la instalación del 5 de diciembre, la conversión que se envía, serían 20), la llamada a 13,4 y Google a 0. Con primer toque todo es de Facebook; con último, de Google; con el lineal, 0,33 a cada uno; con el decaimiento de 7 días, 0,12 a Facebook, 0,19 a la llamada y 0,70 a Google. Su ingreso del primer año es US$ 624,00 (52 por 12) y es un solo ingreso: los tres reparten 1,00 entre todos. Elena, con un solo toque, tiene el mismo resultado en los cuatro modelos: cuando solo hay un toque, el modelo no importa. Si repites con otra venta, el patrón es el mismo: los modelos solo discrepan donde hay más de un toque.

> **Un caso real.** Un operador FTTH de la región gastaba buena parte de su presupuesto en anuncios de búsqueda de su propia marca, porque el último toque de muchas ventas era justamente esa búsqueda y el reporte mostraba el costo más bajo por venta de todos los canales. Durante un mes apagó esos anuncios en la mitad de las zonas, elegidas al azar, y comparó las ventas. Las zonas sin anuncios vendieron casi lo mismo: la gente que escribía el nombre de la empresa ya había decidido y entraba igual por el resultado normal del buscador. El dinero se movió a anuncios de despertar interés, que en el reporte de último toque parecían caros pero traían clientes que antes no existían. La lección: el reporte decía dónde se cobraba el crédito, y la prueba dijo dónde se sumaba venta.

> **En la práctica.** Un operador FTTH de la región tenía tres gerentes con tres cifras de «tasa de cierre» y pasó dos reuniones seguidas discutiendo cuál era la correcta. La solución no fue elegir la mejor, sino publicar la ficha del indicador con el denominador, el filtro, la fecha de corte y el dueño, y renombrar los otros números como indicadores distintos. Desde entonces cada tablero lee la misma consulta; el tiempo de discusión pasó a gastarse en qué hacer con el número.

Lo que te llevas: **la atribución es un modelo, no un hecho; el dinero real se cuenta en el CRM y en el ERP.**

### Pruébate

- **¿Qué toque se lleva el crédito de la venta de Carmen con el primer toque, con el último y con el lineal?**
  Respuesta: Con el primer toque, el anuncio de Facebook del 15 de noviembre; con el último, el anuncio de búsqueda de Google del 3 de diciembre; con el lineal, un tercio a cada uno: Facebook, la llamada y Google.
- **¿Por qué cada plataforma de anuncios dice que la venta fue suya?**
  Respuesta: Porque solo ve sus propios toques y se adjudica toda venta que tuvo uno dentro de su ventana, sin saber de las demás ni restarles nada; por eso la suma de los reclamos (133) supera a las ventas reales (116).
- **¿Cuál es la diferencia entre atribuir una venta y medir la incrementalidad?**
  Respuesta: Atribuir reparte el crédito de ventas que ocurrieron; medir la incrementalidad pregunta si habrían ocurrido sin la acción, y se responde con un grupo de control (por ejemplo, manzanas sin anuncios).
- **¿De dónde sale el ingreso con el que se calcula un ROAS creíble?**
  Respuesta: Del CRM, que sabe a qué toques pertenece cada venta, y del ERP, que cobra; no del valor de conversión que informa la plataforma de anuncios.
- **¿Qué significa un ROAS de 10? ¿Es ganancia?**
  Respuesta: Que por cada dólar gastado en anuncios entraron diez de ingreso. No es ganancia: el ingreso no descuenta el costo de instalar y dar el servicio.
- **Tres personas calculan la tasa de cierre y obtienen 27,6 %, 19,8 % y 49,6 %. ¿Quién se equivocó?**
  Respuesta: Ninguna: cada una usó un denominador y un filtro distintos. Se resuelve con una ficha del indicador con fórmula, filtro, fecha de corte y dueño, escrita antes de medir.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor de Shapley y cómo se usa para repartir el crédito de una venta entre los toques?
   Pista: busca «Shapley value multi-touch attribution».
2. ¿Qué es una cadena de Markov en atribución y qué es el «efecto de remoción» de un canal?
   Pista: busca «Markov chain attribution removal effect».
3. ¿Por qué se discute tanto la atribución *view-through*?
   Pista: busca «view-through conversions debate».
4. ¿Cuántas semanas de datos se recomiendan como mínimo para entrenar un modelo de mezcla de medios?
   Pista: busca «marketing mix modeling minimum weeks of data».
5. ¿Qué es la ley de Goodhart y qué le pasa a un indicador cuando se vuelve una meta?
   Pista: busca «Goodhart's law metrics».

### Para saber más

- [Modelos de atribución en Google Analytics 4 (ayuda oficial)](https://support.google.com/analytics/answer/10596866) · lectura
- [Cambios en las ventanas de atribución de la API de Insights de Meta (16 de octubre de 2025, inglés)](https://developers.facebook.com/blog/post/2025/10/16/ads-insights-api-metric-availability-updates/) · lectura
- [Meridian: modelo de mezcla de medios de código abierto de Google](https://developers.google.com/meridian) · lectura
- [Robyn: modelo de mezcla de medios de código abierto de Meta (inglés)](https://github.com/facebookexperimental/Robyn) · referencia
- [pandas: groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html) · referencia
