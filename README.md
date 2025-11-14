# Django

## Installation
Ein neuen Projektordner anlegen:
```bash
mkdir django-project
cd django-project
```
Django als Abhängigkeit installieren:
(Nutze z.B. Pipenv um in einer virtuellen Umgebung zu arbeiten)
```bash
pipenv install Django
```

Django projekt starten:
```
pipenv run django-admin startproject employeeManager .
pipenv run python manage.py runserver
```
Besuche die Seite unter: (http://127.0.0.1:8000/)

## App erstellen
```python
pipenv run python manage.py startapp employees
```

##  Datenbank einrichten
```bash
pipenv install psycopg2
pipenv install python-dotenv
```
Die datei settings.py bearbeiten:
```python
import os
from dotenv import load_dotenv

load_dotenv()  # load environment variables from .env file

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST', 'localhost'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}
```
Datenbank Model aus Datenbank lesen (optional):
```bash
pipenv run python manage.py inspectdb > models.py
```
Datenbank Migration ausführen:
```bash
pipenv run python manage.py migrate --fake-initial
```


