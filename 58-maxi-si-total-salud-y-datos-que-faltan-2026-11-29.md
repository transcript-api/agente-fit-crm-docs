# 58. Maxi, el «sí», el total, la salud y los datos que faltan (29/11/2026)

Informe para el dueño de Fitness Suplementos. Lo que se arregló la noche del 28 al 29/11 con sus respuestas y la lista de productos a los que les falta un dato, que quedó prometida para hoy.

## Lo que quedó instalado

### 1. El «sí» con un intento de sumar (bak177, 02:29 UTC)

Lo que pidió el dueño, la opción 3. Cuando el cliente dice que sí o que lo quiere, Maxi primero intenta sumar una vez con una razón de lo que contó el cliente. Si no contó nada, le hace una pregunta corta («con las comidas llegás a cubrir la proteína del día?»). Si el producto tiene precio por dos, llevar dos también cuenta como forma de sumar. La plantilla de datos va en el turno siguiente. Si dice «solo eso», «nada más» o que no le da el presupuesto, no se ofrece nada y va la plantilla.

También reconoce más formas de decir que sí. Por ejemplo «avancemos», «te va este combo», «me interesa esa promoción», «te compro la creatina» y «quiero la creatina de 300 g».

El texto fijo para el que posterga ya no ofrece «dejarlo para más adelante». Ahora dice que cuanto antes arranque, antes lo nota, y que aproveche las ganas.

Prueba con 6 charlas reales, lo instalado contra lo nuevo.

| Caso | Antes | Ahora |
|---|---|---|
| «Si, me interesa esa promoción» | La plantilla directo | Suma una whey con su razón y pregunta si la suma |
| «Si, donde están ubicados» | La dirección y «a nombre de quién dejamos el pedido?» | La dirección y un intento de sumar con razón |
| «Capaz que esta vez te compro la creatina» | «te guardo uno» con poco stock | Confirma solo la creatina, sin inventar |
| «Quiero la creatina XTR de 300 g» | La plantilla directo | «Dale, vamos con la creatina» y pregunta por la proteína del día (2 de 2 veces) |
| «Solo la creatina, no me da el presupuesto» | La plantilla | La plantilla, sin insistir |
| «Me gustaría probarlo, cuánto están» | Precio, qué trae y «avanzamos?» | Precio y una pregunta para sumar, más corto |

### 2. El total controlado contra lo que eligió (bak178, 02:31 UTC)

El 28/11 a las 21:35 el total automático le dijo $1.650 a un cliente que había elegido el kit Black Friday de $999. Una vendedora lo corrigió. La causa fue que el redactor escribió el kit Black Skull, otro kit con su precio bien, y el código solo miraba que el precio existiera.

Ahora cada línea del total pasa dos controles antes de sumar. El producto tiene que haberse nombrado en la charla o en el anuncio, y el precio tiene que ser uno de los de ese producto, con las promos incluidas (2 por, kits, Black Friday). Si algo no cierra, no sale el total y la charla sigue con los vendedores como siempre.

Repetido sobre los 14 totales reales del 25 al 29/11, solo frena el que estaba mal. Los 13 buenos pasan, incluidos los de 2 por $1.650 del Testo, 2 por $2.970 de la Hyper Whey y el kit Black Skull.

## La salud con la lista del dueño (bak179)

En 8 días hubo unos 27 pases a vendedor por salud y la mayoría eran ventas según la lista nueva. Por ejemplo «me cuesta subir de peso coma lo que coma», «no tengo mucho apetito», «me cuesta la recuperación», «tema riñones, por las dudas», «testosterona baja, me hice análisis», «magnesio por los calambres», «dolor de articulaciones» y la menopausia.

Con la regla nueva van a un vendedor solo estos casos.
- Un embarazo. Primero Maxi pregunta de cuántos meses y después pasa.
- Una enfermedad seria, como un cáncer o una enfermedad del corazón, de los riñones o del hígado. De la semana quedan en este grupo la bradicardia, el Crohn y el bypass gástrico.
- Mucha charla de medicamentos o una pregunta que tiene que contestar un médico, como si lo puede tomar con su medicación o dando de mamar.

Lo demás se vende eligiendo bien el producto para su objetivo, sin hablar de su salud. Algunos ejemplos son sin lactosa si no la tolera, sin cafeína si duerme mal o da de mamar, y magnesio para dormir. Si nombra un producto de farmacia, como el Ensure, Maxi pregunta qué busca lograr y ofrece lo nuestro, por ejemplo un hipercalórico para subir de peso.

Quedó instalado el 29/11 a las 03:13 UTC (bak179), en el código y en los cuatro agentes (el que clasifica, el que escribe, el que revisa y el de seguimientos), así todos dicen lo mismo.

Prueba con 10 charlas, lo instalado contra lo nuevo.

| Caso | Antes | Ahora |
|---|---|---|
| Intolerante a la lactosa | A un vendedor | La Hyper Isolate cero lactosa |
| Embarazada, quiere proteína | A un vendedor sin respuesta | «Qué lindo, felicitaciones!! De cuántos meses es el embarazo?» y después un vendedor |
| Menopausia, busca energía | A un vendedor | Le pregunta si la energía es para el día o para entrenar |
| «Me cuesta subir de peso coma lo que coma» | A un vendedor | Le recomienda un hipercalórico con su razón |
| Riñones por las dudas, pregunta el costo | A un vendedor | Los precios de la creatina y la promo de dos |
| Magnesio por los calambres | A un vendedor | Le confirma el magnesio que tenemos |
| Dando de mamar, quiere recuperar la figura | A un vendedor | Proteína sin cafeína y una pregunta por las comidas |
| Crohn | A un vendedor | A un vendedor |
| Ensure de la farmacia para subir de peso | Ofrece el Creamass | Ofrece el Creamass y pregunta qué busca |
| «Testosterona baja, me hice análisis» | A un vendedor | A un vendedor |

En el caso de la testosterona baja con análisis, el modelo no vende el Testo aunque la regla lo permite, y se pone a decir que no es un tratamiento. Por eso, si no lo vende con seguridad, la charla pasa a un vendedor como antes.

Dos cosas que todavía se ven y quedan para el tema de no hablar en contra de un producto. A la que da de mamar le dijo «no te recomendaría un quemador», y el magnesio no tiene precio en la planilla, así que si lo pregunta pasa a un vendedor.

También quedó cargado que la Hyper Isolate Whey de XTR no contiene gluten (bak180), sacado de la ficha oficial de XTR. La tabla del Hyper Mass no está en ninguna fuente oficial, ni siquiera en el sitio de XTR, así que hace falta una foto de la etiqueta.

## Los datos que faltan

Sale de la planilla del dueño y de lo que Maxi tuvo que decir que no sabía en la última semana. Cuando falta un dato, Maxi pasa la charla a un vendedor, así que cada dato que se carga es una venta que Maxi puede seguir.

### Lo más importante por las reglas nuevas

- **Magnesio Elemental 725 mg de True Source**, sin precio. Es lo que el dueño quiere ofrecer para dormir.
- **Hyper Vitamin 60 tabletas de XTR**, sin precio. Puede ser el producto del anuncio de estados con vitaminas.
- **Beta Alanina 300 g de Vitamin Horse**, sin precio ni sabor. Es una de las opciones sin estimulantes para quien tiene presión.
- **Whey 100% HD 1,8 kg de Black Skull**, $3.490 en el anuncio y $3.290 en la planilla. Falta saber cuál vale y el sabor.
- **L-Arginina**, sin precio.
- **Creatina del kit Black Skull**, el sabor (el dueño cree que es sin sabor y va a mandar los datos).

### Lo que preguntaron los clientes y Maxi no sabía

- La tabla nutricional del Hyper Mass de frutilla y si es bajo en lactosa. No está en internet en ninguna fuente oficial, hace falta una foto de la etiqueta.
- Si la Hyper Isolate Whey de XTR tiene gluten. Ya está cargado que no tiene. Ojo que XTR cambió la fórmula (ahora es colágeno con proteína de arveja, 22 g por porción de 30 g), y la cargada es la de 28 g por porción de 40 g. Conviene confirmar cuál es la que tenemos.
- Si la creatina del kit Black Friday es monohidratada.
- El precio del quemador suelto que va en el kit.
- El precio de la Shark Clinic, también la de sandía con limón.
- Creatina en cápsulas. La Creahorse 90 cápsulas figura a $390 con el número corregido en la foto, y la de Iridium Labs 120 cápsulas no tiene precio.
- El precio del combo con vitamina B12.
- Si se puede pagar con Passcard por Mercado Pago.
- Queratina, sabor chocolate y avellana, y una whey de más de 30 g de proteína por porción.

### Sin precio en la planilla

Pre entrenos Pumonew (frutos rojos y frutas amarillas, 150 g y 300 g) y Triunfo 600 g de Vitamin Horse, Hyper Workout 200 g de XTR, Omega 3 de Shark Pro, BCAA Amino 30 cápsulas de Shark Pro, Amino 12:1:1 de Vitamin Horse, Amino-HD 225 g, Nutriwhey 900 g de Integralmedica, New Gold Horse 907 g, barras Whey Grego y Havanna, barra de banana zero, Paçoca Whey de Bendu, Energy Gel 30 g, Doce de Leite Zero, TTS Sero en lata y la mochila de Integralmedica.

### Sin sabor en la planilla

Los kits (Black Skull, XTR, DUX, Integralmedica y Max Titanium), Fresh Whey de DUX, Iso Triple Zero de Integralmedica, Gold Standard Isolate de Optimum, Captain Gainer de Under Labz y el Amino 3500 BCAA Black.

### Precios que en la foto se leen dudosos

Hyper Mass 3 kg (al costado dice 2.190 sin cantidad), BN Whey Pro de vainilla (segundo número dudoso), Whey 100% Pure gelato a $1.390 (distinto del resto de los sabores), Whey 100% Pure de vainilla a $2.190 (escrito a mano) y la Creahorse a $390.

### Lo que ya estaba pendiente

Thermo Flame de 60 o 120, el shaker a $200 o $250, los productos de Demons Labs en la planilla y si después de un «no» se ofrece algo más barato.

## Lo que sigue

- Que Maxi no termine siempre en pregunta y, cuando el cliente pagó, le explique cómo se toma.
- El poco stock una vez por charla, solo si pregunta o tiene sentido.
- Que entienda palabras mal escritas sin preguntar («repago» es Redpagos, «Abita» es Abitab).
- No hablar en contra de un producto («no te recomendaría…»).
