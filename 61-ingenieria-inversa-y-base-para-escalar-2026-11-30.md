# 61. Ingeniería inversa del agente de venta y la base para escalarlo (30/11/2026)

Informe para el dueño de Fitness Suplementos. El 29/11 a la noche pidió una ingeniería inversa de todo el sistema, como si se fuera a construir de nuevo sin los errores que viene cometiendo, más una base de conocimiento para que cualquier sesión o agente nuevo opere sin malinterpretar nada, y que sirva para llevarlo a otras empresas (clínica, automotora, agencia).

## Qué se hizo

- Tres estudios de detalle, uno del código del puente, otro con el mapa de dónde vive cada pieza y otro con los 282 errores registrados ordenados por etapa de venta y por causa.
- Un documento que junta los tres y dice cómo lo construiríamos de nuevo, con un plan para migrar sin romper.
- Una skill nueva para operar y monitorear el agente que sirve aunque la sesión arranque sin memoria. Explica qué leer primero, qué comprobar, cómo leer los audios dictados del dueño, cómo verificar un error antes de llamarlo error, el ciclo de arreglo con prueba y vuelta atrás, y el formato del reporte.
- La lista de reglas vigentes del dueño, con fecha, marcando las que cambiaron o chocan.
- Una copia de seguridad de las herramientas de prueba e instalación, que vivían en una carpeta temporal del servidor.

Todo lo privado (dónde vive cada archivo, el detalle del código y las ventas) quedó en el repositorio privado. Acá va el resumen.

## Cómo está hecho hoy

- **Las piezas.** Un puente que lee el CRM cada 15 segundos, cuatro agentes (recepción, redactor, revisor y seguimientos) y archivos de datos (catálogo, fichas, manual de venta, hoja del dueño y registro de anuncios).
- **Las guardas.** Unas 170 en 17 grupos. Un solo mensaje puede llegar a hacer 23 llamadas al modelo.
- **La historia.** 192 versiones en unas tres semanas. Hay 282 errores registrados, de los que 193 están cerrados, 53 cerrados pero sin ver con clientes reales y 36 abiertos.
- **Cuánto se reusa.** El 41 % del código sirve para cualquier negocio, el 16 % es puro Fitness y el 42 % son reglas de venta de este dueño escritas para estas charlas. Para clonarlo hoy habría que reescribir cerca del 58 %.

## Los errores por etapa de venta

| Etapa | Errores | Abiertos |
|---|---|---|
| Primer contacto y saludo | 24 | 4 |
| Descubrimiento | 11 | 3 |
| Propuesta del producto | 30 | 3 |
| Precio y promos | 25 | 10 |
| Objeciones y salud | 44 | 4 |
| Sumar al pedido | 14 | 1 |
| Cierre y datos | 23 | 3 |
| Pago y comprobante | 16 | 2 |
| Seguimientos y rescate | 40 | 3 |
| Pase a persona y posventa | 19 | 2 |
| Monitoreo y trabajo propio | 36 | 1 |

## Lo que más enseña

1. **El armado causa más errores que el modelo.** 167 de los 282 vienen de cómo está armado el sistema, por ejemplo datos que faltan o están viejos, guardas que no cubren otra forma de decir lo mismo, reglas que chocan entre capas o el estado de la venta mal leído. Los sesgos del modelo explican unos 60.
2. **Los parches pelean contra el modelo.** En siete familias de errores cada parche agarró solo las frases de esa vuelta y el modelo encontró otra forma de decirlo. Pasó con los descargos (18 parches), las postergaciones (14), el dato que falta (12), el «sí» y el «no» (12), la salud por palabra (9), el «guardado» (8) y el total (8).
3. **Contra la prudencia del modelo funcionó una sola cosa.** Poner el texto del dueño en el código. Con el dato o la nota delante, igual no afirmaba.
4. **Hay controles que dejan pasar.** De 66 lugares donde el código atrapa un error, en 19 el mensaje puede salir sin ese control (7 graves) y en 3 un cliente puede quedar sin atención.
5. **Hay capas que se contradicen.** Una instrucción de salud del 13/11 sigue en el código y choca con la regla del dueño del 29/11.

## Cómo lo construiríamos de nuevo

Son diez decisiones de diseño. Las cinco primeras tocan unas 180 de las 282 filas.

1. **Estado de venta por cliente, llevado por el código.** Guarda la etapa, lo elegido, lo ya dicho, lo ya ofrecido, la fecha de pago y quién atiende.
2. **Catálogo como consulta y promos con fecha de inicio y fin.** El Black Friday se siguió ofreciendo después del corte porque las promos no tienen fecha.
3. **Afirmaciones aprobadas por producto**, con las palabras del dueño, en la planilla.
4. **Un prompt por etapa y un solo lugar por tema**, con control de contradicciones antes de instalar.
5. **El pedido como objeto en código y un revisor de sí o no.** Del pedido salen el total, las cuotas y las cuentas. El revisor nunca empeora el borrador.
6. **Guardas declarativas que fallan cerradas**, con una sola red final sobre el texto que sale.
7. **Motor común y paquete por negocio**, para clonar editando datos.
8. **Configuración validada al arrancar**, con aviso si falta una columna o una cola del CRM.
9. **Una prueba por cada cambio y un tablero de cuántas veces dispara cada guarda**, para podar las que no sirven.
10. **Una operación que no dependa de una sola sesión.** Respaldo fuera del servidor, herramientas persistentes y alarmas de servicio y cuota.

## El orden para migrar sin romper

1. Proteger, con el respaldo, las alarmas y las fallas graves.
2. Alinear las capas que chocan, confirmando con el dueño.
3. Llevar el estado de venta en sombra una semana, sin que cambie nada de lo que sale.
4. Usar ese estado de a una familia de errores por vez, siempre pareado.
5. Pasar el catálogo a consulta y ponerles fecha a las promos.
6. Cargar las afirmaciones aprobadas en la planilla.
7. Armar los prompts por etapa.
8. Separar el motor del paquete cuando entre el segundo negocio.

## Pendiente del dueño

- Si el Black Friday terminó el 29/11 a las 20. El 30/11 se siguió ofreciendo y hay clientes en pago pendiente a ese precio.
- Dónde guardar el respaldo diario fuera del servidor.
- Las contradicciones con sus reglas.
  - La salud en el clasificador.
  - El «sin hormonas» para quien pregunta por «pre hormonal».
  - El corte de despacho, 17 o 19.30.
  - El poco stock, por cliente o por charla.
  - El humor.
  - La plantilla junto con el intento de sumar.
- Cómo arreglar la descripción del Testo en la hoja de productos.
- La porción de la creatina de 650 g.
