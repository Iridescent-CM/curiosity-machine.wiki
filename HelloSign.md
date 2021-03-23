# HelloSign

## How to update the consent form for students

#### In HelloSign:
- Login to HelloSign using credentials in 1pass
- Upload a new template
- Add a role: Parent or Guardian
- When editing doc:
- - New **textbox** for username
- - - Assign to: Sender
- - - Merge Field: Curiosity Machine Username
- - - API ID: username
- - New **textbox** for email address
- - - Assign to: Sender
- - - Merge Field: Email Address
- - - API ID: email
- - Insert other fields as needed assigned to: Parent or guardian 


#### In Heroku:
- Update the configuration setting `HELLOSIGN_TEMPLATE_STUDENT_CONSENT_ID` with the new consent form id (which will look something like: `752750195f4c2e45e4f1a4646aa73946c17a2338`)
- Update the Heroku Scheduler job called `python manage.py update_signatures` with the new consent form id
