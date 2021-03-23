# HelloSign

## How to update the consent form for students

#### In HelloSign:
-

#### In Heroku:
- Update the configuration setting `HELLOSIGN_TEMPLATE_STUDENT_CONSENT_ID` with the new consent form id (which will look something like: `752750195f4c2e45e4f1a4646aa73946c17a2338`)
- Update the Heroku Scheduler job called `python manage.py update_signatures` with the new consent form id
