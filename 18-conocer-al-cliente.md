---
titulo: "Conocer al cliente: hábitos, RFM y valor de vida"
curso: "CRM: el sistema que conoce a cada cliente"
posicion: "Capítulo 18 de 21"
url: https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Conocer al cliente: hábitos, RFM y valor de vida

*Un CRM guarda miles de facturas, consumos y llamadas, pero nadie las lee una por una. Este capítulo muestra cómo se resumen en unos pocos puntajes (recencia, frecuencia y monto, y el valor de vida) que cualquiera en la empresa entiende, cómo se calculan con los datos de Fibra Ejemplo y cómo se escriben de vuelta en la ficha del cliente para que ventas, campañas y servicio decidan con ellos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html.

Es el lunes 30 de noviembre de 2026 y Victoria Solís, la analista de datos comerciales de Fibra Ejemplo, recibe un pedido de Mariana Lozano, la jefa de marketing: «Para la campaña de diciembre necesito saber a quién le ofrezco qué. A los de siempre, a los que se están enfriando, a los que apenas llegaron. Y cuánto puedo gastar en conseguir a uno nuevo». El **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) de la empresa tiene 233 cuentas, 1.429 facturas y un mes de uso por cliente, y todo eso es cierto pero ilegible. Lo que Mariana necesita no es más datos: son unos pocos números que resuman a cada cliente.

Este capítulo resuelve ese problema del CRM: **convertir la historia de cada cliente en puntajes** (*scores*) que se guardan en su ficha y se usan para decidir. Primero se ve qué hábitos se miran (compra, uso, pago y capacidad de pago), después los dos puntajes más usados, el **RFM** (*Recency, Frequency, Monetary*: recencia, frecuencia y monto) y el **valor de vida** (*customer lifetime value*, **CLV**), y al final dónde conviene calcularlos. Lo de los puntajes que *predicen* (abandono, mora, propensión) es del [capítulo 19](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html); aquí los puntajes miran lo que ya pasó.

> **Imagínalo así.** En la tienda de la esquina, la tendera sabe sin apuntar nada qué lleva cada vecino y cuándo vuelve. La señora del pan viene todos los días a las siete; el vecino de la esquina compra poco, pero siempre lo mismo y siempre paga; el joven del tercer piso vino mucho en agosto y desde entonces no se le ve. Esa memoria cambia lo que ella hace: al primero le guarda el pan caliente, al segundo le fía hasta el viernes y al tercero le pregunta si se mudó. Un CRM hace lo mismo con diez mil vecinos. No puede «recordar» como una persona, así que resume: cuándo fue la última vez, cuántas veces vino y cuánto gastó. Esos tres datos, y no una impresión, son lo que ordena a los clientes.

*Diagrama: **Cuatro hábitos, una ficha.** A la izquierda, lo que se sabe de un cliente y de dónde viene: la compra (del pedido y el catálogo), el uso (de la red y del equipo en casa), el pago (de la facturación) y, con borde punteado, la capacidad de pago, el dato más delicado. Las flechas entran en el centro, la ficha de Carmen Díaz en el CRM, donde los resúmenes quedan guardados como campos: el RFM, en `rfm` (`R3F3M3 campeon`), y el valor de vida, en `clv` (1046.14). A la derecha, quién los usa: ventas, campañas y servicio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-diagrama-1))

## Hábitos de compra: qué contrató, qué agregó, cuándo cambió

Un **hábito de compra** (*purchase behavior*) es lo que el cliente hizo con su contrato: qué plan eligió, qué le agregó y cuándo cambió. En Fibra Ejemplo, Carmen Díaz contrató «Hogar 500 + Voz» el miércoles 3 de diciembre de 2025 y no ha tocado nada desde entonces. Elena Paredes empezó en «Hogar 200» y subió a 500 el domingo 15 de noviembre de 2026 a las 20:30, respondiendo al WhatsApp de la campaña «Sube a 500». Esas dos historias dicen cosas distintas: Carmen compra una vez y se queda; Elena responde a ofertas. Lo que un vendedor haría con cada una también es distinto.

Lo que se registra de la compra es poco y barato: el producto, el precio, la fecha del alta, las fechas de cada cambio y los complementos (« + TV» a US$ 12 al mes, «Wi-Fi en malla» a US$ 8). De ahí salen preguntas útiles: ¿cuántos clientes de «Hogar 200» llevan más de seis meses sin cambiar?, ¿qué porcentaje agregó televisión en el primer año? En los datos del proyecto, de los 201 clientes sin baja, 60 tienen televisión y 17 tienen Wi-Fi en malla, y 95 siguen en «Hogar 200»: ahí está la bolsa de ventas de mejora. El dato de la compra vive en el pedido y en el catálogo, que son del **ERP** (*Enterprise Resource Planning*, el sistema que lleva la empresa) y de la facturación; el CRM guarda una copia con el identificador de su dueño, como se vio en la [vista 360](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html).

En otra empresa pasa igual: una aseguradora mira qué coberturas agregó cada asegurado y cuándo; una tienda de muebles, qué compró y cuánto tardó en volver.

## Hábitos de uso: horas de mayor consumo, dispositivos y calidad del Wi-Fi

El **uso** (*usage*) es lo que el cliente hace con el servicio ya instalado. Para un proveedor de internet son tres señales: los gigas que consume al mes, las **horas pico** (las horas del día en que más usa la conexión) y los **dispositivos** conectados, más la calidad del Wi-Fi dentro de la casa. Esos datos no nacen en el CRM: vienen de la red y del equipo que está en casa. Cómo los mide ese equipo y cómo se consultan está en el curso [Gestión remota de equipos (ACS)](https://aaramirez.github.io/gestion-remota-de-equipos/); aquí interesa lo que el CRM hace con ellos.

En los datos del proyecto (`uso.csv`), en noviembre de 2026 un cliente de «Hogar 200» usa de media 457 GB con 7 dispositivos; uno de «Hogar 500», 640 GB; uno de «Hogar 1000», 952 GB con 9 dispositivos. El 36 % de los clientes de «Hogar 200» (34 de 94) tiene tres horas pico o más, o ocho dispositivos o más: una conexión que se queda corta de noche. Ese es el cliente al que sí vale la pena ofrecerle el paso a 500. Carmen, en cambio, usa 440 GB, solo 1,1 horas pico y 4 dispositivos: no necesita nada más, y ofrecérselo sería ruido.

El uso también avisa de una mala experiencia antes de que llegue el reclamo. Rosa Aguirre, de la casa 266, fue clienta de «Hogar 200» de febrero a agosto de 2026 y pagó siempre a tiempo, hasta su baja el 21 de agosto por una oferta de la competencia. Sus facturas no mostraban nada raro; en cambio su calidad de Wi-Fi bajó de 87 a 73 y a 67 entre junio y agosto, y su consumo cayó de 105 a 71 GB. El uso lo dijo; el pago, no. Por eso un CRM que solo mira pagos conoce a medias a su cliente.

## Hábitos de pago: puntualidad, días de atraso y medio de pago

El **hábito de pago** (*payment behavior*) es el dato que vuelve de la facturación del ERP: cuándo se emitió cada factura, cuándo vence, cuándo se pagó, cuántos días de atraso hubo y con qué medio (débito, tarjeta, transferencia, la app o efectivo en un agente). El cobro, el corte y la reconexión están en el curso [BSS](https://aaramirez.github.io/bss/10-cobranza.html) (*Business Support Systems*, los sistemas de apoyo al negocio, que facturan y cobran); el CRM solo lee el resultado para tratar mejor a cada cliente.

Mirado cliente por cliente, el pago cuenta una historia. Carmen paga con débito y tuvo un solo atraso en un año: en julio de 2026 se le rechazó el débito y pagó nueve días tarde. Elena, doce facturas seguidas, ni un día de atraso. Marcos Ibáñez, de la casa 37, tiene una sola factura en el sistema, la de octubre de 2026 por US$ 45,00, vencida hace 45 días y sin pagar: está suspendido, pero es reconectable. Tres hábitos, tres tratos: a Carmen se le avisa del débito con un día de anticipación, a Elena se le puede ofrecer una mejora y a Marcos hoy solo se le ofrece un acuerdo de pago.

El pago también es una señal débil de abandono. De los 32 clientes dados de baja en el año, el 44 % tuvo algún día de atraso en alguna factura; entre los otros 197 clientes, el 36 %. La diferencia existe, pero es pequeña: la mayoría de los que se van pagó a tiempo, como Rosa. Quien suponga que «el que no paga es el que se va» se va a perder a la mayoría de los que se van.

> **Laboratorio interactivo: El calendario de pagos**
>
> Cien clientes de Fibra Ejemplo y sus doce meses de facturas, de diciembre de 2025 a noviembre de 2026, en una cuadrícula: verde si pagó a tiempo, naranja si se atrasó y naranja fuerte si el atraso fue largo. Mueve los umbrales (cuántos días de atraso son «puntual», desde cuándo es «largo», cuántos atrasos cortos toleras, los meses de historia y las horas pico) y mira a quién se le ofrece la mejora de plan y a quién no. Haz clic en una fila para abrir su ficha. Prueba con Carmen, con Elena y con Marcos.
>
> Cien de los 201 clientes sin baja, con sus facturas de diciembre de 2025 a noviembre de 2026 (facturas.csv) y su uso de noviembre (uso.csv). La regla es de ejemplo: recibe la oferta de 200 a 500 Mbps (o de 500 a 1000) quien tiene el historial pedido, ningún atraso largo ni factura vencida sin pagar en seis meses, y uso alto (las horas pico indicadas o ocho dispositivos o más). Haz clic en una fila para abrir su ficha.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-lab-1

## Capacidad de pago: ingreso estimado, burós de crédito y sus cuidados

La **capacidad de pago** (*ability to pay*) es la pregunta de cuánto puede pagar un cliente, distinta de cuánto ha pagado. Se intenta responder con un ingreso estimado (a partir del barrio, del tipo de vivienda o del plan elegido) o con un **buró de crédito** (*credit bureau*): una empresa que junta el historial de pagos de una persona con muchos acreedores y lo vende a quien tiene permiso para consultarlo. Un proveedor de internet puede consultarlo antes de vender un plan caro con equipos en **comodato** (*loan for use*: equipos que se prestan y siguen siendo del proveedor), y un banco, antes de prestar.

Es el dato más delicado de la lista, y por eso está dibujado con línea punteada en la figura. Hay cuatro cuidados:

- **Permiso y propósito.** Consultar un buró requiere una base legal y el consentimiento de la persona, y solo para el propósito declarado (decidir si se vende un plan con financiamiento, no «saber más del cliente»). Lo que cada ley exige está en «[Protección de datos](https://aaramirez.github.io/proteccion-de-datos/)»; el [capítulo 14](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) muestra cómo se registra el permiso.
- **Un estimado no es un hecho.** Un «ingreso estimado» por barrio dice que el vecindario gana tanto de media, no que esa persona lo gane. Tratar a un hogar según su código postal es una forma de discriminar sin querer.
- **Decisiones sobre la persona.** Negar un plan o cobrar un depósito por un puntaje de crédito es una decisión con efecto sobre alguien, y la persona suele tener derecho a saber por qué. El curso «[IA responsable](https://aaramirez.github.io/ia-responsable/)» trata las explicaciones y los sesgos.
- **Lo mínimo necesario.** Si el pago real de los últimos seis meses ya contesta la pregunta, no hace falta el buró. En este capítulo no se usa ninguno: la capacidad de pago se deja como una casilla del CRM que se llena solo con permiso.

## RFM: recencia, frecuencia y monto

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

El **RFM** es un puntaje de tres letras que resume el pago de un cliente: **recencia** (*recency*), cuántos días pasaron desde su último pago; **frecuencia** (*frequency*), cuántas veces pagó en un período; y **monto** (*monetary value*), cuánto dinero dejó. Es la tendera hecha tabla: el que vino ayer, vino mucho y gastó bastante es un campeón; el que vino mucho el año pasado y ya no aparece es un cliente en riesgo. Se usa desde los catálogos de venta por correo, mucho antes de que existieran los CRM, porque con solo tres columnas de una tabla de pagos ordena a miles de clientes.

El cálculo tiene cuatro decisiones, y conviene escribirlas antes de medir:

1. **La ventana.** Aquí, los últimos seis meses al 30 de noviembre de 2026.
2. **Qué cuenta como cada letra.** Recencia: días desde el último pago. Frecuencia: pagos en la ventana, con tope de seis (una factura por mes). Monto: dólares pagados en la ventana.
3. **Los cortes.** Cada letra se pasa a tres niveles, de 3 (mejor) a 1. Los cortes de ejemplo: recencia 3 hasta 30 días y 2 hasta 45; frecuencia 3 desde cinco pagos y 2 desde tres; monto 3 desde US$ 270 y 2 desde US$ 150. Se pueden dividir en cuartiles con `qcut` de pandas, pero entonces el corte cambia con los datos de cada mes y un cliente puede cambiar de nivel sin haber hecho nada; con cortes fijos, lo que se mueve es el cliente.
4. **Los segmentos.** El **campeón** tiene 3 en las tres letras; el **leal** tiene recencia y frecuencia de 2 o más; el **en riesgo** pagaba con frecuencia pero hace más de 45 días que no paga; el **dormido** es el resto. Y el **nuevo** es el que lleva menos de tres meses y no tiene factura vencida: sin esta regla, todos los recién llegados saldrían «dormidos», porque nadie paga seis veces en dos meses. Es el **sesgo de antigüedad**: un RFM de seis meses favorece al cliente viejo.

*Diagrama: **La cuadrícula RFM.** Columnas: recencia, de 3 (hasta 30 días desde el último pago) a 1 (más de 45). Filas: frecuencia, de 3 (cinco o seis pagos en seis meses) a 1 (dos o menos). Las casillas llevan el nombre del segmento: campeones arriba a la izquierda, leales en el medio, en riesgo a la derecha (pagaban y dejaron de pagar) y dormidos abajo. El monto no tiene eje: decide entre campeón y leal. A la derecha, el reparto de los 201 clientes con los cortes de ejemplo (49, 94, 37, 11 y 10) y dónde cae cada personaje: Carmen campeona, Elena leal por su monto medio y Marcos dormido.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-diagrama-2))

Con los cortes de ejemplo, los 201 clientes sin baja de Fibra Ejemplo se reparten así: 49 campeones, 94 leales, 37 nuevos, 11 en riesgo y 10 dormidos. Carmen es R3 F3 M3 (pagó hace 19 días, seis veces en seis meses, US$ 312): campeona. Elena es R3 F3 M2: US$ 203 es un monto medio, así que es leal y no campeona. Marcos, sin ningún pago en seis meses y con una factura vencida, es R1 F1 M1: dormido.

Hay una sorpresa. De los 33 clientes que el CRM tenía marcados «en riesgo» (por reclamos o fallas, no por pagos), ninguno cae en «en riesgo» del RFM: 11 son campeones, 21 son leales y uno es dormido. Pagan puntualmente y están descontentos. El RFM mide **pagos**, no ánimo. Para el ánimo están el uso, los casos y las reincidencias que viste en el [capítulo 10](https://aaramirez.github.io/sistemas-crm/10-ordenes-garantia-y-reincidencias.html).

> **Laboratorio interactivo: La cuadrícula RFM**
>
> Los 201 clientes sin baja de Fibra Ejemplo en una cuadrícula de recencia por frecuencia. Mueve los seis cortes (los días de la recencia, los pagos de la frecuencia y los dólares del monto) y mira cómo se mueven los segmentos y quién cae en «en riesgo». El panel te dice cuántos clientes cambian de segmento respecto a los cortes de ejemplo, y en qué segmento caen Carmen, Elena y Marcos.
>
> Los 201 clientes sin baja al 30 de noviembre de 2026, con lo que pagaron en los últimos seis meses (de facturas.csv del proyecto). Cada cliente cuenta una sola vez: su casilla sale de recencia y frecuencia, y su segmento, además, del monto. Nuevo: menos de tres meses y sin factura vencida.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-lab-2

> **En la práctica.** El RFM tiene variantes. Algunos CRM puntúan cada letra de 1 a 5 y dan 125 combinaciones; otros usan solo recencia y frecuencia. Para hogares con una mensualidad parecida, el monto casi no discrimina (aquí va de US$ 30 a US$ 87 al mes) y conviene empezar con R y F. Lo que no cambia: el segmento sale de una **regla escrita** y los cortes los fija una persona, así que el RFM nunca es «la verdad» sobre el cliente.

## El valor de vida del cliente (CLV): histórico y predictivo

*Esta sección tiene código; si no programas, lee el primer párrafo y salta al laboratorio.*

El **valor de vida del cliente** (CLV) es cuánto dinero deja un cliente mientras lo sea. Hay dos maneras de contarlo. El **histórico** es lo ya pagado: la suma de las facturas cobradas. Es un hecho, pero mira hacia atrás y castiga al cliente nuevo, que todavía no pagó nada. El **predictivo** mira hacia adelante: cuánto se espera que deje, y ahí hay un modelo y supuestos.

El modelo más sencillo tiene tres piezas: lo que deja cada mes (el **margen**, es decir, la mensualidad menos lo que cuesta atenderla), cuántos meses se espera que dure, y cuánto valen hoy los pesos de mañana. La vida esperada sale del **abandono** (*churn*) mensual: si cada mes se va el 2,2 % de los clientes, un cliente dura en promedio 1 ÷ 0,022 ≈ 46 meses. En los datos del proyecto el abandono se mide dividiendo las 32 bajas entre los clientes-mes observados (cada cliente aporta los meses que estuvo entre su alta y su baja o el corte): unos 1.465 clientes-mes, un 2,18 % mensual.

Con eso, para un cliente de «Hogar 500» de US$ 45 al mes:

- margen de ejemplo del 60 %: US$ 27 al mes (el 60 % es un supuesto de este curso, no un dato; el margen real lo da finanzas);
- descuento de ejemplo del 10 % anual, porque un dólar en 40 meses vale menos que uno hoy;
- si un 20 % de los clientes suma televisión (+US$ 12 al mes) después del mes seis, el valor sube;
- el resultado, con esos supuestos, es un **valor de vida de unos US$ 916** por cliente nuevo (el laboratorio y la figura lo cuentan a 120 meses, con el 20 % que suma televisión).

*Diagrama: **El valor de vida de un cliente nuevo.** A la izquierda, el margen acumulado que deja un cliente con los supuestos de ejemplo: sube con los meses, cruza el costo de adquisición de US$ 120 en el mes 5 y llega a US$ 786 a los 60 meses; el valor a 120 meses es US$ 916. Una línea punteada marca el tope de adquisición de US$ 305, un tercio del valor. A la derecha, la cuenta paso a paso: mensualidad, margen, abandono medido, vida esperada, descuento y el efecto de bajar el abandono medio punto (+US$ 159).* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-diagrama-3))

### Cuánto vale la pena gastar en conseguir un cliente

El CLV sirve sobre todo para fijar un tope: el **costo de adquisición de clientes** (*customer acquisition cost*, CAC) no debería pasar de una fracción del valor de vida. Una regla común es de tres a uno (el valor de vida es al menos tres veces el CAC), y se usa como punto de partida, no como ley: una empresa con mucho efectivo y mucha competencia acepta dos a uno, y otra con poco efectivo exige cinco. Con los supuestos de ejemplo, el tope de Fibra Ejemplo sería US$ 305 por cliente nuevo. Si hoy cada cliente cuesta US$ 120 (otro supuesto de ejemplo), el margen lo recupera en cinco meses; si costara US$ 400, ya no cabría.

El mismo número se usa al revés: para decidir cuánto gastar en **conservar**. Bajar el abandono de 2,2 % a 1,7 % sube el valor de vida unos US$ 159 por cliente. Si retener a un cliente en riesgo cuesta menos que eso en promedio, conviene; si cuesta más, no. En el [capítulo 19](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html) esa cuenta se hace cliente por cliente.

Dos advertencias. El CLV predictivo con un abandono promedio **no distingue** entre clientes: a Marcos le saldría US$ 905, casi lo mismo que a Carmen (US$ 1.046), aunque debe una factura y está suspendido. Esos dos números vienen de la práctica, que calcula una perpetuidad sin televisión (margen ÷ (abandono + descuento)), y por eso no coinciden con los US$ 916 del laboratorio, que corta a 120 meses y suma la televisión. Para eso sirve el riesgo individual del capítulo siguiente. Y en estos datos el valor está **bastante repartido**: los 40 clientes de más valor (el 20 %) suman el 40 % de lo pagado, no el 80 % que dice la regla de Pareto. Los planes van de US$ 30 a US$ 87 al mes; no hay «ballenas». En una empresa de seguros o de paneles solares, con ventas de tamaños muy distintos (y, en los paneles, una venta inicial grande más el mantenimiento de años), la concentración sería mayor.

> **Laboratorio interactivo: Calculadora de valor de vida**
>
> Mueve el margen mensual, el abandono (la retención), las ventas adicionales de televisión, el descuento y la razón de adquisición, y mira el valor de vida, el costo máximo de adquisición que se puede pagar y el mes en que un cliente nuevo devuelve lo que costó. Prueba el botón «Baja el abandono medio punto» y compara con lo que cuesta retener.
>
> Supuestos de ejemplo, no medidos: margen del 60 % de la mensualidad, descuento del 10 % anual y televisión a US$ 12 al mes desde el mes siete. Lo medido en los datos del proyecto es el abandono mensual: 32 bajas en unos 1.465 clientes-mes, 2,2 %. El valor se suma a 120 meses.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-lab-3

### Práctica (en la terminal): Calcula el RFM y el valor de vida con pandas y escríbelos en la ficha del CRM

Con el proyecto `crm-ejemplo` vas a hacer el trabajo de Victoria: calcular el RFM y el CLV de cada cliente a partir de `datos/facturas.csv` y escribir los dos puntajes de vuelta en los campos `rfm` y `clv` de cada cuenta, por la **API** (*Application Programming Interface*, la puerta por la que un programa habla con otro) del CRM, con una petición **`PATCH`** (el tipo de petición web que cambia solo algunos campos de un registro). Necesitas Python 3.11 o más nuevo, el proyecto instalado y los datos cargados (el [capítulo 1](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) explica cómo, y el `README.md` del proyecto da los comandos). Todo va desde la carpeta `crm-ejemplo`, con el entorno virtual activado. El programa está en `cap18/rfm_clv.py`; la parte central es la ventana y las tres letras:

```
ventana = f[f.pagada.notna() & (f.pagada > CORTE - pd.DateOffset(months=6)) & (f.pagada <= CORTE)]
g = ventana.groupby("cuenta_id").agg(F=("pagada", "size"), M=("monto", "sum"), ultimo=("pagada", "max"))
t["R"] = (CORTE - t.ultimo).dt.days.fillna(999)          # 999: todavía no pagó nada
```

Primero solo calcula y muestra. Después levanta el CRM en un puerto y escribe los puntajes.

```
# Windows (PowerShell)
python -m cap18.rfm_clv
python -m crm.cargar
$srv = Start-Process python -ArgumentList "-m","crm.api","--puerto","8100" -WindowStyle Hidden -PassThru
Start-Sleep 4
python -m cap18.rfm_clv --escribir
curl.exe http://127.0.0.1:8100/cuentas/48214 -H "X-Usuario: victoria"

# macOS y Linux
python3 -m cap18.rfm_clv
python3 -m crm.cargar
python3 -m crm.api --puerto 8100 &
sleep 4
python3 -m cap18.rfm_clv --escribir
curl http://127.0.0.1:8100/cuentas/48214 -H "X-Usuario: victoria"
```

1. Lee la salida del primer comando: el abandono medido, los segmentos y el puntaje de Carmen, Elena y Marcos.
2. Los comandos del segundo al cuarto cargan la base y levantan el CRM; el quinto escribe los puntajes y avisa cuántas cuentas escribió, y el último muestra la ficha de Carmen con `rfm` y `clv` llenos.
3. Cambia los cortes de recencia con `python -m cap18.rfm_clv --cortes-r 20 40` y compara los segmentos.
4. Intenta escribir un puntaje con el usuario de un vendedor, que no tiene permiso, con este comando (es igual en todos los sistemas). La API responderá con un **403** (*Forbidden*, «prohibido»), el código de estado que significa «no tienes permiso»:

```
python -c "import httpx; print(httpx.patch('http://127.0.0.1:8100/cuentas/48214/campos', json={'clv': 1}, headers={'X-Usuario': 'andres'}).text)"
```

Cuando termines, detén el servidor: `Stop-Process $srv` en PowerShell, o `kill %1` en macOS y Linux.

**Qué observar:** el abandono medido es 2,18 % al mes (32 bajas), el reparto es 94 leales, 49 campeones, 37 nuevos, 11 en riesgo y 10 dormidos, y Carmen sale `R3F3M3 campeon` con un valor de vida de US$ 1.046,14, Elena `R3F3M2 leal` y Marcos `R1F1M1 dormido`. La concentración es baja: 54 clientes (el 27 %) suman la mitad de lo pagado y el 20 % más alto suma el 40 %. El último comando devuelve 403, `El rol «vendedor» no tiene el permiso «cuentas:escribir»`: quien escribe puntajes en el CRM lo hace con un rol que tenga ese permiso, como marketing.

## Dónde se calculan los puntajes: el CRM, la bodega o una plataforma de datos de clientes

Un puntaje se puede calcular en tres lugares. Todos terminan en lo mismo: un campo de la ficha.

- **En el CRM**, con campos calculados o reglas. Sirve para cuentas simples (contar casos, sumar pagos, mirar una fecha) y deja el dato y el puntaje juntos. Su riesgo es que con muchos clientes el CRM se vuelve lento y la fórmula queda escondida en una configuración que nadie revisa.
- **En la bodega de datos**, con **SQL** (*Structured Query Language*, el lenguaje de las consultas a tablas) o con Python, y el resultado se escribe de vuelta por la API. Conviene cuando hace falta todo el historial, datos de varios sistemas o un modelo, y el código se puede revisar, probar y repetir. Es el camino de este capítulo (la bodega y los eventos están en «[Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/)»). Su riesgo es que el puntaje exista y nadie lo use porque no volvió al CRM.
- **En una plataforma de datos de clientes** (*customer data platform*, CDP), un sistema que junta los datos de los clientes de todos los canales, los une por persona y entrega audiencias y puntajes a las herramientas que los usan. Segment y mParticle son ejemplos del mercado; hay otros de código abierto. Conviene cuando muchos canales ven al mismo cliente con identificadores distintos. Su riesgo es que trae **otra copia** del cliente que hay que gobernar, pagar y mantener sincronizada con la fuente de verdad.

*Diagrama: **Tres lugares para calcular un puntaje.** Tres columnas: en el CRM (campos calculados y reglas), en la bodega de datos (SQL o pandas, con escritura de vuelta) y en una plataforma de datos de clientes (CDP). Cada una dice cuándo conviene, su ventaja y su riesgo, con un ejemplo. Debajo, una flecha común: sea donde sea, el puntaje termina en un campo de la ficha.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-diagrama-4))

Escribir el puntaje de vuelta es el paso que se olvida. El programa de la práctica hace un `PATCH` por cuenta a `/cuentas/{id}/campos`, y esa ruta del CRM acepta solo seis campos (`segmento`, `rfm`, `clv`, `riesgo_abandono`, `riesgo_mora` y `reincidente`): un puntaje inventado por cualquiera no entra. Además, la ruta pide el permiso de escritura, que la API revisa por el rol del usuario.

*Diagrama: **De la factura al campo de la ficha.** Cinco participantes: la facturación del ERP, el archivo `facturas.csv`, el programa de Victoria con pandas, la API del CRM y la ficha con la campaña. Uno: la facturación entrega las facturas y los pagos. Dos: el programa lee la tabla y calcula recencia, frecuencia, monto y valor de vida. Tres: por cada cuenta envía un `PATCH /cuentas/48214/campos` con `{"rfm": "R3F3M3 campeon", "clv": 1046.14}`. Cuatro: la API comprueba el permiso `cuentas:escribir` y guarda los campos; devuelve 200 con la cuenta. Cinco: el campo ya está en la ficha y la campaña lee «campeon» o «en_riesgo» para elegir el recorrido. Abajo a la izquierda, lo que pasa con el usuario de un vendedor: 403.* ([ver el diagrama](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html#18-diagrama-5))

Un puntaje tiene fecha de caducidad. El que se calculó el 30 de noviembre dice poco el 15 de diciembre: la práctica correcta es recalcularlo con cada corte de facturación (cada noche o cada semana, según lo que decida con él) y guardar la fecha del cálculo junto al valor. Y como todos los datos de este capítulo son inventados, ningún número de aquí es una referencia del mercado.

> **Un caso real.** Un operador FTTH de la región armó un puntaje RFM de sus clientes con seis meses de pagos y lanzó una campaña de retención solo al segmento «en riesgo». Tras dos trimestres vio que la mayoría de las bajas salían de «campeones» y «leales»: los que se iban no habían dejado de pagar; seguían pagando puntualmente hasta el último mes. El equipo agregó al puntaje el uso (la caída del consumo y de la calidad del Wi-Fi) y los reclamos recientes, y sacó una segunda lista para los clientes que pagaban bien pero estaban molestos. La lección: el RFM ordena a los clientes por lo que pagan y avisa tarde de los que se van.

Lo que te llevas: **un puntaje resume la historia de un cliente en un número que el CRM puede usar para decidir; se calcula con una regla escrita, se escribe de vuelta en la ficha y se recalcula con cada corte.**

### Pruébate

- **¿Qué mide cada letra del RFM?**
  Respuesta: La recencia, los días desde el último pago; la frecuencia, cuántas veces pagó en la ventana; el monto, cuánto dinero dejó en la ventana.
- **¿Por qué un cliente que se instaló hace dos meses no debería salir «dormido» solo por tener pocos pagos?**
  Respuesta: Porque el RFM de seis meses favorece a los clientes viejos (sesgo de antigüedad): el nuevo todavía no tuvo tiempo de pagar seis veces; por eso se le llama «nuevo» si tiene menos de tres meses y ninguna factura vencida.
- **¿Qué diferencia hay entre el CLV histórico y el predictivo?**
  Respuesta: El histórico es lo ya pagado, un hecho que castiga al cliente nuevo; el predictivo es lo que se espera que deje, con un modelo (margen, vida esperada y descuento) y supuestos.
- **Si el abandono mensual es 2,5 %, ¿cuántos meses dura en promedio un cliente?**
  Respuesta: 1 ÷ 0,025 = 40 meses.
- **Con un valor de vida de US$ 900 y la regla de tres a uno, ¿cuánto se puede gastar en conseguir un cliente?**
  Respuesta: Hasta US$ 300; la regla es un punto de partida común, no una ley.
- **Rosa pagó puntualmente hasta que se dio de baja. ¿Qué dato del capítulo sí avisaba?**
  Respuesta: El uso: su calidad de Wi-Fi bajó de 87 a 67 y su consumo cayó entre junio y agosto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la fuga de datos (*data leakage*) y por qué calcular un puntaje con datos posteriores a la fecha de corte lo vuelve engañoso?
   Pista: busca «data leakage machine learning ejemplos».
2. ¿Qué es el sesgo de supervivencia y cómo puede inflar el valor de vida que se calcula solo con los clientes que siguen?
   Pista: busca «survivorship bias customer lifetime value».
3. ¿En qué se diferencia una plataforma de datos de clientes (CDP) de una bodega de datos?
   Pista: busca «CDP vs data warehouse».
4. ¿Qué es el modelo `BG/NBD` y en qué se diferencia del CLV con abandono constante?
   Pista: busca «BG/NBD customer lifetime value».

### Para saber más

- [RFM (market research), Wikipedia (inglés)](https://en.wikipedia.org/wiki/RFM_%28market_research%29) · lectura
- [Customer lifetime value, Wikipedia (inglés)](https://en.wikipedia.org/wiki/Customer_lifetime_value) · lectura
- [Customer data platform, Wikipedia (inglés)](https://en.wikipedia.org/wiki/Customer_data_platform) · lectura
- [pandas: qcut (inglés)](https://pandas.pydata.org/docs/reference/api/pandas.qcut.html) · referencia
- [Gestión remota de equipos (ACS)](https://aaramirez.github.io/gestion-remota-de-equipos/) · curso
