# University Register

A web application for managing university course enrollment, built with Django. Supports student and professor registration, authentication, and course management.

🔗 **Live demo:** [https://universityregister.onrender.com](https://universityregister.onrender.com). If the application is unavailable, the free Render or Supabase instance may have been suspended due to inactivity. Feel free to contact me and I can reactivate it.

---

## Video walkthrough

https://github.com/user-attachments/assets/1aec9b70-9939-46ae-99e1-00b1c97b3119

[Download the MP4](docs/university-register-demo.mp4)

The video is in Spanish and covers the dashboard, student and professor directories, registration, course search, enrollment, and class rosters for professors.

Music: [Cipher by Kevin MacLeod](https://incompetech.com/music/royalty-free/index.html?Search=Search&isrc=USUAN1100844), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The video uses an edited excerpt.

---

## Features

- Student and professor registration with role-based access
- Professor registration requires a passkey
- Login / logout / password reset
- Course catalog browsing
- Enrollment management
- Django admin panel

---

## Tech Stack

- **Backend:** Django 6.0
- **Database:** SQLite -> PostGRE 
- **Static files:** WhiteNoise
- **Deployment:** Render

---

## Local Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd group
```

### 2. Create and activate virtual environment

```bash
python -m venv django_env
# Windows
django_env\Scripts\activate
# macOS/Linux
source django_env/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the root (`group/`) directory:

```env
SECRET_KEY=your-secret-key-here
PROFESSOR_REGISTRATION_PASSKEY=your-passkey-here
```

### 5. Run migrations and start the server

```bash
cd universityregister
python manage.py migrate
python manage.py runserver
```

Visit [http://localhost:8000](http://localhost:8000).

---

## Deployment (Render and Supabase)

### Environment Variables

Set these in Render → your service → **Environment**:

| Key | Value |
|-----|-------|
| `SECRET_KEY` | your Django secret key |
| `PROFESSOR_REGISTRATION_PASSKEY` | passkey for professor registration |
| `PYTHON_VERSION` | `3.12` |

### Render Settings

| Field | Value |
|-------|-------|
| **Root Directory** | *(empty)* |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `cd universityregister && python manage.py migrate && python manage.py collectstatic --noinput && gunicorn universityregister.wsgi:application` |

---
## Supabase Database
Latest Update: Migrated DB to Supabase. Now Render requires connection to Supabase-

## Project Structure

```
group/
├── .env                        # Local environment variables (not committed)
├── requirements.txt
├── Procfile
└── universityregister/
    ├── manage.py
    ├── catalog/                # Main app (models, views, urls)
    ├── templates/              # HTML templates
    └── universityregister/     # Project settings, urls, wsgi
```

---

## Creating a Superuser

```bash
cd universityregister
python manage.py createsuperuser
```

Then access the admin panel at `/admin/`.
