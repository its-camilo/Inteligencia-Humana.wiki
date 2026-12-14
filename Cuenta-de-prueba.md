# Cuenta de prueba

Para revisar la plataforma sin cuenta UNAL propia existe la cuenta demo **prueba@unal.edu.co**:

- Entra por el inicio local **«Usuario y contraseña»** en `/ingresar` (la clave la entrega el equipo; no va en esta wiki).
- Es tutora validada con perfil completo y tutorías gratuitas de prueba.
- **Sin privilegios de administración:** `/admin` le niega el acceso.
- Recibe correos reales en esa dirección; no usarla para datos personales.
- Se crea/actualiza con `python manage.py create_demo_account` (la clave se lee de la variable de entorno `DEMO_ACCOUNT_PASSWORD`, nunca del repo).
