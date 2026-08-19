# Despliegue de SINIESTROWEB en Render

## 1. Base de datos
Render ejecuta la aplicación, pero este proyecto usa MySQL. Necesitas una instancia MySQL accesible desde Internet (por ejemplo, un proveedor externo de MySQL administrado).

Importa `database.sql` en esa base de datos.

## 2. Variables de entorno en Render
Configura:
- `MYSQL_HOST`: host de tu MySQL
- `MYSQL_PORT`: normalmente `3306`
- `MYSQL_USER`: usuario
- `MYSQL_PASSWORD`: contraseña
- `MYSQL_DATABASE`: `siniestro_web_v2`
- `MYSQL_CONNECT_TIMEOUT`: `10`
- `MYSQL_SSL_DISABLED`: `false` (cámbialo solo si tu proveedor no usa TLS)

No subas un archivo `.env` al repositorio.

## 3. Configuración del Web Service
- Runtime: Python 3
- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn --bind 0.0.0.0:$PORT --workers 2 --timeout 120 app:app`
- Health Check Path: `/health`

También puedes usar el `render.yaml` incluido en este proyecto.

## 4. Verificación
- `/health` debe responder HTTP 200.
- `/ping` comprueba la conectividad básica de la aplicación.
- `/estado-mysql` muestra el estado de la conexión a MySQL.

## Importante
La aplicación ya no depende de `localhost:3307` ni de credenciales codificadas para producción.
