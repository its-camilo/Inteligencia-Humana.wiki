# Inteligencia Humana

**Inteligencia Humana** es una plataforma de tutorías entre pares de la Universidad Nacional de Colombia (UNAL). Conecta a estudiantes que buscan apoyo académico con tutores pares, facilitando la reserva, el pago y el seguimiento de sesiones de tutoría.

## Equipo

- **G2 Reboco**

## Stack tecnológico

- **Frontend:** React + TypeScript + Vite
- **Backend:** Django + Django REST Framework (DRF)
- **Base de datos:** PostgreSQL

## Flujo de ramas

El trabajo se organiza con el siguiente flujo de ramas:

`feature/*` → `develop` → `production`

- Las nuevas funcionalidades se desarrollan en ramas `feature/*`.
- Las ramas `feature/*` se integran en `develop` para su revisión e integración.
- Una vez validado, el código pasa de `develop` a `production`.

Consulta [[Flujo de trabajo]] para más detalles.

## Despliegue

- **Frontend:** Vercel
- **Backend:** Oracle VPS

Consulta [[Despliegue]] para más detalles.

## Pagos

Los pagos se procesan con **Wompi**, usando **Pagos a Terceros** para distribuir los fondos correspondientes a los tutores.

Consulta [[Pagos Wompi]] para más detalles.

## Calendario y recordatorios

- Calendario de **Tutorías** para gestionar la disponibilidad y las sesiones programadas.
- Recordatorios por correo mediante **Gmail**.

## Asistente IA

La plataforma incluye un asistente de inteligencia artificial basado en **RAG** (generación aumentada por recuperación), con modelos servidos a través de **OpenRouter**.

## Páginas de la wiki

- [[Arquitectura]]
- [[Flujo de trabajo]]
- [[Despliegue]]
- [[Pagos Wompi]]
- [[Seguridad]]
