## Tutorial 1 Setup
- **create project**
1. run django-admin startproject project_name and run server to check it
2. run python manage.py startapp app_name
3. create urls.py in app directory (same directory have view.py)
4. add url(r'^polls/', include('polls.urls')), in urls.py of project (in second directory)