Cookbook of this variety, that is: https://goo.gl/epXVnK

### I want to...

## get help statements from the command-line tools because I don't remember the syntax or I don't know what the flags or options are doing

#### Git

Try `$ git --help` for the overview, or for a subcommand like 'push' try `$ git help push` for the manual or `$ git push -h` for a brief command syntax reminder.

#### Heroku toolbelt

Try `$ heroku --help` for a command overview, for a subcommand like 'apps' try `$ heroku help apps`, and for a sub-subcommand like 'apps:create' try `$ heroku help apps:create`. Remember that some options, like `--app APP` are considered global across commands and will likely be omitted from specific subcommand help statements.

## deploy to staging

You need to know what your **staging remote** is named on your machine (or wherever you're deploying from), and something to specify what to deploy, like a branch name or SHA.

## see staging error logs

## set up data in staging

## reset the database in staging

## see what's deployed to staging

## find out what my staging remote is called on my machine

```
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