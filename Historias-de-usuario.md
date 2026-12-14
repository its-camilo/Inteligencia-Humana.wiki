# Historias de usuario

Estado verificado en producción. Detalle completo en `docs/TRAZABILIDAD.md` del repo.

| HU | Historia | Dónde se ve | Estado |
|---|---|---|---|
| HU-01 | Registro con rol y consentimiento (Ley 1581) | `/registro`, Google @unal.edu.co | En producción |
| HU-02 | Ver y editar perfil | `/perfil` | En producción |
| HU-03 | Materias que enseña el tutor | `/perfil` | En producción |
| HU-04 | Experiencia del tutor | `/perfil` | En producción |
| HU-05 | Disponibilidad semanal | `/perfil` | En producción |
| HU-06 | Buscar tutores por materia y horario | `/tutores` | En producción |
| HU-07 | Perfil público del tutor | `/tutores/:id` | En producción |
| HU-08 | Pedir una tutoría | Perfil del tutor, `/publicar` | En producción |
| HU-09 | Aviso de solicitudes al tutor | `/avisos` + correo | En producción |
| HU-10 | Aceptar o rechazar solicitudes | `/mis-tutorias` | En producción |
| HU-11 | Estado de mis solicitudes | `/mis-tutorias` | En producción |
| HU-12 | Tutorías programadas y realizadas | `/mis-tutorias` | En producción |
| HU-13 | Cancelar tutoría confirmada | Hasta 15 min antes | En producción |
| HU-14 | Calificar tutoría realizada | Reseña por sesión | En producción |
| HU-15 | Calificaciones y promedio del tutor | Perfil público | En producción |
| HU-16 | Moderar reseñas | `/admin` | En producción |
| HU-17 | Recomendación con IA | `/asistente` | En producción |
| HU-18 | Gestionar cuentas | `/admin` | En producción |
| HU-19 | Gestionar materias | `/admin` | En producción |
| HU-20 | Supervisar tutorías, reseñas y auditoría | `/admin` | En producción |
| HU-21 | Confirmación de asistencia + bloqueo RF-34 | `/mis-tutorias` | En producción |

**20/20 historias del Workshop 1 + HU-21.** Fuera del alcance inicial también existen: pagos Wompi, tutorías gratuitas, chat, Google Calendar, correos, favoritos, lista de espera, métricas y servidor MCP.
