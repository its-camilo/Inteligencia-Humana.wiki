# Pagos y reembolsos

## Cobro con Wompi
- Sin apartado de cupo: el cupo se confirma solo cuando Wompi aprueba el pago (webhook con firma verificada). Abandonar el checkout no deja nada pendiente.
- Precio pago por persona: $2.000 a $500.000 COP. Precio $0 = tutoría gratuita, sin Wompi, confirma al instante.
- Un solo correo de confirmación por inscripción, con el precio.
- Cobro real de $2.000 COP aprobado en producción el 11 dic 2026.

## Reembolsos (semiautomáticos)
El sistema nunca devuelve dinero por su cuenta.
1. El pago queda «por reembolsar» (`REFUND_PENDING`) al cancelarse la tutoría, retirarse la publicación, entregarse un cupo ya pagado, ante cobro duplicado o webhook tardío sin cupo.
2. El admin decide en `/admin` → Reembolsos: ejecutar la devolución total con la API de Wompi (si falla, queda pendiente con motivo y se reintenta) o marcarla devuelta por fuera, con auditoría. Junto al usuario se ven su correo y teléfono.
3. Un reembolso hecho o en proceso no se repite. Si Wompi anula el cobro, el pago pasa solo a reembolsado.

Nota: la API de reembolsos de Wompi está documentada en su sección Sandbox; si en producción no responde, se devuelve por fuera y se marca manual.

## Desembolsos a tutores
Tras la tutoría, el tutor sube evidencia y solicita el pago; administración aprueba y registra la transferencia manual con referencia.
