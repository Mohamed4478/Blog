# Blog

Simple blog with CRUD for posts.

## Run locally

```bash
python -m venv venv
source venv/bin/activate  # on Windows use `venv\Scripts\activate`
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Admin user:
```bash
python manage.py createsuperuser
```
