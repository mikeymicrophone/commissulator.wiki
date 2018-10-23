Thank you in advance for your contribution.  We love working with the fabulous Gitcoin community.

Our aim is to efficiently develop quality code in a fun way.  Any coding conventions stipulated in the tickets should be respected, but suggestions for improving the development environment are appropriate and appreciated.

Please begin by forking this repository.  As you add code, commit it to a feature branch on that fork.  When your code is ready for review, create a pull request on this repo.  The ticket doesn't need to be entirely complete before you do so, since you'll often need us to approve on your techniques and tactics before undertaking the full project.

The use of feature branches is recommended so that you could handle multiple tickets during overlapping time frames.  Sometimes one ticket will build upon the technology created for another, so in cases like that it would be fine for one branch to be based off another (non-master) branch.

To run the app locally, you'll be establishing your own development environment file.  This could be any identifier such as `development_candle.rb`; you won't necessarily be the only one using it.  That environment will have access to a set of credentials managed by the gem `rails-env-credentials`.  Therefore, the credentials will be encrypted should you choose to commit them to the repo.

Depending on what feature you work on, you will either need just a few credentials, or a bunch.  In some cases we'll provide the credentials, and in others we'll instruct you on how to obtain them.

Follow these steps to prepare your development environment.

1. Choose a code word for your environment.  It should be fun, motivating, simple to type, possible to say, and not personal.  You might end up typing it a lot or using it as a tag for your tickets.  Other developers might need to access it, and will probably see it in the repo.  A random word is fine as long as you like it.  Contact me if you need help picking a code word.  It's an important step.

2. Create an environment file by copying `config/environments/development.rb` into a file named `development_ENV_CODE_WORD.rb`, where you use your environment code word as that second part.  So, for instance, a possible filename would be `developent_orchard.rb`.

3. Generate a credentials file and a master encryption key for your environment with this command.
```
EDITOR=vi rails env_credentials:edit -e development_orchard
```
In place of 'orchard', use your code word.  This will create `config/credentials-development_orchard.yml.enc` and `/config/master-development_orchard.key`, while adding the latter to `.gitignore`.  You should replace the contents of the file you are editing with these credentials.
```
aws:
  access_key_id: t
  secret_access_key: t

sending_email:
  username: commissulator.development
  password: t

follow_up_boss:
  api_key: t
  subdomain: t

google:
  client_id: t.apps.googleusercontent.com
  client_secret: t

contactually:
  application_id: t
  secret: t
  token: t

microsoft:
  application_id: t
  public_key: t
  secret: https://stackoverflow.com/questions/52881340/how-does-one-open-or-view-the-private-key-delivered-from-the-microsoft-applicati
  password: t

rollbar:
  access_token: t

# Used as the base secret for all MessageVerifiers in Rails, including the one protecting cookies.
secret_key_base: t
```
4. Edit `config/database.yml` and add a db configuration for your environment.  Postgresql is strongly recommended.  If that platform isn't plausible for you, be aware that it may interfere with your ability to contribute.  However, you are welcome to try.

5. Prepare your database by specifying your environment in the commands
```
RAILS_ENV=development_orchard rails db:create
RAILS_ENV=development_orchard rails db:migrate
```
where, again, 'orchard' should be replaced with your code word.

6. You may want to set the value of RAILS_ENV in a durable way so that it doesn't need to be explicitly typed while performing command-line processes or starting Rails.  Expedient ways to do so can be discussed below.

7. Commit the .yml.enc file and push to GitHub so I can add credentials to it.  You will also provide some of the credentials yourself, as shown below.

8. Deliver the master key to me in a secure way such as iMessage or a Facebook message in Secret mode.