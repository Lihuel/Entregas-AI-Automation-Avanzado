# Preentrega 4 - Lihuel Salvo

## Descripción del proyecto

Workflow desarrollado en **n8n** para automatizar la gestión de correos electrónicos mediante inteligencia artificial e integración con herramientas externas.

El sistema clasifica los correos recibidos, identifica consultas que requieren respuesta, administra los contactos en HubSpot y genera notificaciones internas en Slack.

## Funcionamiento

1. **Recepción de correos:** `Gmail Trigger` detecta nuevos mensajes.
2. **Clasificación con IA:** `Groq` analiza el contenido y determina si el correo es apto para responder.
3. **Gestión de contactos:** `HubSpot` busca al remitente y permite crear o actualizar sus datos.
4. **Extracción de información:** `Information Extractor` identifica nombre y apellido del remitente.
5. **Generación de respuestas:** Un `AI Agent` redacta una respuesta a la consulta.
6. **Aprobación humana:** `Gmail HITL` solicita autorización antes del envío.
7. **Notificaciones:** Los correos no aptos generan una alerta en `Slack`.

## Integraciones utilizadas

* **Gmail:** Recepción y gestión de correos.
* **HubSpot:** Administración de contactos.
* **Slack:** Notificaciones internas.
* **Groq:** Procesamiento de lenguaje natural y clasificación mediante IA.

## Evidencias

* Se adjunta una captura de la sección **Credentials** de n8n donde se visualizan las conexiones configuradas para Gmail, HubSpot y Slack.
* También se agregan varias capturas de pantalla de las pruebas realizadas para demostrar el funcionamiento de los distintos procesos del workflow.

## Archivo del workflow

* `checkpoint4_nombre_apellido.json`: Workflow exportado desde n8n para su importación y revisión.