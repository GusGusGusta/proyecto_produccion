## Auditoría del Código
- Corregir `Flask(_name_)` por `Flask(__name__)` y definir `static_folder` en `app.py:13`.
- Eliminar import no usado `flask_pymongo.PyMongo` y añadir `from pymongo import MongoClient` (se usa en `app.py:16`).
- Reemplazar el contenido de `.env` (actualmente es código Python con credenciales) por variables `MONGO_URI` y `SECRET_KEY`; dejar de exponer credenciales.
- Revisar uso de `ObjectId`: mantener `from bson import ObjectId` pero quitar el paquete externo `bson` para evitar conflicto con `pymongo` (`requirements.txt:11`).
- Confirmar rutas y templates: los nombres usados en `render_template(...)` existen en `templates/` y los estáticos en `static/`.

## Dependencias y Configuración
- Actualizar `requirements.txt` eliminando `bson==0.5.10`; mantener `Flask`, `pymongo`, `dnspython`, `python-dotenv`, `Werkzeug`, `pandas`, `XlsxWriter`.
- Opcional para pruebas: añadir `pytest` y `mongomock` sólo para entorno de desarrollo.
- Configurar `app.secret_key` desde `SECRET_KEY` estable (no aleatorio) para sesiones consistentes en serverless.
- Añadir ajustes seguros: `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_HTTPONLY`, `SESSION_COOKIE_SAMESITE='Lax'` leídos de entorno.

## Pruebas y Validación
- Crear pruebas de humo con el cliente de pruebas de Flask para:
  - Acceso a `/login` (GET/POST) y redirecciones por rol.
  - CRUD de `usuarios`, `boxes`, `piezas` con DB simulada (`mongomock`).
  - Endpoints de informes y exportaciones (verificar respuestas y tipos MIME de Excel).
- Ejecutar pruebas localmente; validar que no haya excepciones y que las redirecciones funcionen.

## Preparación para Producción
- `.env` local: definir `MONGO_URI` y `SECRET_KEY`; no incluir código ni credenciales en claro.
- Vercel (Variables): crear `MONGO_URI` y `SECRET_KEY` en `Production` y `Preview`.
- Rotar las credenciales del clúster MongoDB expuestas en el repo.
- Revisar índices sugeridos en MongoDB (opcional): `produccion` (`codigo_pieza`, `modo`, `fecha`), `piezas` (`codigo`), `usuarios` (`usuario`).
- Desactivar `debug=True` en producción y habilitar logs mínimos.

## Despliegue en Vercel
- Actualizar `vercel.json` (actualmente redirige a `index.html`, propio de SPA) a configuración Python:
  - Builds: `[ { "src": "app.py", "use": "@vercel/python" } ]`
  - Routes: `[ { "src": "/(.*)", "dest": "app.py" } ]`
- Verificar build sin errores en Vercel; confirmar que los estáticos (`static/`) y `templates/` funcionan.
- Pruebas de humo en producción: `/login`, flujos por rol, exportaciones Excel.

## Entregables
- Código corregido y seguro (`app.py`, `requirements.txt`, `.env` formato correcto).
- Proyecto desplegado en Vercel con URL pública.
- Detalle de variables de entorno necesarias (`MONGO_URI`, `SECRET_KEY`).
- Informe breve de pruebas realizadas y estado de funcionalidades.

¿Confirmas que proceda con estas acciones? Al aprobar, implemento los cambios, ejecuto pruebas, despliego en Vercel y te entrego la URL pública con verificación de funcionamiento integral.