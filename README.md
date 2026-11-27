# Checkpoint 4 - Integraciones avanzadas (RARA MATERIA)

Workflow de n8n que conecta el agente del proyecto integrador con tres herramientas reales: Gmail (correo), HubSpot (CRM) y Slack (canal del equipo), con autenticación OAuth2 y controles de seguridad.

## Credenciales conectadas

![ Slak OAuth2 API - HubSpot OAuth2 API - Gmail Oauth2 API] (CAPTURAS CREDENCIALES ENTREGA 4.png)

| Rol | Herramienta | Autenticación | Para qué se usa |
|---|---|---|---|
| Casilla de correo | Gmail | OAuth2 | Leer correos entrantes y crear borradores |
| CRM | HubSpot | OAuth2 | Buscar, crear y actualizar contactos |
| Canal del equipo | Slack | OAuth2 | Publicar avisos en un canal |

## Mínimo privilegio

- Gmail: solo se usan los nodos Gmail Trigger (lectura) y Create Draft. Nunca se usa la operación Send.
- HubSpot: solo operaciones sobre contactos (Search y Create or Update).
- Slack: solo se publican mensajes en un único canal.
- Permisos que otorga cada autorización: acceso completo.

## Arquitectura de la rama de correo

Gmail Trigger → ① IF anti auto-reply → AI Agent → ④ Set de limpieza y validación → ② Look up en HubSpot → IF → Create or Update → ③ Create Draft → Set mínimo → Slack

| N.º | Control | Qué previene |
|---|---|---|
| ① | IF que descarta asuntos "Auto-reply", "Out of office", "Undeliverable" y remitentes no-reply | Bucle infinito de auto-respuestas |
| ② | Búsqueda por email en HubSpot antes de escribir | Duplicados y Error 409 |
| ③ | Gmail Create Draft (nunca Send) | Envíos sin aprobación humana (human-in-the-loop) |
| ④ | Set que deja solo email, nombre, asunto y cuerpo, y un IF que valida el email | Payloads pesados y Error 400 |

## Pruebas de regresión

| Caso | Resultado |
|---|---|
| Chat: lead nuevo | OK |
| Chat: pedido de redacción | OK |
| Chat: reclamo (derivación a humano) | OK |
| Correo de contacto nuevo | OK: contacto creado, borrador y aviso en Slack |
| Correo del mismo remitente | OK: contacto actualizado, sin duplicado |
| Correo con asunto Auto-reply | OK: ignorado |

## Cómo importar

1. En n8n, importá primero `worker1_...json` y `worker2_...json` (menú ⋯ → Import from file).
2. Importá `checkpoint4_mariaeugenia_martinez.json`.
3. Asigná tus propias credenciales en cada nodo y, en los nodos `Llamar Worker 1` y `Llamar Worker 2`, elegí los workflows importados.
4. No publiques el workflow antes de probarlo: el Gmail Trigger procesa correos reales.
