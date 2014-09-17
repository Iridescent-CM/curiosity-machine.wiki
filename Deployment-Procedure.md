Deployment checklist
===

### Dependencies:
- Install [[Heroku Toolbelt | https://toolbelt.heroku.com/osx]]
- Git
- Access to production repo(a heroku user with your pubkeys uploaded). The user must also have permissions for the [[Curiosity Machine App|https://dashboard-next.heroku.com/apps/curiositymachine]]

### One-off setup

This procedure needs to be setup only once in your local environment and can be used for multiple deployments.

- Clone curiousity-machine repo: 

```bash
$> git clone git@github.com:Iridescent-CM/curiosity-machine.git curiousity-machine-production
```

- add production remote: 

```bash
$> cd curiousity-machine-production && git remote add production git@heroku.com:curiositymachine.git
```

### Deployment

- get all the changes that are to be pushed to production from github:

```bash
$> git checkout master && git pull origin master
```

- push this to the production repo

```bash
$> git push production master
```

- if there are migrations, use toolbelt to run it.
```bash
$> heroku run python manage.py migrate
```

- if there are settings that need to be defined, set it in the [[Curiosity Machine App Settings|https://dashboard-next.heroku.com/apps/curiositymachine/settings]] by clicking "Reveal Config Vars" and modifying it accordingly