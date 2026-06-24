# py-req-django

`requirements.txt` containing **django** → framework sniff should detect Django.

## Expected on deploy
**Language=Python, Framework=Django, resource = dz-dev.** Minimal Django project
(`proj/`), served via the committed `Procfile` (gunicorn `proj.wsgi`). Should
build and serve.

## Run
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python manage.py runserver 0.0.0.0:8000
```
