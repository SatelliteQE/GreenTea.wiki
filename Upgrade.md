If you want upgrade project to latest version you continue by following steps:

1. Upgrade project from repository

```
git fetch && git pull
```

2. Migrate database to current version

```
python manage.py migrate -l 
python manage.py migrate
```

3. Copy static files to storage

```
python manage.py collectstatic
```