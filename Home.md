Welcome to the web-vis wiki!

Instructions for deployment on desktop machine (MAC)

- cd to the folder where the application is

```
virtualenv webvis
source webvis/bin/activate
```

Update pip

```
pip install -U pip
```

Install requirements
```
pip install -r requirements.txt
```

Synchronize Django and runserver
```
python manage.py migrate
python manage.py runserver
```

