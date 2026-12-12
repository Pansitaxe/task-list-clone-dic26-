# Task List Beta

Aplicacion beta de lista de tareas hecha con Django.

> Estado: en desarrollo. La base de datos usa SQLite y la interfaz actual permite listar tareas.

## Requisitos

- Python 3.12 o superior
- pip

## Instalacion

Desde la carpeta del proyecto:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirement.txt
python manage.py migrate
python manage.py runserver
```

Abre `http://127.0.0.1:8000/tasks/`.

## Comandos utiles

```powershell
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py test
```

El panel de administracion esta disponible en `http://127.0.0.1:8000/admin/`.

## Funciones actuales

- Modelo `Task` con titulo y fechas de creacion/modificacion.
- Vista de lista de tareas.
- Integracion con el panel de administracion.
- Base de datos SQLite.
