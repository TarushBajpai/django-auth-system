🧠 Django Project Setup Guide
1️⃣ Create a New Project
django-admin startproject projectname
cd projectname

2️⃣ Apply Initial Migrations
python manage.py makemigrations
python manage.py migrate


Initializes Django’s default database tables (auth, admin, sessions, etc.)

3️⃣ Create an App
python manage.py startapp appname

4️⃣ Register the App

Open projectname/settings.py and add your app to INSTALLED_APPS.

Tip: Copy the path from your app’s apps.py.

Example:

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'home.apps.HomeConfig',  # 👈 Example
]

5️⃣ Create Folders for Static & Templates

In your project root (same level as manage.py):

projectname/
│
├── manage.py
├── projectname/
├── appname/
├── static/
└── templates/

6️⃣ Configure Static Files

In settings.py:

STATIC_URL = '/static/'
STATICFILES_DIRS = [BASE_DIR / "static"]

7️⃣ Configure Templates

In the TEMPLATES section of settings.py:

'DIRS': [BASE_DIR / "templates"],


⚠️ Don’t replace “static” with “templates” — both are needed.

8️⃣ Run the Server
python manage.py runserver


Visit:

http://127.0.0.1:8000/

✅ Quick Summary Table
Step	Description	Command / File
1	Create Project	django-admin startproject authsystem
2	Migrate	python manage.py makemigrations && python manage.py migrate
3	Create App	python manage.py startapp accounts
4	Register App	Add to INSTALLED_APPS
5	Add Folders	Create static/ and templates/
6	Static Setup	STATICFILES_DIRS = [BASE_DIR / "static"]
7	Template Setup	'DIRS': [BASE_DIR / "templates"],
8	Run Server	python manage.py runserver

<---------------------------------------------------------------->
add this  path('', include('appname.urls')) to urlpatterns in urls.py in project
now create a url.py in app and copy everything and clear the urlpattern and add your path
ex---> 
                        urlpatterns = [
                            path('',views.index,name='home'),
                            path('login',views.login,name='login'),
                            path('logout',views.logout,name='logout'),
                        ]
now create functions in the views 
ex--->
                        def index(request):
                            render(request,'index.html')

                        def login(request):
                            render(request,'login.html')

                        def logout(request):
                            render(request,'logout.html')
