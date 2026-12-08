# Django Forum

A discussion platform with content moderation and role-based access control, built with Django 6 and PostgreSQL.

![Django](https://img.shields.io/badge/Django-6.0-green.svg)
![Python](https://img.shields.io/badge/Python-3.13+-blue.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-blue.svg)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Roles and permissions](#roles-and-permissions)
- [Moderation flow](#moderation-flow)

## Features

**For users**
- Topics and replies with a rich text editor (CKEditor 5)
- Nested category tree (unlimited depth)
- User profiles with avatars and bio
- Full-text search across topics and posts
- User activity statistics

**For moderators**
- Pre-moderation of new topics (approve / reject with a comment)
- Pinning and closing topics
- Banning and unbanning users
- Full moderation history

**Administration**
- Role-based access control (RBAC)
- 6 predefined roles: OWNER, ADMINISTRATOR, MODERATOR, VIP, MEMBER, BANNED
- 8 granular permissions
- Django admin for everything else

## Tech stack

- **Backend:** Python 3.13+, Django 6.0, PostgreSQL
- **Frontend:** Django templates, Bootstrap 5.3, Bootstrap Icons, CKEditor 5
- **Tooling:** Gunicorn, Pillow, dj-database-url, environs, uv

## Quick start

Requirements: Python 3.13+, PostgreSQL 12+ (SQLite works for local development).

```bash
git clone https://github.com/zakharfsk/Django-Forum.git
cd Django-Forum

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt  # or: uv pip install -r requirements.txt

cp .env.example .env             # then fill in your values

python manage.py migrate
python manage.py init_roles      # creates the default roles
python manage.py createsuperuser
python manage.py runserver
```

The site runs at http://127.0.0.1:8000 and the admin at http://127.0.0.1:8000/admin.

## Configuration

Settings are read from `.env`:

```env
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# PostgreSQL (recommended)
DATABASE_URL=postgresql://user:password@localhost:5432/djangoforum
# or SQLite for local development
# DATABASE_URL=sqlite:///db.sqlite3

# Used by deploy.sh to create the superuser automatically
DJANGO_SUPERUSER_USERNAME=admin
DJANGO_SUPERUSER_EMAIL=admin@example.com
DJANGO_SUPERUSER_PASSWORD=change-me
```

Static files are collected into `staticfiles/` (`python manage.py collectstatic --noinput`), uploads go to `media/`.

## Deployment

The project is set up for [Render](https://render.com):

1. Create a **PostgreSQL** database and a **Web Service** connected to this repository.
2. Build command: `./deploy.sh`. Start command: `gunicorn config.wsgi:application`.
3. Set the environment variables from the section above with `DEBUG=False`, your domain in `ALLOWED_HOSTS`, the database's internal URL in `DATABASE_URL` and `PYTHON_VERSION=3.13`.

`deploy.sh` installs dependencies, runs migrations, collects static files, creates the superuser and initializes roles. It can also be run on any server by hand.

Before going live, run `python manage.py check --deploy` and enable the HTTPS settings (`SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`).

## Project structure

```
Django-Forum/
├── apps/
│   ├── forum/      # categories, topics, posts, moderation
│   └── users/      # users, profiles, roles and permissions
├── config/         # settings, URLs, WSGI/ASGI
├── templates/      # HTML templates
├── deploy.sh       # build/deploy script
├── manage.py
├── pyproject.toml
└── requirements.txt
```

A detailed technical overview (data models, relations, views, forms, settings) is in [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md).

## Roles and permissions

| Role | Level | Description |
|------|-------|-------------|
| **OWNER** | 100 | Full control |
| **ADMINISTRATOR** | 50 | Administrative access |
| **MODERATOR** | 30 | Content moderation |
| **VIP** | 20 | Regular user with a special status |
| **MEMBER** | 10 | Regular user (default) |
| **BANNED** | 0 | Blocked user |

Permissions: `can_edit_any_post`, `can_delete_any_post`, `can_close_topics`, `can_pin_topics`, `can_manage_users`, `can_manage_categories`, `can_ban_users`, `can_moderate_topics`.

## Moderation flow

1. A new topic is created with status `PENDING` and is visible only to its author and moderators.
2. A moderator reviews the moderation queue and either **approves** it (visible to everyone) or **rejects** it with a comment (visible only to the author).
3. Every moderation action is stored in the moderation history.

## Contact

GitHub: [@zakharfsk](https://github.com/zakharfsk)
