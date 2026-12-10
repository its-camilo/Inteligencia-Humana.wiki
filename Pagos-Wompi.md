# Pagos Wompi

Los pagos de Inteligencia Humana, la plataforma de tutorías entre pares de la UNAL, se procesan con **Wompi**.

## Pagos a Terceros

La plataforma usa **Pagos a Terceros** de Wompi para distribuir los fondos de cada pago, de modo que el tutor par reciba la parte que le corresponde por la sesión de tutoría.

## Flujo general

1. El estudiante reserva una tutoría en el calendario de Tutorías.
2. El pago de la sesión se procesa a través de Wompi.
3. Con Pagos a Terceros, los fondos se distribuyen al tutor correspondiente.
4. La sesión queda programada y se envían recordatorios por correo mediante Gmail.

## Notas

- La integración de pagos forma parte del backend en **Django + Django REST Framework (DRF)**, alojado en el Oracle VPS (ver [[Arquitectura]] y [[Despliegue]]).
- Las credenciales y claves de Wompi no deben publicarse en el repositorio ni en esta wiki. Ver [[Seguridad]].

## Páginas relacionadas

- [[Home]]
- [[Arquitectura]]
- [[Flujo de trabajo]]
- [[Despliegue]]
- [[Seguridad]]
