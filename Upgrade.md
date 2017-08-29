If you wanted update project to latest version you continue by following steps

1. Upgrade project from repository

```
git fetch && git pull
```

2. Migrate database 

```
python manage.py migrate -l 
python manage.py migrate
```

3. Copy static files 

```
python manage.py collectstatic
```