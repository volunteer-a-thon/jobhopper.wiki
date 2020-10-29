# Volunteer-a-thon
---

Thanks for joining the volunteer-a-thon! Here's a primer on how to get started.

# Setting up your dev environment
---

## Set up git

If you have your own GitHub account, proceed with your personal account. First, fork the repository at https://github.com/codeforboston/jobhopper

Clone the forked repository to a convenient directory on your local machine, go to that directory, and set the local user for the repository. When you commit code, git should prompt you for the username and password.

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
* `virtualenv venv` [If you don't have python3.7 virtualenv installed, but you do have 3.7, do `pip3.7 install virtualenv` now]
* `. ./venv/bin/activate`
* `pip install -r requirements.txt` [If you get an error like 'pg_config executable not found' here, skip down to installing postgres and return to this after. If you get a psycopg2 error, try installing psycopg2-binary and make sure all other requirements are covered.]


Add the base project directory to your `.bash_profile` and source it:
`export PYTHONPATH="<insert path here>/jobhopper"`

## Install Postgres

Install PostgreSQL with homebrew.

* `brew install postgresql` [This may take a while, depending on the last time you updated homebrew]
* [Run once] Initialize the data storage area `initdb /usr/local/var/postgres` [You may get an init error that says that the directory already exists. If it does, you can skip this step]]
* Start a local Postgres server: `pg_ctl -D /usr/local/var/postgres start`
* [Run once] Create a database for the project `createdb jobhopperdatabase`
* `psql jobhopperdatabase`
* [Run once] Create the test user `CREATE ROLE jobuser SUPERUSER LOGIN PASSWORD 'jobuser';`

When you're finished with the project, you can exit the database with `\q` and stop the server with `pg_ctl -D /usr/local/var/postgres stop` [Don’t stop the server until you’re ready to end coding for the day! You’ll need it up and running for Django]


## Run Django

You should now be able to run migrations to populate your Django models, and run the server.

* `python manage.py migrate` [If you see **psycopg2.OperationalError: could not connect to server: Connection refused[…]**, restart the Postgres server and try again]
* [Optional] `python manage.py runserver` The default server should run on http://127.0.0.1:8000. Check the health API endpoint to make sure things are working as expected: http://127.0.0.1:8000/api/v1/health. Check http://127.0.0.1:8000/api/v1/jobs/ to see all available endpoints.
* Make sure that `python manage.py test` works when committing code. Commit to your forked repository, then open a pull request once your issue is complete.