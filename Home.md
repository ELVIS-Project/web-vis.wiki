Welcome to the web-vis wiki!

Instructions for deployment on desktop machine

- cd to the folder where the application is

```
virtualenv webvis
source webvis/bin/activate
```

- update pip

```
pip install -U pip
```

- install requirements
```
pip install -r requirements.txt
```

- synchronize Django and runserver
```
python manage.py migrate
python manage.py runserver
```

