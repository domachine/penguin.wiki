A typical penguin.js setup has two servers in production: The CMS Server and the CDN Server.

This article covers, how to setup the CMS Server using Heroku. Information about the CDN Server resides [in this document](https://github.com/domachine/penguin/wiki/Publish).

## 1. Prepare your project

* Create a new repository on github (You may initialize it with a README)

  ```sh
  # Clone your repository
  git clone git@github.com:username/mywebsite.git
  cd mywebsite

  # Initialize your website with a package.json
  npm init -y
  ```

* Paste **[this script](https://gist.github.com/pA1nD/34fc803f6a1da9fe1f3787a802851960)** into `/start.sh`
    
    The `start.sh` files assumes the presence of various variables. These are: `DATABASE_URL`, `REDIS_URL`, `POSTMARK_API_KEY`, `URL`, `COOKIE_SECRET`. The step below adds automatically a database and Redis. 
  - `DATABASE_URL` / `REDIS_URL` is exportet by the heroku-postgresql / heroku-redis plugin
  - `POSTMARK_API_KEY`: Register an account at postmarkapp.com and get the API key from there
  - `COOKIE_SECRET` must be added manually. It is a random string
  - `URL` is the website to the herokuapp (appname.herokuapp.com)
  - `GIT_REPO` is an URL like: `https://TOKEN@github.com/user/website-reponame.git`. It is used to push the rendered website to Github. [Find more info](https://github.com/blog/1509-personal-api-tokens) about Github tokens. [Generate a new token here](https://github.com/settings/tokens) and make sure to give "Full control of private repositories" (Checkbox: Repo).


* Add the script as a `start` script to your `package.json` and make sure the other scripts (`prebuild`, `build`, `heroku-postbuild`) are added as well. Add switches as neede... e.g. `-v pug -t [ penguin-pug-transform ]`
  ```
  {
    ...
    "scripts": {
      "start": "bash start.sh"
      "prebuild": "penguin pack",
      "build": "penguin build",
      "heroku-postbuild": "penguin pack",
      ...
    }
    ...
  }
  ```

## 2. Create Herokuapp

* Create your app on heroku

  - Make sure to have the Heroku CLI installed. [How-to install](https://devcenter.heroku.com/articles/heroku-cli)

  - Run `heroku apps:create -b heroku/nodejs --addons heroku-postgresql,heroku-redis,papertrail,filestack "YOUR_APP_NAME"`
    > HEADS UP: Make sure to include `heroku/nodejs` as a buildpack if you create and use your own heroku app. You can add it using `heroku buildpacks:set heroku/nodejs`

  - **Alternative way for experts**: This script adds an SSH key that you can add as a deploykey to your github repository! (only works on Linux and Mac or *Windows 10 Subsystem for Linux*) Use the following command
    ```sh
    curl https://gist.githubusercontent.com/domachine/1b06cd8f6da18ab80a8be615575b7cf3/raw/e2802e9189ee5a96405efdf2128fa0575087c8ea/create_website.sh | bash mywebsite

    # Follow the instructions by adding the printed ssh key as deployment key to your github repository.
    ```

* Then push it over to heroku and have fun!

  `git push heroku master`

## 3. Add/manage Users

Add a user that is allowed to login.
* Add users that are allowed to login: `heroku run bash -c 'node_modules/.bin/penguin-passwordless add_user --pg-url $DATABASE_URL --email some.email@example.com'`

* Remove users that are allowed to login: `heroku run bash -c 'node_modules/.bin/penguin-passwordless remove_user --pg-url $DATABASE_URL --email some.email@example.com'`

* List users that are allowed to login: `heroku run bash -c 'node_modules/.bin/penguin-passwordless list_users --pg-url $DATABASE_URL'`

## 4. Publish to Github pages
Information about setting up github and penguin.js [reside in this document](https://github.com/domachine/penguin/wiki/Publish).


## FAQ

* You have to login into Postmark at least once to send emails. They first allow only to send emails to your own email and it takes up to one workday for them to activate your full account (that you can send emails to other email addresses. Make sure to setup your email in the `start.sh`: `--from YOUR@email.de \`

