# 62. Maxi con memoria, base de datos y aprendizaje (04/12/2026)

El dueño pidió que todo lo que gana Maxi quede guardado, que el agente aprenda de eso y que la operación pueda crecer sin bajar el nivel. Esta página cuenta qué se armó esa noche, cómo se probó y qué queda para la próxima etapa. No tiene datos de clientes.

## Qué había antes

- La base del puente guardaba cada respuesta y su estado. El texto que escribía el redactor se perdía cuando el revisor lo frenaba.
- La ficha de cada cliente se escribía en el CRM para los vendedores. Maxi nunca la leía.
- En la base de Supabase llegaban cuatro eventos por charla: cliente nuevo, respuesta enviada sin el texto, pase y derivación. No llegaban los seguimientos, las ventas, los cortes de las guardas ni los mensajes.
- El registro de eventos del servidor se borraba solo después de una semana.

## Qué se armó

### 1. El registrador

Es un programa aparte del puente. Cada 10 minutos copia a Supabase todo lo nuevo.

- **Charlas y mensajes.** Entran los del cliente, los de Maxi y los de los vendedores, con los audios y las fotos pasados a texto.
- **Turnos.** Por cada decisión de Maxi entran el borrador, lo que dijo el revisor, la reescritura, los cortes de las guardas y si salió, pasó a persona o no salió.
- **Pases.** Cada pase a persona con su motivo.
- **Pedidos.** Cada pedido con sus productos, el total y la etapa real del negocio en el CRM.
- **Fichas.** Cada versión de la ficha del cliente.
- **Eventos.** Las guardas, los seguimientos que salieron y los que no.
- **Productos.** La planilla del dueño y el catálogo.
- **Versiones.** Una fila por cada versión de lo instalado, con el puente, los datos y los SOUL, para saber qué versión vendía qué.
- **Métricas por día.** Los niveles de cada día de Uruguay.

Solo lee el puente y el CRM. Si el registrador falla, Maxi sigue atendiendo igual.

### 2. Sin datos personales

La base no guarda nombres, teléfonos ni cuentas.

- Los textos pasan por la máscara del puente y por una segunda máscara más fuerte. Esa segunda máscara tapa cualquier número de 7 cifras o más, aunque esté pegado a letras o partido con puntos, y también tapa el titular de la cuenta, el nombre del contacto y las frases «mi nombre es» y «me llamo».
- El teléfono queda como una huella que no se puede revertir.
- Una auditoría nocturna cuenta los mensajes del día que tengan un número largo. En la primera carga encontró 94 de lo que la máscara vieja dejaba pasar, como nombres de archivo de comprobantes, un teléfono pegado a «Celu.» y cédulas, y quedaron limpios.

### 3. La carga del historial

Se cargó todo desde el primer día de Maxi, el 07/11.

| Qué | Cantidad |
|---|---|
| Tickets | 2.494 |
| Mensajes | 53.398 |
| Turnos del agente | 7.800 |
| Eventos de guardas y seguimientos | 13.925 |
| Fichas | 936 |
| Pedidos | 118, ligados a su negocio del CRM |
| Días con métricas | 28 |
| Aprendizajes propuestos (del 07/11 al 03/12) | 610 |

Los eventos de antes del 27/11, que el registro del puente ya había borrado, se recuperaron de los archivos viejos del sistema, desde el 01/11.

### 4. El agente que aprende

Corre todas las noches con el día que terminó y deja aprendizajes siempre como propuesta.

- **Ventas.** Las del día, con los mensajes de Maxi que llevaron a cada una.
- **Frenos del revisor.** Los borradores frenados, agrupados por motivo, con ejemplos.
- **Pases.** Los pases por motivo, con lo último que dijo el cliente.
- **Guardas.** Las que más cortaron, que muestran dónde se desvía el modelo.
- **Frases repetidas.** Las frases de Maxi que salen igual en muchos clientes.
- **Auditoría.** El conteo de números largos del día.
- **Recompra.** Los clientes a los que se les termina el producto en los próximos 10 días, como lista para los vendedores. No se manda nada.
- **Síntesis.** Hasta 5 aprendizajes que arma un modelo aparte, sin gastar la cuota de Maxi.

Nada se aprueba solo. El dueño aprueba por chat, el aprendizaje se reescribe como criterio y no como frase para copiar, y recién ahí Maxi lo usa. Lo que no sirve queda guardado o descartado y nunca se borra.

### 5. Lo que ahora lee Maxi

- **Su memoria del cliente.** Lee la ficha cuando la charla pasa de 20 mensajes o cuando el cliente vuelve en una charla nueva. En una charla corta no se la pasa, para que no repita lo que el cliente acaba de contar.
- **Lo aprobado por el dueño.** Lo lee una vez por hora. Si la base falla, queda la última lista y la respuesta sale igual.

## Cómo se probó

- Cada cambio del puente se instaló por separado, con pruebas propias, todas las pruebas viejas, una prueba en seco y la vuelta atrás automática si el servicio no queda activo.
- **La ficha** se probó contra lo instalado, con un cliente que vuelve.
  - Lo instalado preguntó «Qué producto habíamos visto la otra vez?».
  - Con la ficha, Maxi contestó «Te referís al kit de Hyper Whey 100% de XTR con creatina de 300 g?».
  - Con otro tema, el colágeno, las dos versiones respondieron igual.
- **El registrador** se probó primero sin escribir, después con 3 charlas revisadas a mano, y recién ahí con todo el historial.

## Lo que mostró la base el primer día

En el 03/12, la mayoría de los frenos del revisor fueron por dos cosas.

- **El Testo de lado.** Fueron 29 borradores que dejaban el Testo de lado o solo listaban sus ingredientes en vez de decir lo que hace.
- **Preguntas genéricas.** Fueron 10 borradores con preguntas que solo cambiaban el nombre del producto.

Esa misma noche se instaló un rescate para el Testo, y estos datos son la base para reescribir el SOUL del redactor.

## Qué sigue

1. **El SOUL del redactor.** Reescribirlo más corto, con lo que mostró la base, y probarlo contra lo instalado.
2. **Los aprendizajes.** Aprobar los primeros con el dueño.
3. **Los comprobantes.** Leer los comprobantes en PDF.
4. **La recompra.** Proponer con el dueño las plantillas para los clientes que se están por quedar sin producto.
