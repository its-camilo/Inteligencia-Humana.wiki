# Google Calendar

- Al conectar el permiso, las tutorías agendadas entran solas a un calendario secundario llamado **«Tutorias»**, con enlace de Google Meet, invitado y recordatorios de 1 día y 1 hora.
- Sincronización continua: agendar crea/actualiza el evento; cancelar o entregar el cupo lo quita; los eventos huérfanos se limpian al reconectar.
- Botón **«Resincronizar calendar»** en Mis tutorías para forzar la puesta al día (pide el permiso si falta, desde el clic).
- El enlace «Ver evento» abre la cuenta UNAL (`authuser`), no la cuenta predeterminada del navegador.
- Si Google revoca el permiso, Mis tutorías avisa y ofrece reconectar; sin permiso no se abre ninguna ventana sola.
- Alcances pedidos: `calendar.events`, `calendar.app.created`, `calendar.calendarlist.readonly`.
