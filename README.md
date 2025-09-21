Proyecto ejemplo 'comisiones' - Django + DRF + Templates (Formulario en pasos)

Instrucciones rápidas:

- Para desarrollo sin Docker:
  1. Crear y activar un virtualenv.
  2. pip install -r requirements.txt
  3. python manage.py migrate
  4. python manage.py runserver

- Para levantar con Docker (usa Postgres):
  docker-compose build
  docker-compose up

API:
- List/Create: /api/integraciones/
- Detail/Update: /api/integraciones/<id>/

Frontend:
- Lista: /
- Nueva (Paso 1): /nueva/
- Editar Paso 2: /editar/<id>/paso2/
- Detalle: /detalle/<id>/
# ilievano
