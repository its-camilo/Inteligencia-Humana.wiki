# Arquitectura y stack

## Stack

- **Front:** React + Vite + TypeScript, desplegado en Vercel desde la rama `production`. CSP y cabeceras de seguridad en `frontend/vercel.json`.
- **Backend:** Django + DRF en Docker sobre un VPS Oracle, tras Caddy (HTTPS).
- **Datos:** PostgreSQL y Redis en el mismo VPS. Respaldos diarios verificados con retención de 14 días.
- **Servicios:** Wompi (pagos), Gmail (correos), Google OAuth y Calendar, OpenRouter (asistente IA) y un servidor MCP de solo lectura con OAuth 2.1 + PKCE.

## Arquitectura

- **Monolito modular:** 8 apps Django (`accounts`, `catalog`, `tutoring`, `payments`, `reviews`, `notifications`, `ai`, `mcp_oauth`) más `config/`.
- **Front hexagonal:** puertos en `domain/` (p. ej. `CalendarPort`), adaptadores HTTP/Google/mock en `infrastructure/`, UI que solo consume puertos.
- **Backend por capas:** vistas DRF delgadas, lógica en servicios (`services.py`, `scheduling.py`, `attendance.py`, `lifecycle.py`).
- **Observer:** `tutoring/signals.py` emite; `notifications/receivers.py` escucha y encola avisos y correos.
- **Outbox transaccional idempotente:** correos y efectos de pago se encolan en la misma transacción del hecho; reintentar no duplica.
- **Máquina de estados** para publicación y sesión; **strategy con degradación** en el asistente IA; **bloqueo pesimista** (`select_for_update`) contra sobrecupos; **idempotencia** en el webhook de Wompi.

## CI

Backend (Django), Frontend (React), CodeQL (python y javascript-typescript), E2E Playwright y etiquetas de revisión deben pasar para llegar a `production`.
