# Checkpoint 2 — Prototipo de Automatización Funcional

**INF 320 Automatización de Procesos de Negocios · Semestre 2026-2**  
**Entrega: Semana 9 · Peso: 25% del proyecto integrador**

---

## Datos del equipo

| Campo | Información |
| :--- | :--- |
| Equipo | Nombre: Dalis Sanchez |
| Negocio | Click & Go (Plataforma de comercio electrónico de ventas flash) |
| Proceso | Gestión Manual de Devoluciones y Reembolsos de Pedidos |
| Herramienta de automatización usada | Zapier |

---

## 1. Descripción del prototipo implementado

*¿Qué automatiza exactamente el prototipo?*

El prototipo automatiza la recepción, el registro estructurado y la confirmación inicial de las solicitudes de devolución de pedidos en **Click & Go**. Cuando un cliente envía el formulario de devolución en Google Forms, el flujo captura automáticamente los datos del envío, crea una nueva fila con la información del cliente y del pedido en la hoja de control de Google Sheets, y envía un correo de confirmación al solicitante mediante Gmail. Esto reduce el ingreso manual de datos y acelera la trazabilidad inicial del caso.
- **Disparador (Trigger):** Recepción de una nueva respuesta en el formulario de solicitud de devolución (*Google Forms*).
- **Acción 1:** Registro automático de la fila con los datos del cliente y del pedido en la hoja de control (*Google Sheets*).
- **Acción 2:** Envío automático de correo de confirmación al cliente (*Gmail*).

---

## 2. Diagrama del flujo implementado

*Describe o adjunta el flujo (captura de la herramienta no-code):*

```text
TRIGGER: Google Forms ("New Form Response" — Solicitud de Devolución - Click & Go)
  │
  ▼
PASO 1: Crea una nueva fila con los datos del formulario ← Herramienta: Google Sheets ("Create Spreadsheet Row")
  │
  ▼
PASO 2: Envía correo de confirmación al cliente ← Herramienta: Gmail ("Send Email")

---

## 3. Evidencia de Funcionamiento
- **Flujo en Zapier:** *(Inserta aquí tu captura del Zap activo, por ejemplo `./evidencia-zapier-checkpoint2.png` o referencia a la captura del Lab 04).

---

## 4. Herramientas y Servicios Conectados
- **Plataforma no-code / orquestación:** Zapier.
- **Servicios integrados:** Google Forms (captura), Google Sheets (registro/control) y Gmail (notificación/confirmación).

## 5. Aporte al Proceso AS-IS → TO-BE
- **Situación AS-IS:** La recepción, transcripción a planilla y respuesta manual de solicitudes de devolución generan demoras y errores de registro en picos de ventas flash.
- **Mejora TO-BE:** Centraliza los datos desde el primer contacto, reduce el trabajo manual repetitivo en el registro y la notificación inicial, y deja trazabilidad ordenada para la validación y reembolso posterior.

## 6. Qué Falta para el Checkpoint 3
- Refinar reglas de validación, estados de seguimiento (aprobación, recepción del producto, reembolso ejecutado) y excepciones dentro del modelo TO-BE y la automatización final.
- Completar pruebas integrales con el equipo y preparar la documentación y defensa final del proyecto.

## 7. Declaración de Uso de IA
- SI se uso Gemini IA para seguir el paso a paso para el flujo de zapier.
