# How to setup up Green Tea

* How to setup [[Kerberos]]

## Beaker

At first you set values for Beaker. Create and modify file setting/production.py

```
BEAKER_SERVER = "beaker.example.com"
BEAKER_OWNER = "username"
BEAKER_PASS = "password"
```

## Cron
For asynchronous operation Green Tea needs to run cron. 

`*/1  * * * *    greentea        python  /data/Greantea/manage.py pickup --traceback`

Following command check status of beaker jobs (automation tests)-

`*/20 * * * *    greentea        python /data/Greantea/manage.py check --quiet --traceback`