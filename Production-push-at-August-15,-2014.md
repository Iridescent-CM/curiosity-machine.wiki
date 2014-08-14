##### Log of Production push

```bash
devpopol@popol curiosity-machine (master) $ git push production master
Fetching repository, done.
Counting objects: 339, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (293/293), done.
Writing objects: 100% (295/295), 35.10 KiB | 0 bytes/s, done.
Total 295 (delta 223), reused 0 (delta 0)

-----> Python app detected
-----> Installing dependencies with pip
       Obtaining Django from git+git://github.com/django/django@1.7b1#egg=Django (from -r requirements.txt (line 2))
         Updating ./.heroku/src/django clone (to 1.7b1)
         Running setup.py (path:/app/.heroku/src/django/setup.py) egg_info for package Django
           
         Installing extra requirements: 'egg'
       Installing collected packages: Django
         Running setup.py develop for Django
           
           Creating /app/.heroku/python/lib/python3.3/site-packages/Django.egg-link (link to .)
           Django 1.7b1 is already the active version in easy-install.pth
           Installing django-admin script to /app/.heroku/python/bin
           Installing django-admin.py script to /app/.heroku/python/bin
           
           Installed /app/.heroku/src/django
       Successfully installed Django
       Cleaning up...

-----> Preparing static assets
       Running collectstatic...
       618 static files copied to '/app/staticfiles'.

-----> Discovering process types
       Procfile declares types -> web, worker

-----> Compressing... done, 170.9MB
-----> Launching... done, v68
-----> Deploy hooks scheduled, check output in your logs
       http://curiositymachine.herokuapp.com/ deployed to Heroku

To git@heroku.com:curiositymachine.git
   1053ad2..3d8df0e  master -> master
devpopol@popol curiosity-machine (master) $ heroku run python manage.py migrate
Running `python manage.py migrate` attached to terminal... up, run.1263
Operations to perform:
  Synchronize unmigrated apps: auth, admin, sessions, django_rq, django_bleach, django_summernote, contenttypes
  Apply all migrations: auth, videos, cmcomments, training, pages, profiles, images, challenges
Synchronizing apps without migrations:
  Creating tables...
  Installing custom SQL...
  Installing indexes...
Running migrations:
  Applying profiles.0009_profile_last_active_on... OK
  Applying challenges.0026_auto_20140630_0708... OK
```