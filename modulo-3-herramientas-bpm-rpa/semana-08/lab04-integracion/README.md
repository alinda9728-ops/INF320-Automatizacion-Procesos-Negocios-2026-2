# Laboratorio 4 — Integración funcional de dos o más servicios
**Curso:** INF320 — Automatización de Procesos de Negocios   
**Estudiante:** Dalis Sanchez  
**Caso de Estudio:** Click & Go (Plataforma de comercio electrónico de ventas flash)  
**Proceso Automatizado:** Gestión de Devoluciones y Reembolsos de Pedidos  

---

## 1. Evidencia de la Integración (Zapier)

![Flujo de Integración Lab 04](./modulo-3-herramientas-bpm-rpa/semana-08/Flujo-lab4-integracion.png)

---

## 2. Documentación del Flujo y Diagrama de Datos

```text
TRIGGER: Google Forms → "New Form Response" (Solicitud de Devolución - Click & Go)
PASO 1:  Google Sheets → "Create Spreadsheet Row" con los datos del cliente y pedido
PASO 2:  Gmail → "Send Email" al cliente confirmando la recepción de su solicitud

Diagrama de datos:
  Google Forms  → [marca_temporal, nombre, correo_electronico, numero_pedido]
       ↓
  Google Sheets → [Marca temporal, Nombre, Correo Electrónico, Numero de pedido]
       ↓
  Gmail Cliente → Para: {{correo_electronico}} | Asunto: "Confirmación de solicitud de devolución - Click & Go"
