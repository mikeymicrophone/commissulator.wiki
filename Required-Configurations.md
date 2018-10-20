The only database entries that are somewhat required for the app to work as expected are those comprising a default package.  The package encapsulates the formula for how the commission is divided between the team members who assisted on the deal.

You can generate a package with `rake db:seed`.

Then, create an initializer which will define the following environment variables.  I call mine `aalpha_dev_constants.rb` so that it loads (alphabetically) before my other initializers.

```
ENV['SENIOR_AGENT_EMAIL'] = 'frederico@babygitter.com'
ENV['AWS_S3_BUCKET_NAME'] = 'yourbucket-commission-documents-development'
ENV['SENIOR_AGENT_SPLIT_PERCENTAGE'] = '60'
ENV['SENIOR_AGENT_FIRST_NAME'] = 'Frederico'
ENV['DEFAULT_PACKAGE_ID'] = '1'
ENV['CONTACTUALLY_CLOSED_BUCKET_ID'] = '104010342'
ENV['FOLLOW_UP_BOSS_STAGE_ID_CLOSED'] = '21'
ENV['FOLLOW_UP_BOSS_STAGE_ID_LANDLORD'] = '22'
ENV['FOLLOW_UP_BOSS_STAGE_ID_EMPLOYER'] = '23'
ENV['COOKIE_ENCRYPTION_KEY'] = "fca1b92883c1c17958dbe6354ecf291d"
```
Note: these numbers have all been changed.  They won't give you access to any deployed instances of Commissulator.