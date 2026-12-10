# Flujo de trabajo

Esta página describe cómo trabaja el equipo **G2 Reboco** en el repositorio de Inteligencia Humana, la plataforma de tutorías entre pares de la UNAL.

## Flujo de ramas

El flujo de ramas del proyecto es:

`feature/*` → `develop` → `production`

### Ramas `feature/*`

- Cada nueva funcionalidad o corrección se desarrolla en su propia rama `feature/*`.
- El nombre de la rama debe describir brevemente el trabajo que contiene.

### Rama `develop`

- Las ramas `feature/*` se integran en `develop`.
- En `develop` se revisa e integra el trabajo del equipo antes de pasar a producción.

### Rama `production`

- Una vez validado en `develop`, el código pasa a `production`.
- `production` contiene la versión que se despliega (ver [[Despliegue]]).

## Resumen del proceso

1. Crear una rama `feature/*` para la tarea.
2. Desarrollar y probar el cambio en esa rama.
3. Integrar la rama en `develop` para revisión e integración.
4. Pasar el código validado de `develop` a `production`.
5. Desplegar desde `production`: frontend en Vercel y backend en Oracle VPS.

## Páginas relacionadas

- [[Home]]
- [[Arquitectura]]
- [[Despliegue]]
- [[Pagos Wompi]]
- [[Seguridad]]
