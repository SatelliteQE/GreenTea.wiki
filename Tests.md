Currently the project contains only few tests for check quality.

You can run all tests for the project

`python manage.py test`

or you can choose and run only a test:

`python manage.py test <model name of test>`

for example I run test for check beaker provisioning:

`python manage.py test apps.core.tests.BeakerTest`