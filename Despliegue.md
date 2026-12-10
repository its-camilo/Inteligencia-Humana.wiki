# Despliegue

Inteligencia Humana, la plataforma de tutorías entre pares de la UNAL del equipo **G2 Reboco**, se despliega en dos entornos según el componente.

## Frontend: Vercel

- El frontend, construido con **React + TypeScript + Vite**, se despliega en **Vercel**.
- Vercel sirve la aplicación web que usan estudiantes y tutores pares.

## Backend: Oracle VPS

- El backend, construido con **Django + Django REST Framework (DRF)**, se aloja en un **Oracle VPS**.
- La base de datos es **PostgreSQL**.

## Relación con el flujo de ramas

El código llega a producción siguiendo el flujo de ramas del proyecto:

`feature/*` → `develop` → `production`

La rama `production` contiene la versión que se despliega: el frontend en Vercel y el backend en el Oracle VPS. Ver [[Flujo de trabajo]].

## Servicios externos en producción

- **Wompi** para los pagos, con Pagos a Terceros. Ver [[Pagos Wompi]].
- **Gmail** para los recordatorios por correo de las tutorías.
- **OpenRouter** para los modelos del asistente IA basado en RAG.

## Páginas relacionadas

- [[Home]]
- [[Arquitectura]]
- [[Flujo de trabajo]]
- [[Pagos Wompi]]
- [[Seguridad]]
