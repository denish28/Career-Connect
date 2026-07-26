# Career Connect

A job portal web application built with Django, connecting job seekers with employers. Users can browse and search job listings, apply to jobs, and manage their applications, while admins can post and manage jobs through a custom dashboard.

🔗 **Live Demo:** [denish068.pythonanywhere.com](https://denish068.pythonanywhere.com)

## Features

**For Job Seekers**
- Browse job listings by category (IT & Software, Design, Marketing, Finance, and more)
- Search for jobs by title
- Apply to jobs directly through the platform
- Register and log in to a personal account
- Track applied jobs
- Access FAQs, help center, and support pages

**For Admins**
- Custom admin dashboard (separate from Django's built-in admin)
- Add, edit, and manage job postings
- View and manage submitted applications
- Manage registered users
- View and resolve reported issues

## Tech Stack

- **Backend:** Django (Python)
- **Database:** SQLite
- **Frontend:** HTML, CSS
- **Deployment:** PythonAnywhere

## Project Structure

```
Career-Connect/
├── manage.py
├── requirements.txt
├── sample/              # Project settings and URL configuration
│   └── settings.py
├── myapp/                # Main application
│   ├── views.py
│   ├── urls.py
│   ├── models.py
│   ├── admin.py
│   ├── static/            # CSS, JS, images
│   └── templates/          # HTML templates
```

## Getting Started Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/denish28/Career-Connect.git
   cd Career-Connect
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   venv\Scripts\activate      # Windows
   source venv/bin/activate   # macOS/Linux
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser (optional, for Django admin access)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Start the development server**
   ```bash
   python manage.py runserver
   ```

7. Visit `http://127.0.0.1:8000/` in your browser.

## Admin Access

The project uses a custom-built admin panel (separate from Django's default `/admin/`):

- **Admin Login:** `/adlogin/`
- **Dashboard:** `/addashboard/`
- **Add Jobs:** `/add_jobs/`
- **Manage Jobs:** `/manage_jobs/`

## Author

**Denish** — [GitHub](https://github.com/denish28)

## License

This project is open source and available for learning and personal use.
