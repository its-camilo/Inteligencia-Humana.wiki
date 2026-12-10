# Arquitectura

Inteligencia Humana es una plataforma de tutorías entre pares de la UNAL, desarrollada por el equipo **G2 Reboco**. Su arquitectura separa el cliente web, la API y la base de datos, e integra servicios externos de pagos, correo e inteligencia artificial.

## Componentes principales

### Frontend

- **React + TypeScript + Vite**
- Interfaz web para estudiantes y tutores pares.
- Desplegado en **Vercel** (ver [[Despliegue]]).

### Backend

- **Django + Django REST Framework (DRF)**
- API REST que expone la lógica de negocio: usuarios, tutorías, calendario, reservas y pagos.
- Alojado en un **Oracle VPS** (ver [[Despliegue]]).

### Base de datos

- **PostgreSQL**
- Almacena usuarios, tutorías, sesiones programadas, transacciones y demás datos de la plataforma.

## Integraciones

- **Pagos:** Wompi, con Pagos a Terceros para la distribución de fondos a los tutores. Ver [[Pagos Wompi]].
- **Calendario:** calendario de Tutorías para la disponibilidad y las sesiones programadas.
- **Recordatorios:** envío de recordatorios por correo mediante Gmail.
- **Asistente IA:** asistente basado en RAG (generación aumentada por recuperación), con modelos servidos a través de OpenRouter.

## Flujo general

```text
Usuario (navegador)
        |
        v
Frontend React + TypeScript + Vite  (Vercel)
        |
        v  API REST
Backend Django + DRF                (Oracle VPS)
        |
        +--> PostgreSQL
        +--> Wompi (Pagos a Terceros)
        +--> Gmail (recordatorios)
        +--> OpenRouter (asistente IA con RAG)
```

## Páginas relacionadas

- [[Home]]
- [[Flujo de trabajo]]
- [[Despliegue]]
- [[Pagos Wompi]]
- [[Seguridad]]
