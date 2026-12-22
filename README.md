# Craigslist Jr: A Django Classifieds Board

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.0-092E20?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Status: no longer maintained](https://img.shields.io/badge/status-no%20longer%20maintained-lightgrey)

> [!NOTE]
> **Archived student work, April 2022.** This repo is no longer maintained. I'm keeping it as it was, rough edges included, to show where I started. See [Looking back](#looking-back) for what I'd do differently today.

Craigslist Jr is a classifieds board inspired by Craigslist. You can browse categories, read posts, and create, edit or delete both. I built it over four days as a Django assessment at [Code Platoon](https://www.codeplatoon.org/). The goal was a full CRUD app with nested routes, backed by PostgreSQL and seeded with Django fixtures.

![Categories page](screenshots/categories.png)

## Tour

| Browse a category | Read a post |
| :---: | :---: |
| ![Social category with its list of posts](screenshots/category-detail.png) | ![Post for a room for rent](screenshots/post-detail.png) |
| **Create a category** | **Create a post** |
| ![Form for a new category](screenshots/add-category.png) | ![Form for a new post](screenshots/add-post.png) |

## What it does

- **Full CRUD for categories and posts.** Each one can be created, viewed, edited and deleted from the site.
- **Nested routes.** A post's URL sits under its category's, for example `/categories/1/posts/7`.
- **Many-to-many relationships.** A post can appear in more than one category, like a room for rent listed under both Social and Real Estate.
- **Django ModelForms** that fill in current values when you edit.
- **Prices stored as money**, with a currency, using `django-money`.
- **Seed data** loaded from a fixture: 4 categories and 19 posts.
- **Bootstrap navbar** with dropdown menus for categories and posts.

## The data model

```mermaid
erDiagram
    CATEGORY }o--o{ POST : contains
    CATEGORY {
        string name
        text description
    }
    POST {
        string name
        text description
        money price "optional"
        email contact_info
        image picture "optional"
        date post_date
        datetime last_activity
    }
```

## Routes

| URL | Page |
| --- | --- |
| `/categories` | All categories (home page) |
| `/categories/new` | Create a category |
| `/categories/<id>` | One category and its posts |
| `/categories/<id>/edit` | Edit or delete a category |
| `/categories/<id>/posts/new` | Create a post in a category |
| `/categories/<id>/posts/<post_id>` | One post |
| `/categories/<id>/posts/<post_id>/edit` | Edit or delete a post |
| `/posts` | All posts |
| `/posts/new` | Create a post in any category |

## Run it locally

You need PostgreSQL running and Python 3.8 to 3.10 (the versions Django 4.0 supports).

```bash
git clone https://github.com/Jisobe/craigslist-jr-django.git
cd craigslist-jr-django
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

createdb craigslist_db
python manage.py migrate
python manage.py loaddata craigslist2.json
python manage.py runserver
```

Then open <http://127.0.0.1:8000/categories>.

## Project structure

```text
craigslist-jr-django/
├── craigslist_proj/      # Django settings and root URLs
├── craigslist_app/
│   ├── models.py         # Category and Post
│   ├── forms.py          # ModelForms for both
│   ├── views.py          # One view per route
│   ├── templates/        # Base layout, navbar and page templates
│   ├── static/css/       # Custom styles
│   └── fixtures/         # Seed data
└── screenshots/          # Images used in this README
```

## Looking back

This was an early project, and there's a lot I would do differently now:

- **Make picture uploads work.** The form needs `enctype="multipart/form-data"`, and the settings need a media folder for uploaded images.
- **Fill in the category.** "Add Post" from a category page should select that category in the form.
- **Use Django's shortcuts.** `get_object_or_404` would show a 404 page instead of an error for a missing ID, and class-based views would remove repeated code.
- **Connect the search bar.** It's in the navbar but doesn't search yet.
- **Make it ready to deploy and test it.** That means taking the secret key out of the code, turning off debug mode and adding tests.
