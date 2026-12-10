# Seguridad

Esta página reúne las prácticas de seguridad para Inteligencia Humana, la plataforma de tutorías entre pares de la UNAL desarrollada por el equipo **G2 Reboco**.

## Secretos y credenciales

- Nunca publicar en el repositorio ni en esta wiki claves, contraseñas ni tokens.
- Las credenciales de los servicios externos —**Wompi**, **Gmail** y **OpenRouter**— deben guardarse como variables de entorno en cada entorno de despliegue: **Vercel** para el frontend y el **Oracle VPS** para el backend (ver [[Despliegue]]).
- Si una credencial se expone, debe rotarse de inmediato.

## Pagos

- Los pagos se procesan a través de **Wompi**, con Pagos a Terceros para la distribución de fondos a los tutores (ver [[Pagos Wompi]]).
- La plataforma no debe almacenar datos de tarjetas de los usuarios.

## Datos de los usuarios

- Proteger los datos personales de estudiantes y tutores pares almacenados en **PostgreSQL**.
- Limitar el acceso a los datos de producción solo a quienes lo necesiten.

## Código y despliegue

- Seguir el flujo de ramas `feature/*` → `develop` → `production`, revisando el código en `develop` antes de que llegue a `production` (ver [[Flujo de trabajo]]).
- Mantener actualizadas las dependencias del frontend (**React + TypeScript + Vite**) y del backend (**Django + Django REST Framework**).

## Páginas relacionadas

- [[Home]]
- [[Arquitectura]]
- [[Flujo de trabajo]]
- [[Despliegue]]
- [[Pagos Wompi]]
