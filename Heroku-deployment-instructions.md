Heroku offers everything you need to run this app for free, possibly without even entering a credit card.

Begin by creating or accessing your account.  Then create an app with a name that you like, and can easily share with your QA collaborators.  Be aware that your deployment will be publicly accessible at https://your-heroku-app-name.herokuapp.com - so if your app was named 'federico-commissulator-qa', the URL would be https://federico-commissulator-qa.herokuapp.com .  You would also be free to assign other domains to the server, such as https://qa.federico.biz

Using Git, add your Heroku repo as a remote using either (or both) your local environment, or one connected to your GitHub (which you can do within Heroku's web portal).

Set the following environment variables.

```
AWS_S3_BUCKET_NAME:               
CONTACTUALLY_CLOSED_BUCKET_ID:    
COOKIE_ENCRYPTION_KEY:            
DEFAULT_PACKAGE_ID:               
FOLLOW_UP_BOSS_STAGE_ID_CLOSED:   
FOLLOW_UP_BOSS_STAGE_ID_EMPLOYER: 
FOLLOW_UP_BOSS_STAGE_ID_LANDLORD: 
SENIOR_AGENT_EMAIL:               
SENIOR_AGENT_FIRST_NAME:          
SENIOR_AGENT_SPLIT_PERCENTAGE:    
```

You probably want these set to 'staging'.

```
RACK_ENV:
RAILS_ENV:
```

And based on that you'll receive one of these from your contact at Citi Pads.

```
RAILS_MASTER_KEY:         
RAILS_MASTER_KEY_STAGING:
```

I don't think this one is needed: `SECRET_KEY_BASE:`

Some features of Commissulator use Chrome as a 'headless driver'.  If you want to use these, add these buildpacks to your Heroku instance.

`heroku/google-chrome`  
`heroku/chromedriver`

Once you push your code to Heroku, it will install the app's dependencies, and as long as you run all migrations, it will work.  Suggested add-ons include:

Timber.io Logging  
Heroku Scheduler  
Rollbar