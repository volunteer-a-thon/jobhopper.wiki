# Volunteer-a-thon
---

Thanks for joining the volunteer-a-thon! Here's a primer on how to get started.

# Setting up your dev environment
---

## Set up git

Clone the repository to a convenient directory on your local machine, and set the local user for the repository. When you commit code, git should prompt you for the username and password (shared via lastpass).

* `git clone https://github.com/volunteer-a-thon/jobhopper.git`
* `git config --local user.name "volunteer-a-thon"`

To get the latest updates from the upstream `jobhopper` project, add the upstream repository. Branches should build on the upstream `develop` branch.

* `git remote add upstream https://github.com/codeforboston/jobhopper.git`
* `git fetch upstream`
* `git checkout -b <branch-name> upstream/develop`

Add a local gitignore file to your git config for the repository

* `vim .gitignore_local`
* [Add anything you want to ignore]
* Add the excludesfile line to your local git config `git config --local -e`. For example,
```
[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
        ignorecase = true
        precomposeunicode = true
        excludesfile = ~/Documents/jobhopper/.gitignore_local
```

## Add a dotenv file

Add a `.env` file to base `jobhopper` directory, and add the following lines to it, replacing the `generated Django secret key` with a key from https://miniwebtool.com/django-secret-key-generator/.

We'll set up Postgres later.

```
SECRET_KEY='<generated Django secret key>'
DB_NAME='jobhopperdatabase'
DB_USER='jobuser'
DB_PASSWORD='jobuser'
DB_HOST='127.0.0.1'
```

## Configure your environment

Install the requirements in the base project directory. Make sure you branched from the `develop` branch.

[For users of Anaconda]
* `cd <insert path here>jobhopper`
* `conda create -n jobhopper python=3.7`
* `conda activate jobhopper`
* `pip install -r requirements.txt` 

[For virtualenv users]
* `cd <insert path here>jobhopper`
* `python3.7 -m virtualenv --python=3.7 venv`
* `. ./venv/bin/activate`
* `pip install -r requirements.txt`

Add the base project directory to your `.bash_profile` and source it:
`export PYTHONPATH="<insert path here>/jobhopper"`

## Install Postgres

Install PostgreSQL with homebrew.

* `brew install postgresql`
* [Run once] Initialize the data storage area `initdb /usr/local/var/postgres`
* Start a local Postgres server: `pg_ctl -D /usr/local/var/postgres start`
* [Run once] Create a database for the project `creatdb jobhopperdatabase`
* `psql jobhopperdatabase`
* [Run once] Create the test user `CREATE ROLE jobuser SUPERUSER LOGIN PASSWORD 'jobuser';`

When you're finished with the project, you can stop the server with `pg_ctl -D /usr/local/var/postgres stop`

## Run Django

You should now be able to run migrations to populate your Django models, and run the server.

* `python manage.py migrate`
* [Optional] `python manage.py runserver` The default server should run on http://127.0.0.1:8000. Check the health API endpoint to make sure things are working as expected: http://127.0.0.1:8000/api/v1/health. Check http://127.0.0.1:8000/jobs/ to see all available endpoints.
* Make sure that `python manage.py test` works when committing code