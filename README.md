# django-sandbox

A sandbox where I followed Alura's introductory Django course. It holds `alurareceita`, a small recipe website ("Alura Recipes") built with Django, with a `receitas` (recipes) app. So far the app serves the home page (`index.html`); the single recipe page (`receita.html`) is a static template that is not wired to a URL yet.

## Structure
- `django-alura/curso_1/` (course 1): the Django project.
  - `alurareceita/`: project settings, URLs and static files (CSS, JS, fonts and images).
  - `receitas/`: the recipes app, with its views, URLs and the `index.html` and `receita.html` (recipe) templates.
- `cmd.txt` and `django-alura/cmd.txt`: notes with the commands I used.

## Running it
```
python manage.py runserver
```
Run it from `django-alura/curso_1/`, inside a virtual environment with Django installed.

## Notes
- The app and folder names (`alurareceita`, `receitas`, `curso_1`) are kept in Portuguese, since renaming them would break Django's imports and settings.
- The site's interface text has been translated to English.
