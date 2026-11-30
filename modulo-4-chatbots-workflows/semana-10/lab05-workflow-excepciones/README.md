# Laboratorio 5 — Workflow con manejo de excepciones

**Curso:** INF320 — Automatización de Procesos de Negocios  
**Grupo:** 6 (Líder: Corina Pérez)  
**Estudiante:** Dalis Sanchez  
**Caso de Estudio:** Click & Go (Plataforma de comercio electrónico de ventas flash)  
**Proceso:** Gestión de Devoluciones y Reembolsos de Pedidos  

---

## 1. Evidencia del Workflow con Rama Condicional

![Workflow con manejo de excepciones](flujo-lab5-excepciones.png)

---

## 2. Diagrama del Flujo y Descripción de Cada Rama

```text
TRIGGER: Google Forms → Nueva respuesta en formulario de devolución (Click & Go)
  │
  ▼
[Validar datos / condición de la solicitud]
  ├── SI cumple condición (datos completos / caso estándar)
  │     → Registra fila en Google Sheets (Estado: "En revisión")
  │     → Envía correo de confirmación al cliente (Gmail)
  │
  └── NO cumple condición (excepción: falta dato clave / requiere validación especial)
        → Registra fila en Google Sheets (Estado: "Excepción - Revisión manual")
        → Envía alerta / correo de seguimiento para resolver la excepción
