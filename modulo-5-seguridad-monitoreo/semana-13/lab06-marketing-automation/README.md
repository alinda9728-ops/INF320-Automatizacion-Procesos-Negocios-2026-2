# Laboratorio 6 — Campaña de Marketing Automatizada (HubSpot CRM)

**Curso:** INF320 – Automatización de Procesos de Negocios  
**Módulo:** Módulo 5: Seguridad, monitoreo y optimización continua de los procesos de negocios  
**Semana:** Semana 13 — Marketing Automation y CRM  
**Nombre:** Dalis Sánchez
**Caso de Estudio:** Click & Go (Plataforma panameña de comercio electrónico y ofertas flash)  
**Herramienta:** HubSpot CRM (Plan Gratuito)  

---

## 1. Justificación de Negocio

En un modelo de comercio electrónico dinámico basado en ventas rápidas (*flash sales*) como **Click & Go**, la velocidad de respuesta y la relevancia del mensaje determinan directamente la tasa de conversión. Gestionar manualmente el seguimiento de los usuarios interesados genera cuellos de botella operativos, pérdida de oportunidades comerciales y tiempos de espera que enfrían la intención de compra.

La implementación de esta campaña automatizada en **HubSpot CRM** responde a tres objetivos estratégicos de negocio:

1. **Aceleración del embudo de conversión (*Conciencia → Interés → Decisión → Acción*):** Al capturar los datos del cliente mediante un formulario web e iniciar de inmediato el envío de un correo personalizado, se reduce a segundos el tiempo entre el interés inicial y el llamado a la acción (*CTA*), impulsando la compra antes de que expire la oferta flash.
2. **Segmentación y *Lead Nurturing* efectivo:** Agrupar dinámicamente a los contactos registrados en los últimos 30 días permite nutrir con promociones vigentes a usuarios activos y recientes sin saturar a contactos inactivos, optimizando la tasa de apertura y conversión.
3. **Centralización CRM y cumplimiento normativo:** Registrar cada envío e interacción dentro de HubSpot brinda trazabilidad completa del recorrido del cliente (*pipeline*), mientras que la inclusión de dirección corporativa y enlace de cancelación de suscripción garantiza buenas prácticas de comunicación y cumplimiento de protección de datos.

---

## 2. Resumen de Configuración de la Campaña

| Requisito del Laboratorio | Implementación en HubSpot (Click & Go) | Detalle Técnico |
| :--- | :--- | :--- |
| **Criterio de Segmentación** | `Segmento Click & Go - Clientes últimos 30 días` | Lista activa filtrada por **`Fecha de creación es Últimos 30 días`** para aislar clientes y leads recientes. |
| **Disparador (*Trigger*)** | `Trigger - Solicitud / Oferta Flash Click & Go` | Formulario web publicado (campos: *Nombre*, *Apellidos*, *Correo\**) conectado al workflow simple **`Enviar correo luego del envío de formularios`** en estado **Activado**. |
| **Email Automatizado Personalizado** | `Seguimiento Oferta Flash - Click & Go` | Correo bajo suscripción *Marketing Email \| Marketing Information* con token personalizado **`Nombre`** (`{{ contact.firstname }}`), enlace CTA (*Ver ofertas flash en Click & Go*) y pie de página legal con opción *Darse de baja / Gestionar preferencias*. |

---

## 3. Evidencias de Ejecución

### 3.1. Segmentación de Audiencia
Se configuró el segmento activo **`Segmento Click & Go - Clientes últimos 30 días`** aplicando el filtro `Fecha de creación es Últimos 30 días` para agrupar los contactos incorporados recientemente al CRM.

![Captura de Segmentación](evidencias/01-segmentacion.png)

---

### 3.2. Trigger y Workflow Automatizado
Se creó el formulario **`Trigger - Solicitud / Oferta Flash Click & Go`** y se vinculó con el flujo automatizado **`Enviar correo luego del envío de formularios`**, verificando su activación y ejecución tras una prueba real con el contacto **`dalis sanchez`**.

![Captura del Trigger y Workflow](evidencias/02-trigger-workflow.png)

*(Opcional: si subes ambas capturas del flujo y de los envíos, coloca aquí la segunda imagen:)*

![Captura de Ejecución y Envíos](evidencias/03-prueba-envio.png)

---

### 3.3. Email Automatizado Configurado
Se diseñó el correo **`Seguimiento Oferta Flash - Click & Go`** integrando:
* **Saludo personalizado:** Ficha dinámica de contacto **`Nombre`**.
* **Contenido relevante y CTA claro:** Invitación directa a revisar el estado de la solicitud y aprovechar las ofertas flash mediante el enlace *Ver ofertas flash en Click & Go*.
* **Pie de página legal:** Dirección física de la empresa en Ciudad de Panamá y enlace para cancelar suscripción o gestionar preferencias.

![Captura del Email Configurado](evidencias/04-email-configurado.png)
