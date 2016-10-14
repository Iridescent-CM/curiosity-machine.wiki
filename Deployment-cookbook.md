Cookbook of this variety, that is: https://goo.gl/epXVnK

### I want to...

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