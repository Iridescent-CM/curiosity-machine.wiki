Cookbook of this variety, that is: https://goo.gl/epXVnK

### I want to...

## make a production release

### Quick reference

The basic steps are:
1. Review a diff of what you’re going to deploy
2. Document the diff and your release plan in a Release.
3. Follow your deployment script verbatim.
4. Confirm your deployment
5. Update Huboard

### Details
#### Determining what you’re going to deploy
The convention we follow is that work merged to `develop` is immediately deployed to staging. When one of those deployments is 100% approved on staging, it can optionally be deployed to production as well. That means your deployment should only involve pushing some commit on `develop` to our production environment, most likely the current `HEAD` commit.

Think twice before doing a hotfix or complicated merge. Usually it’s better to make `develop` look how you need it to look, let that go to staging, test, then deploy to production.

#### Review a diff
Look over a diff of your intended deployment. Think about things like:
* Are these the changes I’m intending to go live?
* Do I need to set or remove any settings ahead of time?
* Do emails need to be promoted to production?
* Do I have any really scary data migrations to think about?
* Do I need a maintenance window?

#### Create a Release in GitHub
Open a new [release](https://github.com/Iridescent-CM/curiosity-machine/releases) and document your plan there. Try to copy the conventions of other recent deployments, or use the following conventions:

* **tag**: `YYYYMMDD[a-z]` is perfectly reasonable. 
* **title**: right now, "Iteration X release Y" is a great option
* **description**: see below

Include the following at a minimum:
* A link to a diff of what you’re about to deploy. Use tags or SHAs, **not** branch names or `HEAD`. Preferably use the tags associated with each release.
* Your deployment commands. These should be almost verbatim, with maybe the following exception. We’re still a private repo, but I recommend substituting “...” in the release notes in place of sensitive config like API keys in case we ever switch to public.
* Document any additional steps you know you have to take, e.g. changing a scheduler job.
* Document settings changes you’re going to make, if you don’t have that as one of your commands.
* Once you’ve begun deploying and taken your backup, note the number in the release.

It’s easier to under-document than over-document.

Somewhere in the description, write out your plan; the literal commands you’re going to run, verbatim. A simple deployment plan will probably have two commands (backup and code push), e.g.

```
heroku pg:backups capture DATABASE_URL -a curiositymachine
git push production 70caef2:master
```

Migrations and collecting statics happens automatically as part of every deployment. More complicated deployment plans can involve setting or unsetting config, running other management commands at deployment time, or setting and unsetting a Heroku maintenance window. It all depends on what’s going live.

Final note, in case it needs to be said: **Don’t copy commands from this doc or from past releases without understanding them.** It’s a prerequisite to doing deployments that you understand your tools and have the appropriate accounts and configuration. If you’re unsure of anything, practice in staging or somewhere else.

#### Deploy
Follow your script! This part should be reasonably brain-dead if everything goes okay. 

Update the release with any final notes: the backup id you took, console output that might be useful later, etc. 

Move the appropriate tickets on Huboard.

Check the site, if you can, to see that you’re code is live. Watch the logs in `#dev-robots` for a while, or get in Papertrail. Convince yourself the deployment succeeded before you walk away from the computer.

#### If something goes wrong…
There are no catch-all instructions if something goes wrong. Heroku offers rollback features, but they don’t roll back migrations or other external state. You’ll have to figure out what happened and come up with a troubleshooting plan. In the worst case, rolling back code and restoring the database backup you took may be the final safety net.


## set up my computer to be able to deploy

This will act as a rough guide; the exact steps will vary from machine to machine. Mostly this section just tries to provide pointers and high-level info to get you started. Refer to the documentation for the relevant tools or platforms as necessary, or ask for help if you're stuck!

### Initial tools

You'll want [git](https://git-scm.com/downloads) and the [Heroku Toolbelt](https://devcenter.heroku.com/articles/heroku-cli), at the very least.

### Check out the code

[Clone the repo](https://help.github.com/articles/cloning-a-repository/) from GitHub to your computer.

### Set up Heroku remotes

[Set up remotes](https://devcenter.heroku.com/articles/git#creating-a-heroku-remote) for the Heroku environments you want to deploy to. You can name them as you seem fit, but here's a recommendation:

```shellsession
$ heroku git:remote -a curiositystaging -r staging
set git remote staging to https://git.heroku.com/curiositystaging.git
```
### If you want to run things locally...

...follow the [README](https://github.com/Iridescent-CM/curiosity-machine#curiosity-machine). Ask questions and/or google if it doesn't provide enough detail, which it probably won't at some step. Keeping detailed documentation accurate is a losing battle. 

## get help statements from the command-line tools because I don't remember the syntax or I don't know what the flags or options are doing

### Git

Try `$ git --help` for the overview, or for a subcommand like 'push' try `$ git help push` for the manual or `$ git push -h` for a brief command syntax reminder.

### Heroku toolbelt

Try `$ heroku --help` for a command overview, for a subcommand like 'apps' try `$ heroku help apps`, and for a sub-subcommand like 'apps:create' try `$ heroku help apps:create`. Remember that some options, like `--app APP` are considered global across commands and will likely be omitted from specific subcommand help statements.

## deploy to staging

You need to know what your [**staging remote**](#find-out-what-my-staging-remote-is-called-on-my-machine) is named on your machine (or wherever you're deploying from), the **Heroku app name**, and something to specify what to deploy, like a **branch name** or SHA. For this example, let's pretend we're deploying a branch named `my-branch` to Heroku app `curiositystaging`, which we have at a remote named `staging`.

Your output will not match exactly. If something goes wrong, it's a good place to look first for errors.

```shellsession
$ git push -f staging my-branch:master        # deploy the code

Counting objects: 70, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (70/70), done.
... a bunch more output here ...
remote: -----> Launching...
remote:        Released v118
remote:        https://curiositystaging.herokuapp.com/ deployed to Heroku
remote: 
remote: Verifying deploy... done.
To git@heroku.com:curiositystaging.git
 + b4c3702...1d91d86 my-branch -> master (forced update)

$ heroku run python manage.py migrate -a curiositystaging        # run any pending migrations

Running python manage.py migrate on ⬢ curiositystaging... up, run.9869 (Free)
Operations to perform:
  Synchronize unmigrated apps: django_summernote, password_reset, staticflatpages, widget_tweaks, curiositymachine, compressor, s3direct, staticfiles, django_rq, django_bleach, messages
  Apply all migrations: units, contenttypes, cmcomments, auth, sessions, admin, memberships, sites, profiles, images, challenges, videos, flatpages, groups
Synchronizing apps without migrations:
  Creating tables...
    Running deferred SQL...
  Installing custom SQL...
Running migrations:
  No migrations to apply.
```

## see staging error logs

Something gone wrong? Try the following, or navigate to http://heroku.com, then the app (probably curiositystaging), then the Papertrail add-on. 

Assuming we want to see logs for curiositystaging from the command-line, do one of the following:

```shellsession
$ heroku logs -a curiositystaging
$ heroku logs -a curiositystaging -n 10        # to specify a number of lines to see
$ heroku logs -a curiositystaging -t           # to update continuously, Ctrl-c to stop viewing
```

## set up data in staging

Assuming you want to use the fancy new-as-of-me-writing-this fixtures command to set up Heroku app `curiositystaging` and you're okay with erasing the data that's there, do:

```shellsession
$ heroku run python manage.py flush --noinput -a curiositystaging
$ heroku run python manage.py fixtures staging -a curiositystaging        # or whichever fixture(s) you want
```

## reset the database in staging

If things are terrible and you just want to see if completely resetting and remigrating the database will fix it, assuming you're working in Heroku app `curiositystaging` try:

```shellsession
$ heroku pg:reset DATABASE_URL -a curiositystaging     # add --confirm curiositystaging if you don't want the "are you sure" prompt
$ heroku run python manage.py migrate -a curiositystaging
```

This will hopefully leave you with an empty, data-wise, but properly migrated database. See [this section](#set-up-data-in-staging) for data setup help.

## see what's deployed to staging

If you're curious what's already in an environment, this is one way to try to figure it out. Assuming you're curious about what's deployed in a Heroku app with remote name `staging`, and you have the project in GitHub as remote name `origin`, do:

```shellsession
$ git ls-remote staging master
b4c370226d84904b311492ff8e715b4057352ec7	    refs/heads/master
$ git ls-remote origin | grep b4c370226d84904b311492ff8e715b4057352ec7        # copy the SHA down here after grep
b4c370226d84904b311492ff8e715b4057352ec7	    refs/heads/123-some-cool-branch
b4c370226d84904b311492ff8e715b4057352ec7	    refs/pull/1030/head
```

`refs/heads/some-cool-branch` tells you basically that `123-some-cool-branch` is on staging. `refs/pull/1030/head` tells you that the code in pull request #1030 in GitHub is on staging. You might get some other things, you might get nothing at all. There are ways to dig deeper; ask on Slack.

## find out what my staging remote is called on my machine

```shellsession
$ git remote -v
cms-free	  https://git.heroku.com/curiositystaging-free.git (push)
cms-free	  https://git.heroku.com/curiositystaging-free.git (fetch)
origin	git@github.com:Iridescent-CM/curiosity-machine.git (fetch)
origin	git@github.com:Iridescent-CM/curiosity-machine.git (push)
production	git@heroku.com:curiositymachine.git (fetch)
production	git@heroku.com:curiositymachine.git (push)
staging	 git@heroku.com:curiositystaging.git (fetch)
staging	 git@heroku.com:curiositystaging.git (push)
```

Heroku remotes will look like `https://git.heroku.com/curiositystaging-free.git` or `git@heroku.com:curiositystaging.git` where the app names are `curiositystaging-free` and `curiositystaging` respectively. The **remote name** is the thing in the left column, `cms-free` and `staging` for this example.

## find out what Heroku apps I can see

```shellsession
$ heroku apps
=== stenington@gmail.com Apps
attendance-demo
badgecub
badgecub-stage
cubot-containment-unit
curiositystaging-free
curiositystaging-mike
discovery-anim
fierce-earth-7052
murmuring-eyrie-8016
murmuring-scrubland-1921
ob-directory
obr-test
openbadges-ux-changes
petulant-octo-happiness
still-earth-95104
whispering-citadel-2771

=== Collaborated Apps
curiositymachine      services@iridescentlearning.org
curiositystaging      services@iridescentlearning.org
httpsify              varmaa@gmail.com
technovation          info@technovationchallenge.org
technovation-qa       info@technovationchallenge.org
technovation-staging  info@technovationchallenge.org
technovation-test     info@technovationchallenge.org
```

Heroku app names don't vary from person to person, like git remote names can.

## run jobs on an environment without a worker dyno

For all the commands about to be discussed, you can run them as-is to do it locally, or use `heroku run -a appname <cmd>` to run them remotely on app `appname`, with the actual command subbed in for `<cmd>` of course.

First, it's important to realize that your environment might have a lot of pending jobs, depending on long it has existed and been in use, queuing up jobs with no way to run them. You may want to first view the pending jobs to be sure you're okay running them all:

```shellsession
$ python manage.py flushjobs --dry-run      # the --dry-run flag means "don't actually flush the jobs"
-----
<Job f325d125-681c-46d1-96a0-f6dc74eb5610: cmemails.mandrill.send_template(template_name='mentor-student-responded-to-feedback', to=<User: mentor_DjAUlLnfNZiu>, merge_vars={'studentname': 'student_NuRDBHSplavf', 'progress_url': 'localhost:8000/challenges/19/student_NuRDBHSplavf/test/'})>
-----
...
-----
<Job 88ad4cd7-12fc-466d-9609-f14d313ea857: cmemails.mandrill.send_template(template_name='mentor-student-responded-to-feedback', to=<User: mentor_DjAUlLnfNZiu>, merge_vars={'studentname': 'student_NuRDBHSplavf', 'progress_url': 'localhost:8000/challenges/19/student_NuRDBHSplavf/test/'})>
-----
Flushing 31 jobs.
```

If not, you can throw away all the pending jobs. Unfortunately that might mean you have to throw away the job you were hoping to run as well. There's currently not an easy way around that.

```shellsession
$ python manage.py flushjobs
-----
<Job f325d125-681c-46d1-96a0-f6dc74eb5610: cmemails.mandrill.send_template(template_name='mentor-student-responded-to-feedback', to=<User: mentor_DjAUlLnfNZiu>, merge_vars={'studentname': 'student_NuRDBHSplavf', 'progress_url': 'localhost:8000/challenges/19/student_NuRDBHSplavf/test/'})>
-----
...
-----
<Job 88ad4cd7-12fc-466d-9609-f14d313ea857: cmemails.mandrill.send_template(template_name='mentor-student-responded-to-feedback', to=<User: mentor_DjAUlLnfNZiu>, merge_vars={'studentname': 'student_NuRDBHSplavf', 'progress_url': 'localhost:8000/challenges/19/student_NuRDBHSplavf/test/'})>
-----
Flushing 31 jobs.
$ python manage.py flushjobs
0 jobs scheduled.
```

Once you're ready to run the jobs in the queue, `django-rq` provides a helpful management command for just that:
```shellsession
$ python manage.py rqworker --burst            # --burst says to process all jobs then exit
severity=INFO logger=rq.worker message="RQ worker started, version 0.4.6"
severity=INFO logger=rq.worker message=""
severity=INFO logger=rq.worker message="*** Listening on ..."
severity=INFO logger=rq.worker message="default: cmemails.mandrill.send_template(merge_vars={'studentname': 'yay'}, to=<User: yay>, template_name='student-welcome') (9f54cc1f-49ff-4cfd-85a4-5f3e8294a3ca)"
severity=INFO logger=requests.packages.urllib3.connectionpool message="Starting new HTTPS connection (1): mandrillapp.com"
severity=INFO logger=rq.worker message="Job OK"
severity=INFO logger=rq.worker message="Result is kept for 500 seconds."
severity=INFO logger=rq.worker message=""
severity=INFO logger=rq.worker message="*** Listening on ..."
severity=INFO logger=rq.worker message="default: cmemails.mailchimp.subscribe(<User: yay>) (ad1a8d53-b917-4452-8541-ff647bbc4d7b)"
severity=INFO logger=cmemails.mailchimp message="No mailing list configured for user type student (user=yay)"
severity=INFO logger=rq.worker message="Job OK"
severity=INFO logger=rq.worker message="Result is kept for 500 seconds."
severity=INFO logger=rq.worker message=""
severity=INFO logger=rq.worker message="*** Listening on ..."
```

Your output will vary depending on the jobs pending.

## set an environment variable or feature flag

Environment variables are also called config variables or environment parameters. And maybe other things. Ask if you're not sure what's being talked about.

Feature flags are just environment variables with the convention that the variable name starts with `ENABLE_`. They should be used in the app such that the variable not being set at all is equivalent to it being set to False. 

There are lots of ways to set environment variables depending on your OS and/or shell, and it differs depending on whether you're setting them locally or remotely. If the following advice doesn't work, you'll have to look up a reference for how to do it in your particular environment.

### Locally
#### From command-line
If you're trying to set a variable locally (and you don't want to more permanently override it in `.env`) try specifying it at the start of the relevant command like so:

```console
$ DEBUG_TOOLBAR=1 python manage.py runserver    # run server with debug toolbar on
$ DEBUG_TOOLBAR= python manage.py runserver     # run server explicitly setting debug toolbar to off
```

You can toggle feature flags on or off in the same way:

```console
$ ENABLE_MY_COOL_FEATURE=1 python manage.py runserver    # run server with cool feature on
$ ENABLE_MY_COOL_FEATURE= python manage.py runserver     # run server with cool feature off
```

#### Set local default

Edit your `.env` to provide default values for things pulled from the environment in `settings.py`.

For example, if you want to enable a feature flag locally by default, add the following to your `.env`:

```
ENABLE_MY_COOL_FEATURE=1
```

#### Troubleshooting

If something isn't working, check that you're not clobbering command-line values in your `.env`. Also, using the `python manage.py diffsettings` command may help you debug the final value a given setting is seeing in the app.

### Heroku

In Heroku, you can set environment parameters through the toolbelt or the web interface. On the web, navigate to the app in Heroku, then go to `Settings > Config variables` and click `Reveal Config Vars`. You can then add, delete, or modify the variables. Note that doing so restarts the server.

Through the toolbelt, `heroku config -s -a appname` will show you the full environment that app `appname` is running with. `heroku config -h` will get you started in understanding the further options to get, set, and unset config variables through that command.

