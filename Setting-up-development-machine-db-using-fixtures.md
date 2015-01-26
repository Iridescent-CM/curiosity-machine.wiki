
- First, create an empty db, and then configure your `local.py` to use it:

```
DATABASE_URL = 'postgres://devpopol@localhost:5432/localcm'
DATABASES = {
    "default": dj_database_url.config(default=DATABASE_URL),
}
```

- Run migrations

```
(venv)devpopol@popol curiosity-machine (133-more-details) $ python manage.py migrate
Operations to perform:
  Synchronize unmigrated apps: compressor, sessions, django_summernote, django_rq, auth, django_bleach, contenttypes, admin
  Apply all migrations: videos, pages, images, tsl, auth, cmcomments, training, profiles, challenges
Synchronizing apps without migrations:
  Creating tables...
    Creating table auth_permission
    Creating table auth_group_permissions
    Creating table auth_group
    Creating table auth_user_groups
    Creating table auth_user_user_permissions
    Creating table auth_user
    Creating table django_content_type
    Creating table django_session
    Creating table django_admin_log
    Creating table django_summernote_attachment
  Installing custom SQL...
  Installing indexes...
Running migrations:
  Applying videos.0001_initial... OK
  Applying videos.0002_outputvideo_thumbnail... OK
  Applying videos.0003_auto_20140421_1525... OK
  Applying images.0001_initial... OK
  Applying images.0002_auto_20140421_1525... OK
  Applying images.0003_auto_20140421_1526... OK
  Applying videos.0004_video_thumbnail... OK
  Applying videos.0005_video_raw_job_detalis... OK
  Applying videos.0006_auto_20140422_1132... OK
  Applying videos.0007_remove_video_thumbnail... OK
  Applying tsl.0001_initial... OK
  Applying tsl.0002_answer... OK
  Applying tsl.0003_auto_20140915_0612... OK
  Applying tsl.0004_auto_20140916_0457... OK
  Applying tsl.0005_auto_20140916_1000... OK
  Applying tsl.0006_answer_question_text... OK
  Applying training.0001_initial... OK
  Applying training.0002_comment_thread... OK
  Applying training.0003_module_mentors_done... OK
  Applying training.0004_auto_20140528_1614... OK
  Applying training.0005_auto_20140617_1601... OK
  Applying training.0006_module... OK
  Applying training.0007_comment_task... OK
  Applying training.0008_comment_thread... OK
  Applying training.0009_auto_20140618_1139... OK
  Applying training.0010_auto_20140618_1431... OK
  Applying videos.0008_video_thumbnails... OK
  Applying videos.0009_auto_20140423_1024... OK
  Applying videos.0010_video_thumbnails... OK
  Applying challenges.0001_initial... OK
  Applying challenges.0002_auto_20140325_1620... OK
  Applying challenges.0003_challenge_mentor... OK
  Applying challenges.0004_auto_20140403_0954... OK
  Applying challenges.0005_challenge_video... OK
  Applying challenges.0006_auto_20140423_1320... OK
  Applying challenges.0007_auto_20140424_1506... OK
  Applying challenges.0008_challenge_materials_list... OK
  Applying challenges.0009_challenge_image... OK
  Applying challenges.0010_auto_20140429_1415... OK
  Applying challenges.0011_auto_20140429_1435... OK
  Applying challenges.0012_auto_20140501_1153... OK
  Applying challenges.0013_challenge_reflect_questions... OK
  Applying challenges.0014_auto_20140501_1501... OK
  Applying challenges.0015_remove_progress_approved... OK
  Applying challenges.0016_progress_approved... OK
  Applying challenges.0017_progress_materials_list... OK
  Applying challenges.0018_auto_20140520_1411... OK
  Applying challenges.0019_auto_20140523_1548... OK
  Applying challenges.0020_auto_20140523_1556... OK
  Applying challenges.0021_auto_20140527_1603... OK
  Applying challenges.0022_auto_20140527_1622... OK
  Applying challenges.0023_auto_20140528_1434... OK
  Applying challenges.0024_example... OK
  Applying challenges.0025_auto_20140624_1602... OK
  Applying challenges.0026_auto_20140630_0708... OK
  Applying cmcomments.0001_initial... OK
  Applying cmcomments.0002_comment_image... OK
  Applying cmcomments.0003_comment_created... OK
  Applying cmcomments.0004_comment_video... OK
  Applying cmcomments.0005_comment_read... OK
  Applying cmcomments.0006_remove_comment_image... OK
  Applying cmcomments.0007_comment_image... OK
  Applying cmcomments.0008_comment_stage... OK
  Applying cmcomments.0009_auto_20140428_1344... OK
  Applying cmcomments.0010_auto_20140430_1444... OK
  Applying cmcomments.0011_auto_20140501_1501... OK
  Applying cmcomments.0012_auto_20140527_1436... OK
  Applying cmcomments.0013_auto_20140527_1603... OK
  Applying pages.0001_initial... OK
  Applying pages.0002_auto_20140523_1509... OK
  Applying pages.0003_auto_20140729_1439... OK
  Applying pages.0004_auto_20140908_1433... OK
  Applying profiles.0001_initial... OK
  Applying profiles.0002_auto_20140317_1718... OK
  Applying profiles.0003_auto_20140320_1335... OK
  Applying profiles.0004_auto_20140324_1601... OK
  Applying profiles.0005_profile_image... OK
  Applying profiles.0006_auto_20140513_0919... OK
  Applying profiles.0007_profile_approved... OK
  Applying profiles.0008_remove_profile_nickname... OK
  Applying profiles.0009_profile_last_active_on... OK
  Applying profiles.0010_profile_last_inactive_email_sent_on... OK
  Applying profiles.0011_auto_20141210_1442... OK
  Applying profiles.0012_auto_20150102_1533... OK

You have installed Django's auth system, and don't have any superusers defined.
Would you like to create one now? (yes/no): y
Please enter either "yes" or "no": yes
Username (leave blank to use 'devpopol'): 
Email address: devpopol@mailinator.com 
Password: 
Password (again): 
Superuser created successfully.
```

- Load the fixtures

```
(venv)devpopol@popol curiosity-machine (133-more-details) $ python manage.py loaddata basic-users
Installed 8 object(s) from 1 fixture(s)
(venv)devpopol@popol curiosity-machine (133-more-details) $ python manage.py loaddata basic-challenges
Installed 13 object(s) from 1 fixture(s)
(venv)devpopol@popol curiosity-machine (133-more-details) $ python manage.py loaddata progress-basic-challenges
Installed 9 object(s) from 1 fixture(s)

```

or alternatively to load many at once:

```
$ python manage.py loaddata basic-users basic-challenges progress-basic-challenges
```