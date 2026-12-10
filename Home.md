# Inteligencia Humana

**Inteligencia Humana** es una plataforma de tutorías entre pares de la Universidad Nacional de Colombia (UNAL). Conecta a estudiantes que buscan apoyo académico con tutores pares, y cubre todo el ciclo de una tutoría: descubrimiento de tutores y materias, reserva en el calendario de Tutorías, pago en línea, recordatorios por correo y un asistente de IA de apoyo.

Esta wiki es la **documentación técnica completa** del proyecto.

## Equipo

- **G2 Reboco**

## Stack tecnológico

| Capa | Tecnología |
| --- | --- |
| Frontend | React + TypeScript + Vite |
| Backend | Django + Django REST Framework (DRF) |
| Base de datos | PostgreSQL |
| Despliegue frontend | Vercel |
| Despliegue backend | Oracle VPS (Podman + Caddy) |
| Pagos | Wompi (checkout, webhook y Pagos a Terceros) |
| Correo | Gmail (recordatorios de tutorías) |
| Asistente IA | RAG con modelos servidos vía OpenRouter |
| Autenticación | OAuth UNAL |

## Resumen del sistema

- **Módulos del backend:** `accounts`, `catalog`, `tutoring`, `payments`, `ai` y `notifications` (ver [[Arquitectura]]).
- **Flujo de ramas:** `feature/*` → `develop` → `production`, con CI/CD y revisión *thermo-nuclear* (ver [[Flujo de trabajo]]).
- **Pagos:** checkout de Wompi con confirmación por webhook y doble confirmación; distribución a tutores con Pagos a Terceros y respaldo manual con evidencias (ver [[Pagos Wompi]]).
- **Calendario y recordatorios:** calendario de Tutorías y recordatorios por Gmail.
- **Asistente IA:** asistente basado en RAG (generación aumentada por recuperación) con OpenRouter.

## Índice completo de la wiki

1. [[Home]] — esta página: visión general e índice.
2. [[Arquitectura]] — módulos del backend, capas del frontend, modelo de datos y decisiones de arquitectura.
3. [[API]] — referencia de la API REST (DRF): recursos, autenticación y convenciones.
4. [[Modelo de datos]] — entidades, relaciones y reglas de integridad en PostgreSQL.
5. [[Flujo de trabajo]] — ramas, CI/CD, revisión *thermo-nuclear* y propiedad de archivos.
6. [[Despliegue]] — Vercel, Oracle VPS, Podman, Caddy, PostgreSQL, variables de entorno (solo nombres) y *timers*.
7. [[Pagos Wompi]] — checkout, webhook, doble confirmación, distribución manual con evidencias y Pagos a Terceros.
8. [[Seguridad]] — OAuth UNAL, roles, admin local, Dependabot y CodeQL.
