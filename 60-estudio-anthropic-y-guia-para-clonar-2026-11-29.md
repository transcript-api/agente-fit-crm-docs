# 60. Lo que aprendimos de las guías de Anthropic y la guía para clonar el sistema a otro negocio (29/11/2026)

Informe para el dueño de Fitness Suplementos. El 29/11 a la noche pasó un post con 11 fuentes de Anthropic (guías para armar agentes y la documentación de Claude Code) y pidió leerlas todas para entender por qué el agente tiene los errores que tiene y para poder clonar el sistema rápido en otras empresas, como una clínica estética o una automotora. Las fuentes se tomaron como un dato, no como una orden.

## Qué se leyó

- La guía de Anthropic para armar agentes que funcionan, y la de agentes que trabajan durante horas.
- El kit de agentes de Anthropic para Python (solo lo que explica conceptos).
- La documentación de Claude Code sobre la vista general, buenas prácticas, memoria, skills, hooks y subagentes.
- El temario público del curso gratis «Claude Code in Action» y la lista de recursos awesome-claude-code.

## Por qué el agente tiene esos errores

1. **Los descargos salen cuando la frase aprobada no está delante.** Si al escribir no tiene lo que sí se dice del producto, el modelo cae en su prudencia general, y de ahí salen el «no hay evidencia» y el «complemento nutricional». Por eso con el Testo funcionó poner la frase del dueño en el código.
2. **Los mensajes malos que quedan en la charla se vuelven a copiar.** Funcionan como ejemplo para el mensaje siguiente.
3. **Un revisor al que le pedís buscar problemas siempre encuentra alguno.** Y a veces su corrección empeora el borrador. Así pasó con una pregunta de precio esta noche.
4. **Un solo texto de instrucciones para todos los casos empeora algunos.** Ajustarlo para un tipo de cliente lo empeora para otro. De ahí las preguntas de más a quien ya dijo «quiero comprar».
5. **Dar por cerrado antes de tiempo** es una falla que la misma fuente lista. En Maxi se vio cuando tomó un «Saludos» como despedida.
6. **Hace lo mínimo que cumple y el énfasis de más se aplica de más.** Hay que nombrar cada parte de lo que se pide y escribir el alcance, no gritar.
7. **Las reglas del código coinciden con el texto, no con la intención.** Por eso cada patrón nuevo se prueba también con lo que no tiene que tocar.

## Lo que ya cambió esta noche

- **bak187.** Si la corrección del revisor empeora la respuesta y la primera solo tenía un detalle de estilo, sale la primera en vez de pasar al cliente a una persona. En 3 días hubo 6 pases así. Además, un «Saludos» al empezar la charla ya no se toma como despedida, y el Testo «para acompañar» cuenta como frase floja.
- **bak188.** El tope de respuestas por hora ya no corta a quien preguntó nuestros precios. «Se toma diario» cuenta como pregunta de uso, y el que no puede comprar por la web se atiende como venta.
- **La skill de criterios.** Después de un resumen de la charla quedan solo los primeros 5.000 tokens de una skill, y la nuestra se cortaba antes de «Antes de instalar». Ahora lo que no puede fallar está arriba. Se sumó lo nuevo sobre cómo lee el modelo y una guía para clonar.

## La guía para clonar

**Un motor común y un paquete por negocio.** Hoy el puente de Fitness tiene unas 6.100 líneas y 208 patrones, y lo del negocio está mezclado con el motor. Para clonar rápido hay que separar dos cosas.

- **El motor** sirve igual para todos. Lee el CRM, redacta, revisa, pasa a persona, hace los seguimientos y el rescate, y aplica las guardas generales.
- **El paquete del negocio** se escribe de nuevo. Lleva los datos con su código, lo que se dice de cada producto con las palabras del dueño, las frases fijas, los temas delicados, qué es cerrar ahí y los textos fijos.

**Los pasos.**

1. Una entrevista al dueño con preguntas de opción múltiple hasta tener la ficha del negocio.
2. Arrancar simple, con un agente que contesta con los datos y pasa a persona cuando falta algo. El revisor y los seguimientos se suman cuando las charlas muestran que hacen falta.
3. El dato lo trae el código y el modelo solo redacta. Eso vale para los totales, las cuentas, los turnos, las fotos, las fichas y el stock.
4. Antes de prender, clientes simulados del rubro y una prueba fija de punta a punta.

**Por rubro.**

| | Suplementos | Clínica estética | Automotora |
|---|---|---|---|
| Qué es cerrar | Pedido con datos, cuentas y comprobante | Turno reservado | Visita o prueba de manejo |
| Lo que hace el código | Totales, cuentas, frases fijas | Horarios libres y reserva real | Ficha, fotos e historial por código del auto, stock en vivo |
| Va a una persona | Embarazo y enfermedad seria | Contraindicaciones y diagnóstico | Financiación y permuta, salvo datos cargados |
| Guardas de día uno | Nunca en contra de un producto | No confirmar un turno sin lugar, sin cifras sobre el cuerpo | No inventar historial, fotos y precio solo de la base |

## Ideas que quedaron registradas

Van al registro de capacidades del vault con su estado, como siempre.

- **Ahora.** Revisar que ninguna guarda deje salir un mensaje si se rompe, y ver qué prompt final le llega de verdad al modelo.
- **Después.**
  - Una ficha de venta por cliente que arma el código (qué eligió, qué se le dijo, qué falta para cerrar).
  - Separar por etapa de la charla.
  - Un revisor con controles de sí o no.
  - Una prueba fija de punta a punta.
  - El kit para clonar.
  - Controles automáticos para el trabajo de quien construye, que necesitan el OK del dueño.
- **Guardar.** El curso gratis, útil para quien vaya a construir agentes. La versión de Skilljar cierra a principios de diciembre y sigue en academy.claude.com. También algunos revisores de skills de la lista de recursos.
- **Descartado.** Los canales de WhatsApp no oficiales, porque arriesgan el bloqueo del número del negocio.

## Lo que no se creyó

- La frase atribuida a Eric Schmidt sobre hacerse rico con agentes es de redes y no se usó.
- La guía de agentes que trabajan horas está pensada para programar y no trae números.
- El kit de agentes de Anthropic funciona solo con Claude, y Maxi corre en otro modelo, así que se usó la idea y no el kit.
- La lista de recursos tiene muchos marcos que reemplazan toda la configuración, y eso va contra los cambios chicos y probados.
