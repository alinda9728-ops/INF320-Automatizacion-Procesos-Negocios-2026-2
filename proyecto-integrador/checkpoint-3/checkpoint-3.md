# Checkpoint 3 — Asistente Virtual en Landbot (*Click & Go*)

* **Curso:** INF320 — Automatización de Procesos de Negocios
* **Integrante / Evidencia:** Dalis Sanchez
* **Caso de estudio:** *Click & Go* (E-commerce de ofertas flash en Panamá)
* **Proceso asociado:** Gestión Manual de Devoluciones y Reembolsos de Pedidos

## 1. Arquitectura del Flujo Conversacional
El asistente virtual fue construido desde cero en **Landbot** iniciando en el bloque **Starting point** hacia un menú principal de botones con tres intenciones principales:
1. **Consultar estado de pedido:** Solicita el número de pedido mediante un bloque *Ask a question* guardado en el campo `@numero_pedido` y devuelve una respuesta dinámica con el estado del pedido e indicación para gestionar devoluciones.
2. **Información de Producto y Devolución:** Informa sobre la disponibilidad limitada de ofertas flash según stock vigente y el proceso de devolución, presentando un submenú con `Hablar con agente` y `volver al menú principal` para mantener la continuidad dentro del chat sin obligar al usuario a salir.
3. **Hablar con un agente:** Redirige al usuario a un mensaje de escalado con un agente humano de soporte de *Click & Go* dentro de la misma conversación.

## 2. Capturas de Pantalla / Evidencias
* **Chat en vivo (Landbot):** [Abrir asistente de Click & Go](https://landbot.online/v3/H-3569281-2FAY88DMTP2S853O/index.html)
* **Diagrama general del flujo en Landbot:** ![Flujo Landbot Click & Go](flujo-landbot.png)    
* **Prueba Intent 1 — Consulta de pedido (`1621`):** ![Prueba estado de pedido](prueba1.png)
* **Prueba Intent 2 — Información de Producto y retorno al menú:** ![Prueba información de producto](prueba-2.png)
* **Prueba Intent 3 — Escalado a agente humano:** ![Prueba hablar con un agente](prueba-3.png)

## 3. Casos de Prueba Ejecutados

| ID | Intent / Ruta | Entrada / Acción de Prueba | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CP-01 | Consultar estado de pedido | Clic en *Consultar estado de pedido* + `1621` | Guardar `1621` en `@numero_pedido` y mostrar estado de prueba | Guardó `1621` y mostró el estado y opción de devolución | Exitoso |
| CP-02 | Información de Producto y Devolución | Clic en *Información de Producto y Devolución* | Mostrar info de stock/devoluciones y opciones de seguimiento | Mostró la información y el menú secundario | Exitoso |
| CP-03 | Retorno al menú principal | Clic en *volver al menú principal* | Regresar al saludo y botones principales sin salir del chat | Volvió al menú principal de *Click & Go* | Exitoso |
| CP-04 | Hablar con un agente | Clic en *Hablar con un agente* | Mostrar mensaje de atención humana dentro del chat | Mostró la confirmación de atención con agente humano | Exitoso |
