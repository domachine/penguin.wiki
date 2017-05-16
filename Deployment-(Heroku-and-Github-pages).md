* Create a new repository on github (You may initialize it with a README)

  ```sh
  # Clone your repository
  git clone git@github.com:domachine/mywebsite.git
  cd mywebsite

  # Initialize your website with a package.json
  npm init -y
  ```

* Paste [this](https://gist.github.com/domachine/3ca4cfdb95ea4276d2891761540eed0b) script into `scripts/start.sh` and add it as a `start` script to your `package.json`
  ```json
  {
    ...
    "scripts": {
      "start": "bash scripts/start.sh"
      ...
    }
    ...
  }
  ```

* Use the following commands to create your app on heroku

  ```sh
  curl https://gist.githubusercontent.com/domachine/1b06cd8f6da18ab80a8be615575b7cf3/raw/e2802e9189ee5a96405efdf2128fa0575087c8ea/create_website.sh | bash mywebsite

  # Follow the instructions by adding the printed ssh key as deployment key to your github repository.
  ```

* Then push it over to heroku and have fun!

  `git push heroku master`

## FAQ

* The `start.sh` files assumes the presence of various variables. These are:
`DATABASE_URL`, `POSTMARK_API_KEY`, `URL`, `DATABASE_URL`, `REDIS_URL`, `COOKIE_SECRET`.
The step above adds automatically a database, Redis and Postmark. Only the environment variable `COOKIE_SECRET` must be added manually

* You have to login into Postmark at least once to send emails. They first allow only to send emails to your own email and it takes up to one workday for them to activate your full account (that you can send emails to other email addresses.

* Add users that are allowed to login: `heroku run bash -c 'node_modules/.bin/penguin-passwordless add_user --pg-url $DATABASE_URL --email some.email@example.com'`

* Remove users that are allowed to login: `heroku run bash -c 'node_modules/.bin/penguin-passwordless remove_user --pg-url $DATABASE_URL --email some.email@example.com'`

* List users that are allowed to login: `heroku run bash -c 'node_modules/.bin/penguin-passwordless list_users --pg-url $DATABASE_URL'`