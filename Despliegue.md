# Despliegue

- **Front:** Vercel, desde la rama `production`. URL: https://inteligencia-humana-phi.vercel.app
- **Backend y datos:** VPS Oracle con Docker (API Django, PostgreSQL, Redis, Caddy HTTPS). API: https://api.129.213.100.174.sslip.io
- **Flujo:** rama → PR a `production` → etiquetas de revisión + CI verde (backend, front, CodeQL, E2E) → merge → Vercel despliega el front y el VPS actualiza la API con respaldo previo de la base de datos.
- **Timers en el VPS:** correos y recordatorios, sincronización de pagos pendientes, cierres de sesión, respaldos diarios y monitoreo, cada 5 minutos según el caso.
- **Verificación:** cada despliegue se prueba como usuario en el sitio en vivo, no solo por API.
- Detalle operativo en `docs/DESPLIEGUE-VPS.md` del repo. Sin secretos en esta wiki.
