---
titulo: "Oportunidades, embudo y pronóstico de ventas"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 06 de 21"
url: https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Oportunidades, embudo y pronóstico de ventas

*Cada semana alguien le pregunta a Ciro cuánto va a vender Fibra Ejemplo este mes, y la respuesta sale de sumar las oportunidades abiertas por una probabilidad que alguien escribió hace un año. Este capítulo mide el embudo de verdad con los datos del proyecto, muestra qué etapas están infladas, por qué una sola venta puede ser la quinta parte del pronóstico y cómo se corrige con la historia en lugar de con más optimismo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html.

El problema del **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) de Fibra Ejemplo que resuelve este capítulo es una pregunta corta con una respuesta difícil: ¿cuánto vamos a vender? Ciro Bermúdez, el gerente comercial, abre el CRM el lunes 30 de noviembre de 2026 y ve 330 **oportunidades** (*opportunities*) abiertas y un pronóstico de US$4.783,20 al mes en mensualidades nuevas. En octubre se ganaron US$737,00. Algo no cuadra, y para saber qué hay que mirar adentro: cómo se mueve una oportunidad de etapa en etapa, qué se pierde y por qué, y qué dice la historia que el optimismo no dice.

En el capítulo anterior, [la demanda sin cobertura](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html), vimos qué se hace con quien no se puede atender; aquí seguimos a quien sí. De cómo entra un interesado ya se ocupó [el capítulo de prospectos](https://aaramirez.github.io/sistemas-crm/03-prospectos.html), y de qué pasa con la venta ganada, [el de la entrega](https://aaramirez.github.io/sistemas-crm/07-de-la-venta-a-la-activacion.html).

> **Imagínalo así.** Imagina un embudo de cocina por el que echas arroz mezclado con piedritas. Entra mucho por arriba, sale poco por abajo, y lo que te importa no es cuánto entró sino **dónde se quedó cada cosa**: si las piedritas se atoran en la boca, es un problema de lo que echas; si el arroz se atora en el cuello, es un problema del embudo. Un vendedor mira lo mismo: de cada diez interesados que entran, cuántos pasan a cada etapa y dónde se quedan los que no llegan. Un **embudo de ventas** (*sales funnel*, o *pipeline*, la tubería) es ese recorrido dibujado con números, y lo que enseña es dónde hay que arreglar.

Así se ve el de Fibra Ejemplo, con los datos del proyecto `crm-ejemplo`: las **ventas nuevas** de Las Acacias y sus vecinos entre noviembre de 2025 y el 30 de noviembre de 2026. (Las ventas adicionales, como «+ TV» o «Sube a 500», nacen ya dentro de una cuenta y no pasan por este embudo.)

*Diagrama: **El embudo de ventas nuevas de Fibra Ejemplo.** A la izquierda, cuatro etapas con barras proporcionales a cuántas oportunidades llegaron: 1.174 a Nuevo, 678 a Calificado, 488 a Factibilidad confirmada, 380 a Propuesta y 233 ganadas. Entre una etapa y la siguiente, el porcentaje que pasa: 58 %, 72 %, 78 % y 61 %. A la derecha, cuántas se pierden en cada etapa (305, 132, 61 y 113) con sus motivos más frecuentes, y cuántas siguen abiertas hoy (191, 58, 47 y 34). Abajo, la tasa de cierre: 233 ganadas entre 844 cerradas, 27,6 %.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-diagrama-1))

Lo primero que muestra la figura es que el embudo no se angosta parejo. De cada 100 que llegan a Nuevo, 26 se pierden ahí mismo, más de la mitad por falta de respuesta, y otras 16 siguen sin moverse: es un problema de la puerta de entrada, no de las ventas. Lo segundo es que Propuesta es la etapa más cara de perder (113 oportunidades con una propuesta hecha), y que ahí no manda la falta de respuesta sino el precio.

## Etapas con criterios de salida, monto, fecha de cierre y cotización

Una **etapa** (*stage*) es un lugar del embudo donde una oportunidad espera hasta que ocurre algo. Fibra Ejemplo usa cuatro etapas abiertas y dos cerradas: Nuevo, Calificado, Factibilidad confirmada y Propuesta, y después Ganada o Perdida. Odoo, Twenty, SuiteCRM, Salesforce, HubSpot, Dynamics 365 y Zoho traen un tablero parecido y cada empresa lo renombra; lo que no cambia es la idea.

Lo que distingue una etapa útil de una decorativa es su **criterio de salida** (*exit criteria*): la condición que se tiene que cumplir para pasar a la siguiente, escrita de forma que se pueda comprobar. Sin criterio, la etapa es una opinión: el vendedor mueve la tarjeta cuando «siente» que avanzó. En el CRM pequeño del curso, los criterios son código, en `crm/reglas.py`:

*Diagrama: **Las puertas entre etapas.** Una cadena de cinco cajas: Nuevo, Calificado, Factibilidad confirmada, Propuesta y Ganada, unidas por flechas con una puerta numerada cada una. Puerta 1 (Nuevo a Calificado): el contacto tiene un correo o un celular. Puerta 2 (a Factibilidad confirmada): la factibilidad de la dirección es «si». Puerta 3 (a Propuesta): otra vez factibilidad «si», que ya significa cobertura y un puerto libre en la caja (capítulo 4), no una condición más. Puerta 4 (a Ganada): el monto mensual es mayor que cero. Desde cada etapa, una flecha punteada baja a Perdida, que siempre exige un motivo. Abajo, una nota: no se puede saltar una etapa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-diagrama-2))

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

La función `puede_pasar` recibe la oportunidad y la etapa a la que se quiere ir, y devuelve si se puede y, si no, el motivo en palabras:

```
def puede_pasar(op, etapa_nueva):
    ...
    if etapa_nueva == "Perdida":
        return (True, "") if op.get("motivo_perdida") else (False, "Para perderla hace falta el motivo de pérdida.")
    if ETAPAS.index(etapa_nueva) != ETAPAS.index(actual) + 1:
        return False, f"Desde «{actual}» solo se pasa a «{ETAPAS[ETAPAS.index(actual) + 1]}» o a «Perdida»."
    if etapa_nueva == "Calificado" and not (op.get("correo") or op.get("celular")):
        return False, "Para calificar hace falta un correo o un celular del contacto."
    if etapa_nueva in ("Factibilidad confirmada", "Propuesta") and op.get("factibilidad") != "si":
        return False, f"No se pasa a «{etapa_nueva}» sin factibilidad confirmada: la dirección debe tener cobertura."
```

La **API** (*Application Programming Interface*, interfaz por la que un programa le pide cosas a otro) la llama en `PUT /oportunidades/{op_id}/etapa` y, si el criterio no se cumple, responde **422** (el código **HTTP** (*Hypertext Transfer Protocol*, el protocolo de la web) de «entendí tu petición, pero no la puedo cumplir») con el motivo. Si el criterio se cumple y la venta se gana, el CRM le avisa al **ERP** (*Enterprise Resource Planning*, el sistema que lleva el pedido, la factura y el inventario). El diagrama de abajo sigue una venta ganada, paso a paso:

*Diagrama: **Qué pasa cuando alguien mueve una oportunidad a Ganada.** Cinco participantes: el vendedor (Tadeo), el CRM, las reglas, la base de datos y el ERP. ① El vendedor manda `PUT /oportunidades/OP-11064/etapa` con la etapa «Ganada». ② El CRM le pregunta a las reglas si se puede. ③ Si no se cumple el criterio, el CRM responde 422 con el motivo y no cambia nada. ④ Si se cumple, el CRM cierra la etapa anterior en el historial y abre «Ganada». ⑤ Guarda una actividad «cambio_etapa» para la línea de tiempo. ⑥ Responde 200 con la oportunidad ya ganada. ⑦ Después de responder, avisa al ERP con el pedido: ahí termina el trabajo del CRM.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-diagrama-3))

Fíjate en la etapa «Factibilidad confirmada»: no existe porque el vendedor lo decida, existe porque el capítulo [de factibilidad](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html) la convirtió en una pregunta que el inventario de red responde. Una oportunidad con factibilidad «no» o «todavía no» **no puede** llegar a Propuesta, y eso es lo que evita prometer lo que no se puede entregar. En otra empresa pasa igual con otra pregunta: el vendedor de paneles solares no cotiza hasta que alguien midió el techo; el de seguros, hasta que la aseguradora aceptó el riesgo; el de muebles, hasta que hay stock o fecha de fabricación.

### Monto, fecha de cierre y cotización

Además de la etapa, toda oportunidad lleva dos datos que alimentan el pronóstico: el **monto** (*amount*), que en Fibra Ejemplo es la mensualidad del producto, y la **fecha de cierre esperada** (*expected close date*). Y lleva una **cotización** (*quote*): el documento con lo que se le ofrece al cliente, sus precios y sus condiciones.

La cotización se arma desde la oportunidad, y el monto de la oportunidad es el de la cotización vigente. Joaquín Jaramillo, la oportunidad `OP-11064`, quiere Hogar 500. Si además pide televisión y Wi-Fi en malla, el precio mensual lo calcula el catálogo (que en un operador vive en el **BSS** (*Business Support Systems*, sistemas de soporte del negocio; [su capítulo del catálogo](https://aaramirez.github.io/bss/04-catalogo-de-productos.html)) y en el ERP; en este proyecto, en `reglas.py`):

```
>>> from crm import reglas
>>> reglas.precio_mensual(500, tv=True, malla=True)
65.0
```

Son US$45,00 del plan, US$12,00 de la televisión y US$8,00 de la malla, con el impuesto incluido. La cotización agrega lo que no es mensualidad: la instalación (US$40,00, gratis si se contrata por la web), la permanencia de 12 meses, y hasta cuándo vale el precio. Si el cliente pide un cambio, se hace una cotización nueva, y la oportunidad conserva la vigente y el historial de las anteriores. La cotización **no es el pedido**: el pedido nace cuando la oportunidad se gana y lo recibe el ERP (el pedido comercial de un operador está en [BSS](https://aaramirez.github.io/bss/05-el-pedido.html)).

## Ganada o perdida: los motivos de pérdida como dato

Una oportunidad abierta no se queda abierta para siempre: termina **ganada** (*won*) o **perdida** (*lost*). Es la parte del CRM que más se descuida, porque ganar se celebra y perder se archiva. Pero cada pérdida con su **motivo de pérdida** (*loss reason*) es la mejor fuente de aprendizaje que tiene el equipo, y es la razón por la que el CRM **exige el motivo** para cerrar como perdida.

Estos son los 611 motivos de las ventas nuevas perdidas de Fibra Ejemplo, y de dónde salen:

| Motivo | Perdidas | Dónde estaban | Qué dice |
|---|---|---|---|
| `sin_respuesta` | 250 | casi todas en Nuevo (181) | Nadie contestó: es velocidad y seguimiento, no producto |
| `precio` | 121 | Calificado, Factibilidad y Propuesta | Vieron el precio y no les cerró |
| `sin_interes` | 67 | todas en Nuevo | Curiosos: la fuente atrae gente que no compra |
| `competencia` | 54 | Calificado, Factibilidad y Propuesta | Eligieron a otro |
| `dato_invalido` | 33 | todas en Nuevo | Un correo o celular que no existe: es calidad de datos |
| `cita_instalacion` | 26 | Factibilidad y Propuesta | No hubo una cita que les sirviera |
| `sin_cobertura` | 26 | Nuevo (24) | Eran demanda sin red: debían ir a la lista de espera |
| `permanencia` | 13 | Propuesta (11) | No quisieron los 12 meses |
| `otro` y `se_mudo` | 21 | Calificado | Los demás |

Cada motivo señala a un responsable distinto. El 41 % se pierde por `sin_respuesta` y eso lo arreglan los plazos de [prospectos](https://aaramirez.github.io/sistemas-crm/03-prospectos.html), no una rebaja; el `precio` es del producto y de la oferta, y de la oferta de recuperación del [capítulo 13](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html); los `dato_invalido` se evitan en el formulario; las `cita_instalacion` son de la agenda de campo, y las 26 `sin_cobertura` son un error de proceso que ya conoces: un «todavía no» que se archivó como «perdida» en lugar de anotarse en [la lista de espera](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html).

Un motivo útil tiene una lista cerrada (el vendedor elige, no escribe), un solo valor, y se puede cambiar de «perdida» a «recuperable» si cambian las condiciones. Uno inútil es un campo de texto libre donde todos escriben «no quiso».

> **Laboratorio interactivo: El kanban de Fibra Ejemplo**
>
> Doce oportunidades reales del proyecto, abiertas al 30 de noviembre de 2026, en un tablero con las seis etapas. Arrastra una tarjeta a otra columna, o elígela con un clic y usa «Pasar a la etapa siguiente» o «Perder» con su motivo. Prueba lo que el CRM rechaza: saltarte una etapa, pasar a Propuesta una oportunidad con factibilidad «todavia_no» o perder sin motivo. Mira cómo cambian la conversión por etapa del tablero (frente a la real) y el pronóstico ponderado.
>
> Las doce tarjetas son oportunidades abiertas del proyecto al 30 de noviembre de 2026 (`datos/oportunidades.csv`), no el embudo completo. Los criterios de salida son los de `crm/reglas.py` (`puede_pasar`) y los rechazos llevan el mismo mensaje que la API (422). Las doce tarjetas ya tienen correo o celular, así que el tablero no repite la puerta de Nuevo a Calificado; las demás puertas sí. Una oportunidad que ya llegó a una etapa cuenta como «llegó» aunque el tablero no la haya visto pasar. La probabilidad por etapa es la configurada (10, 25, 65 y 85 %). La columna «real» es el embudo completo de 1.174 ventas nuevas.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-lab-1

Un tablero así, con una columna por etapa y una tarjeta por oportunidad que se arrastra, se llama **kanban** (*kanban board*), y es la vista con la que casi todos los CRM abren su embudo. Prueba con la tarjeta de **Carmen Diaz**. Es `OP-10412`, el prospecto de Facebook que llegó el sábado 15 de noviembre de 2025: lleva 379 días en «Nuevo» porque cuando contrató, dieciocho días más tarde, el CRM no la reconoció y creó una oportunidad nueva (`OP-10413`, ganada el 3 de diciembre). La primera nunca se cerró: es una oportunidad **zombi** (*zombie*: sigue abierta aunque nadie la trabaja) que cuenta en el pronóstico por US$4,50 al mes (US$45,00 por el 10 % de «Nuevo»). Los duplicados son el tema del [capítulo 2](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html); aquí se ven por sus consecuencias.

## Las cuatro palancas: cuántas, cuántas cierran, de cuánto y en cuánto tiempo

Si el embudo se midió bien, lo que Fibra Ejemplo vende en un período depende de cuatro números, las **cuatro palancas** (*levers*) de un embudo:

1. **Cuántas oportunidades** hay (cuántas cierran de una u otra manera).
2. **La tasa de cierre** (*win rate*): de las que cierran, cuántas se ganan.
3. **El monto medio** de cada venta ganada.
4. **La duración del ciclo de venta** (*sales cycle*), el tiempo desde que nace la oportunidad hasta que se gana, que también se llama **velocidad del embudo** (*pipeline velocity*) cuando se la mide en dinero por día.

*Diagrama: **Las cuatro palancas de las ventas nuevas.** Cuatro tarjetas con los valores de Fibra Ejemplo: 844 oportunidades cerradas, tasa de cierre de 27,6 %, monto medio de US$43,85 y ciclo de 14 días de mediana. Entre las tres primeras hay signos de multiplicar y antes de la cuarta, de dividir. Debajo de cada tarjeta, qué la mueve: más tráfico y mejores fuentes, etapas con criterio y seguimiento, televisión, malla o plan de 500, y responder rápido y agendar la cita. Abajo, el producto: 844 × 27,6 % × US$43,85, unos US$10.217 de mensualidades nuevas acumuladas en 13 meses (unos US$786 de mensualidad nueva por mes).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-diagrama-4))

Las dos primeras salen de la figura del embudo: 233 ganadas y 611 perdidas son 844 cerradas, y 233 ÷ 844 es la tasa de cierre de 27,6 %. Las ganadas suman US$10.217,00 de mensualidades nuevas en los 13 meses (unos US$786 de mensualidad nueva por mes), así que el monto medio es US$43,85: la gente compra, sobre todo, Hogar 200 y Hogar 500, con algo de voz, televisión y malla. Y el ciclo es corto: la mitad de las ventas se gana a los 14 días y ninguna tardó más de 24. Esa cifra es muy importante para lo que sigue: **si una venta gana siempre antes de un mes, una oportunidad que lleva dos meses abierta ya no es una venta lenta, es una venta muerta.**

Las palancas se multiplican, y por eso conviene mover una a la vez y medir: subir un 10 % el tráfico, o la tasa, o el monto sube un 10 % las mensualidades nuevas, y acortar un 10 % el ciclo acelera un 11 %. Pero una palanca suele empeorar otra: una campaña que trae más interesados baratos sube el número de oportunidades y baja la tasa de cierre (los 67 `sin_interes` de la tabla de arriba). Por eso se mide el **embudo por etapas** y no solo el total.

### Práctica (en la terminal): Mide el embudo con tablas de datos

Con el proyecto `crm-ejemplo` (la instalación está en [el capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) y en su `README.md`), vas a leer, con **pandas** (la biblioteca de Python para trabajar con tablas de datos), las oportunidades y el historial de etapas, y calcular por etapa cuántas llegaron, cuántas pasan a la siguiente, cuánto tardan y qué parte termina ganada, frente a la probabilidad que configuró el equipo. Desde la carpeta `crm-ejemplo`, con el entorno virtual activado:

```
python -m crm.cargar
python -m cap06.embudo
python -m cap06.embudo --viejas
```

El programa escribe antes de medir su definición (universo: las ventas nuevas; «llegaron» según el historial de etapas; probabilidad real: de las que llegaron y ya se cerraron, las ganadas). El núcleo es cuántas pasaron por cada etapa y cuántas de esas terminaron ganadas:

```
llegaron = set(hist.loc[hist["etapa"] == etapa, "op_id"])
cerradas = [o for o in llegaron if cerrada.get(o) in ("Ganada", "Perdida")]
ganadas = sum(1 for o in cerradas if cerrada[o] == "Ganada")
prob_real = ganadas / len(cerradas)
```

1. Compara las columnas `prob_config` y `prob_real` de las cuatro etapas.
2. Mira `pasan_a_la_siguiente` y `mediana_dias_en_la_etapa`: dónde se frena el embudo y cuánto espera cada etapa.
3. En la tabla de motivos, busca en qué etapa se pierde cada motivo.
4. Al final, mira cuántas abiertas tienen más de 30 días y en qué etapa están.

**Qué observar:** las etapas infladas son las dos últimas: Factibilidad confirmada tiene una probabilidad configurada de 65 % y una real de 57 %; Propuesta, de 85 % contra 67 %. Nuevo (10 % contra 28 %) y Calificado (25 % contra 43 %) salen subestimadas, pero esa lectura es engañosa y la vemos en la sección de historia. El ciclo de las ganadas tiene una mediana de 14 días (máximo 24), y sin embargo hay 132 oportunidades abiertas con más de 30 días de vida: 115 en Nuevo, 15 en Propuesta y 2 en Factibilidad confirmada.

*Diagrama: **Probabilidad configurada frente a probabilidad real.** Para cada etapa, dos barras: la probabilidad de ganar que el equipo configuró (10, 25, 65 y 85 %) y la que se midió con los datos (28, 43, 57 y 67 %). Las dos primeras etapas tienen la real más alta que la configurada; en Factibilidad confirmada la configurada está inflada 8 puntos y en Propuesta, 18. Abajo, la definición de «real»: de las que llegaron a la etapa y ya se cerraron, la parte que terminó en Ganada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-diagrama-5))

## El parte meteorológico: pronóstico ponderado y por categorías

> **Imagínalo así.** El parte meteorológico no dice «mañana lloverá» ni «mañana no lloverá»: dice «70 % de probabilidad de lluvia». Con ese número tú decides si sacas el paraguas, y el meteorólogo se mide por cuántas veces acertó cuando dijo 70 %. Un pronóstico de ventas funciona igual: no promete una cifra, da una estimación con su probabilidad, y se juzga por su historial, no por la confianza con que se dice.

El **pronóstico** (*forecast*) de ventas es lo que se espera cerrar en un período. Hay dos maneras básicas de calcularlo, y las dos están en uso.

**Pronóstico ponderado** (*weighted forecast*). Cada oportunidad aporta su monto multiplicado por la probabilidad de su etapa, y se suma. Es lo que hace `GET /pronostico`. Con las probabilidades configuradas (10, 25, 65 y 85 %) y sin las oportunidades de factibilidad «no», que no se pueden entregar, el resultado de hoy es de **US$4.783,20 al mes**. Si en lugar de las probabilidades configuradas se usan las reales por etapa que midió la práctica anterior (28, 43, 57 y 67 %), el mismo cálculo da US$5.086,55 (lo imprime `python -m cap06.embudo`): sube, pero por la razón equivocada, porque las etapas bajas están subestimadas y las altas infladas, y las dos cosas se compensan a medias.

El pronóstico deja fuera solo las de factibilidad «no» (sin red y sin obra a la vista: no se pueden entregar). Las `todavia_no`, que son las de El Mirador, sí cuentan: la red está en construcción y se pueden vender en cuanto llegue. Son 61 abiertas (37 en Nuevo y 24 en Calificado) y suman US$438,90 del pronóstico; no pueden pasar a Factibilidad confirmada hasta que la red exista. Es una decisión de negocio, y conviene saber cuánto pesa:

*Diagrama: **De dónde sale el pronóstico de hoy.** Una barra horizontal con el total de US$4.783,20 al mes dividido en cinco tramos: Nuevo 284,40; Calificado 650,75; Factibilidad confirmada 1.441,70; Propuesta sin la Torre Acacias 1.454,35; y la Torre Acacias sola, 952,00, resaltada. Abajo: esa sola oportunidad es el 19,9 % del pronóstico, y 38 de las abiertas tienen una fecha de cierre esperada que ya pasó (US$1.804 al mes).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-diagrama-6))

**Pronóstico por categorías** (*forecast categories*). Cada oportunidad se coloca a mano o por regla en una categoría: **compromiso** (*commit*), lo que el vendedor se juega; **mejor caso** (*best case*), lo que podría pasar si todo sale bien; y **embudo** (*pipeline*), el resto. Salesforce, por ejemplo, ofrece categorías de pronóstico de este tipo (Pipeline, Best Case, Commit y Closed, a la fecha de este curso; [su página](https://help.salesforce.com/s/articleView?id=sales.forecasts3_forecast_categories.htm) lo explica), y HubSpot y Dynamics 365 tienen herramientas de pronóstico parecidas. No devuelve un número, sino un rango: el compromiso es el piso y compromiso más mejor caso es el techo. En Fibra Ejemplo, con la regla más sencilla (compromiso = Propuesta, mejor caso = compromiso + Factibilidad confirmada), el rango de hoy es de US$2.831,00 a US$5.049,00 (con la Torre Acacias incluida: lo imprime `python -m cap06.retrospectiva --hoy --con-edificios`).

Cada método falla de manera distinta. El ponderado trata un 85 % como un hecho y esconde que una sola oportunidad pesa demasiado. Las categorías dependen de lo que cada vendedor siente. El rango de categorías es honesto, pero ancho, y el ponderado es preciso, pero falso. La tercera manera, con la historia, la vemos más abajo.

## Cuotas, cobertura del embudo y sesgos

Un pronóstico se compara con una **cuota** (*quota*): la meta de ventas de una persona, un equipo o un período. Para este capítulo, supón una cuota de ejemplo para el equipo de ventas nuevas de US$1.000 al mes en mensualidades. De junio a octubre de 2026, el equipo ganó US$811, US$704, US$878, US$535 y US$737: ninguna llegó a la cuota.

La **cobertura del embudo** (*pipeline coverage*) es la razón entre lo que hay abierto y la cuota. Una regla práctica muy repetida pide que el embudo **sin ponderar** cubra la cuota unas tres veces, porque no todo cierra. Hoy, sin la Torre Acacias y sin las de factibilidad «no», hay US$9.376,00 al mes abiertos: 9,4 veces la cuota, que parece de sobra (ponderado son US$3.831,20, 3,8 veces). Pero de esos US$3.831,20 ponderados, US$727,00 son de 33 oportunidades que nacieron hace más de 30 días (17 en Nuevo, 14 en Propuesta y 2 en Factibilidad confirmada). Y mirando solo la etapa Propuesta, que tiene 33 oportunidades sin la Torre (otro «33», no el mismo grupo): 20 llevan más de tres semanas en esa etapa, cuando las oportunidades que salen de ella lo hacen en una mediana de 7,5 días (la **mediana** es el valor del medio: la mitad sale antes y la mitad después). La cobertura se infla con oportunidades que ya no se mueven.

Ahí están los **sesgos** (*bias*) del pronóstico, los errores sistemáticos de quienes lo hacen:

- **El optimismo.** Las probabilidades de Factibilidad confirmada y Propuesta están por encima de las reales: alguien las eligió en una reunión y nadie las comparó con la historia. El sesgo contrario existe: el vendedor que guarda ventas para «no pasarse» de lo prometido.
- **La fecha que se corre.** De las abiertas con factibilidad distinta de «no», 38 tienen una fecha de cierre esperada hasta el 30 de noviembre (35 antes y 3 ese mismo día): 17 en Calificado, 14 en Factibilidad confirmada y 7 en Propuesta, US$1.804,00 al mes. Cada fin de mes alguien la pasa al siguiente y nadie la cierra.
- **El fin de mes.** En muchos equipos las ventas se agolpan en los últimos días porque hay cuota y bonos. En estos datos no se ve: 76 de las 233 ganadas (el 33 %) cayeron del día 21 al 31, que son el 37 % de los días del mes. Verifícalo antes de suponerlo.
- **La oportunidad zombi.** La que no se cerró ni se perdió, como la de Carmen. En las ventas nuevas hay 115 con más de 30 días, la mayoría en Nuevo.

El remedio es el mismo para todos: **criterios de salida** y **fechas con historia**. Una oportunidad abierta más tiempo del que dura una venta ganada se revisa: se avanza, se pierde con su motivo o se reasigna. Un CRM suele tener una vista de «oportunidades sin movimiento» exactamente para eso.

## Pronosticar con historia: tasas de cierre reales por etapa y antigüedad

La manera de corregir un pronóstico no es pedir más optimismo ni más pesimismo, es **medir lo que pasó con las oportunidades parecidas**. «Parecida» significa, como mínimo, la misma etapa; mejor aún, la misma etapa y el mismo **tiempo en ella** (la antigüedad).

La tasa real que calculamos arriba (28, 43, 57 y 67 %) se queda corta porque solo cuenta las oportunidades que **ya se cerraron**. Las 191 de Nuevo que siguen abiertas no ganaron ni perdieron, y no están en la cuenta: hacen que «Nuevo» parezca mejor de lo que es. Lo correcto es mirar el embudo a una fecha y ver qué pasó con todas las que estaban abiertas ese día. Hecho eso con el historial del proyecto, mirando cada semana y 30 días hacia adelante, al 30 de septiembre:

| Etapa | Probabilidad configurada | Ganaron en 30 días | Observaciones |
|---|---|---|---|
| Nuevo, hasta 7 días | 10 % | 20,3 % | 177 |
| Nuevo, más de 7 días | 10 % | 0 % | 1.245 |
| Calificado | 25 % | 46,2 % | 158 |
| Factibilidad confirmada | 65 % | 50,2 % | 211 |
| Propuesta | 85 % | 64,7 % | 348 |

(Cada «observación» es una oportunidad abierta en un día de corte semanal, así que una misma oportunidad se cuenta una vez por semana que sigue abierta.) De las 1.422 observaciones de Nuevo, **solo ganaron las que tenían menos de una semana**: las 1.245 restantes, ni una. Una oportunidad que lleva más de siete días en Nuevo prácticamente no se gana, y le asignarle un 10 % es contar una venta que no va a ocurrir. En cambio, una Calificada se gana casi el doble de lo que dice su configuración, y la Propuesta, bastante menos.

Con esas tasas se arma el tercer pronóstico: cada oportunidad aporta su monto por la tasa de su etapa y su antigüedad. Para ser justos con él, **solo usa lo que se sabía en la fecha de corte**: las tasas se miden con semanas anteriores cuyo resultado ya estaba cerrado, nunca con el futuro que se quiere predecir.

> **Laboratorio interactivo: Tres pronósticos para el mismo embudo**
>
> Elige una fecha de corte (el 31 de julio, el 31 de agosto, el 30 de septiembre o el 15 de octubre de 2026) y un horizonte de 15, 30 o 45 días. Mira el pronóstico ponderado, el de categorías (el rango compromiso a mejor caso) y el de la historia, frente al monto de lo que de verdad se ganó en ese plazo. Quita o pon las oportunidades de factibilidad «no» y la Torre Acacias, y mira la tabla de tasas por etapa y antigüedad.
>
> Datos del proyecto (`datos/oportunidades.csv` e `historial_etapas.csv`) con la salida de `python -m cap06.retrospectiva`: las oportunidades abiertas en cada fecha de corte y cuánto de ellas terminó en «Ganada» dentro del horizonte. La probabilidad «de la historia» se midió solo con lo que ya se sabía en esa fecha (cada semana anterior cuyo resultado ya estaba cerrado) y depende de la etapa y de los días que la oportunidad lleva en ella. El monto es el mensual en US$. La factibilidad es la de hoy.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/06-oportunidades-embudo-y-pronostico.html#06-lab-2

### Práctica (en la terminal): Compara tres pronósticos con lo que de verdad pasó

Con el mismo proyecto, vas a pronosticar las ventas de los 15, 30 y 45 días siguientes a cuatro fechas pasadas y a comparar los tres métodos con lo que de verdad se ganó. Desde la carpeta `crm-ejemplo`, con el entorno virtual activado y la base cargada:

```
python -m cap06.retrospectiva --todos
python -m cap06.retrospectiva --corte 2026-09-30 --horizonte 30
python -m cap06.retrospectiva --hoy
python -m cap06.retrospectiva --hoy --con-edificios
python -m pytest cap06 -q
```

El programa cuenta las oportunidades que estaban abiertas en cada fecha (a partir del historial de etapas) y, para el método de la historia, repite el mismo ejercicio en cada semana anterior. Deja fuera la Torre Acacias (un edificio se pronostica aparte) y las de factibilidad «no», como hace el CRM.

1. En la tabla de `--todos`, mira por cada fila qué columna se acerca más a `real`.
2. Compara el error medio de cada método en la última línea.
3. Corre `--hoy`: sin la Torre da un ponderado de US$3.831,20, un compromiso de US$1.711,00 y un mejor caso de US$3.929,00.
4. Corre `--hoy --con-edificios`: con la Torre son los US$4.783,20 del CRM, con el rango de US$2.831,00 a US$5.049,00 y una historia de US$4.378,48. Pasa también `--incluir-no` y mira cuánto cambia.

**Qué observar:** el método de la historia tiene el menor error medio (19 %), frente al 24 % del ponderado, el 26 % del compromiso y el 31 % del mejor caso, pero no gana siempre: el 31 de agosto subestima (340 contra 418 reales) y el 30 de septiembre, con solo 19 oportunidades abiertas, se queda en 211 contra 276. Con tan pocas oportunidades, el azar de una venta más o menos pesa mucho; ningún método sustituye al criterio, pero sí es mejor que uno que nunca se compara con la realidad. `--hoy` da un pronóstico a 30 días de US$3.706,45 sin la Torre, frente a los US$3.831,20 ponderados: parecidos por casualidad, porque la historia no tiene cómo juzgar las 20 Propuestas que llevan más de tres semanas.

El pronóstico con historia mejora, pero no resuelve todo. Con un historial más largo se puede ir más lejos: estimar la probabilidad de cierre de cada oportunidad con un modelo (una regresión que usa la etapa, la antigüedad, la fuente, el producto o el vendedor) en lugar de una tabla. Ese paso, el de ajustar y validar un modelo, es el tema de [«Aprendizaje automático»](https://aaramirez.github.io/aprendizaje-estadistico/) y lo retomamos en el [capítulo 19](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html). Odoo, por ejemplo, ya calcula una probabilidad automática por oportunidad con datos del propio negocio (su puntuación predictiva, [documentada aquí](https://www.odoo.com/documentation/18.0/applications/sales/crm/track_leads/lead_scoring.html)). La regla que no cambia: un modelo se juzga como cualquier pronóstico, comparándolo con lo que pasó.

## Las empresas: ventas a edificios y negocios con varias personas que deciden

Todo lo anterior supone ventas como las de una casa: una persona decide, la compra es pequeña y hay cientos al mes. Una venta a una empresa o a un edificio rompe esos supuestos.

La **Torre Acacias** es un edificio nuevo de 40 departamentos en la avenida de entrada al barrio, y Gloria Ledesma, ejecutiva de ventas a empresas y edificios, lleva su oportunidad `OP-10881` (contacto `C-000893`): fibra para los 40 departamentos, US$28,00 por departamento, US$1.120,00 al mes. Nació el 14 de septiembre por un referido, se calificó el 16, tuvo la factibilidad confirmada el 2 de octubre y está en Propuesta desde el 20 de octubre, con cierre esperado el 15 de diciembre. Dura mucho más que las ventas de casas (ya lleva 77 días) y **la deciden varias personas**: la junta de condominio, que aprueba el gasto; la constructora, que es dueña de la obra y de los ductos; y el administrador, que gestionará el servicio. Cada una pesa distinto y ninguna reemplaza a las otras.

Un CRM lo modela agregando a la oportunidad **varios contactos con un rol cada uno** (quien decide, quien influye, quien usa, quien podría bloquear) y una **cuenta de empresa** (el edificio) en lugar de un hogar. En este caso, el contacto `C-000893` es solo el administrador: de ahí el riesgo de creer que la venta depende de él.

Tres razones obligan a tratar esta venta aparte:

- **Pesa demasiado.** Con una probabilidad de 85 %, la Torre pone US$952,00 de los US$4.783,20 del pronóstico: el 19,9 %. En las casas, un mes bueno son 20 ventas de US$44; aquí es una sola decisión.
- **No se parece a la historia.** Las tasas por etapa se miden con cientos de casas, y de edificios hay una. Aplicarle el 85 % de Propuesta (o el 67 % real, que en la tabla de 30 días es 64,7 %) es adivinar.
- **Se pronostica por sus hitos.** Para una venta así sirve más una lista de lo que falta (la reunión con la junta, el voto, el acuerdo con la constructora, el permiso de ductos) con una fecha y un responsable por cada uno, y un pronóstico que la incluye o no según se haya cumplido lo anterior.

Por eso el programa del capítulo deja la Torre fuera de la comparación de métodos, y por eso el laboratorio «Tres pronósticos para el mismo embudo» te deja encenderla y apagarla: con ella, cada pronóstico depende de un solo sí.

En cualquier empresa pasa lo mismo con otros nombres. Una empresa de paneles solares tiene ventas de casas (cientos, con ciclo de semanas) y de industrias (pocas, con ciclo de meses y comité de compra); una aseguradora, pólizas individuales y colectivas; una escuela, matrículas de familias y convenios con empresas; una tienda de muebles, pedidos de clientes y proyectos de oficinas. En todas, el embudo de las ventas chicas se pronostica con historia, y las grandes, por hitos.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región comparó durante un trimestre su pronóstico ponderado con lo que realmente cerraba cada mes, y descubrió que sobreestimaba de forma sistemática. Al revisar encontró tres causas: probabilidades por etapa heredadas de un trimestre excepcional, un buen número de oportunidades «zombi» que llevaban meses sin movimiento y un par de contratos de edificios que pesaban por sí solos una parte grande del total. Cambió tres cosas: calculó las probabilidades con las tasas reales de los últimos seis meses, mandó a revisión las oportunidades sin movimiento más allá del ciclo normal y pronosticó los edificios en una hoja aparte. El error del mes siguiente bajó de forma clara. Lo que no cambió fue el optimismo de las reuniones: cambió lo que se hacía con él.

Lo que te llevas: **una etapa sin criterio de salida es una opinión; el pronóstico se corrige con la historia, no con más optimismo.**

### Pruébate

- **¿Qué es un criterio de salida y qué pasa en el CRM del curso si no se cumple?**
  Respuesta: Es la condición comprobable que debe cumplir una oportunidad para pasar a la etapa siguiente (por ejemplo, tener factibilidad «si» para llegar a Propuesta). Si no se cumple, la API responde 422 con el motivo y la oportunidad se queda en su etapa.
- **¿Por qué el CRM exige un motivo para perder una oportunidad?**
  Respuesta: Porque cada pérdida con su motivo es dato para aprender: 250 de las 611 se perdieron por `sin_respuesta` (un problema de seguimiento), 121 por precio y 26 por falta de cobertura que debían ir a la lista de espera. Sin motivo, todo es «no quiso».
- **¿Cuál es la tasa de cierre de Fibra Ejemplo y cómo se calcula?**
  Respuesta: 27,6 %: 233 ganadas entre 844 cerradas (233 ganadas más 611 perdidas). Las 330 abiertas no cuentan.
- **¿Qué etapas tienen la probabilidad configurada inflada y cuánto?**
  Respuesta: Factibilidad confirmada (65 % configurada contra 57 % real) y Propuesta (85 % contra 67 %).
- **¿Por qué una sola oportunidad, la Torre Acacias, distorsiona el pronóstico?**
  Respuesta: Porque pone US$952,00 de los US$4.783,20 (el 19,9 %), es una venta de varias personas que no se parece a las casas y no tiene historia con la que calcularle una probabilidad. Se pronostica aparte, por hitos.
- **Una oportunidad lleva 60 días abierta y las ventas ganadas de la empresa nunca tardan más de 24. ¿Qué haces con ella?**
  Respuesta: Se revisa: se avanza con una acción concreta, se pierde con su motivo o se reasigna. Contarla en el pronóstico con la probabilidad de su etapa es contar una venta que la historia dice que no ocurre.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la calibración de un pronóstico (que lo que se dice «70 %» ocurra el 70 % de las veces) y cómo se dibuja un gráfico de calibración?
   Pista: busca «reliability diagram calibration curve».
2. ¿Qué significa que una oportunidad esté «estancada» (*stalled*) y qué reglas usan los CRM para marcarla?
   Pista: busca «stale deals CRM rotting days».
3. ¿Qué es un intervalo de confianza para una proporción y por qué una tasa medida con pocas oportunidades es menos confiable?
   Pista: busca «intervalo de Wilson».
4. ¿Qué son los aceleradores y los topes de un plan de comisiones, y cómo cambian la conducta del vendedor frente a la cuota?
   Pista: busca «sales commission accelerators and caps».
5. ¿Qué son los marcos MEDDIC y BANT (*Budget, Authority, Need, Timeline*: presupuesto, autoridad, necesidad y plazo) para calificar ventas y cómo ayudan a definir los criterios de salida de una venta a una empresa?
   Pista: busca «MEDDICC calificación de oportunidades».

### Para saber más

- [Odoo CRM: el embudo, las etapas y las probabilidades](https://www.odoo.com/documentation/18.0/applications/sales/crm/pipeline.html) · documentación
- [Odoo CRM: oportunidades perdidas y sus motivos](https://www.odoo.com/documentation/18.0/applications/sales/crm/pipeline/lost_opportunities.html) · documentación
- [Salesforce: categorías de pronóstico](https://help.salesforce.com/s/articleView?id=sales.forecasts3_forecast_categories.htm) · documentación
- [HubSpot: la herramienta de pronóstico](https://knowledge.hubspot.com/forecast/use-the-forecast-tool) · documentación
- [pandas: groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html) · referencia
