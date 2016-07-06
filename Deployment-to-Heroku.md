# Prerequisite

Install _heroku Toolbelt_

https://toolbelt.heroku.com/

# Run

Log in using email and password of my account.

```sh
$ heroku login
```

Change directory into where _manage.py_ locates.

```sh
$ cd TeamBuilder/mysite
```

Create repository linked to my heroku app.

```sh
$ git init
$ git remote add heroku https://git.heroku.com/sysu-team-builder.git
```

Access the website locally or online.

```sh
$ heroku open
$ heroku local
```

Make changes and deploy to heroku. Deployment message should be expected.

```sh
$ git add -A
$ git commit -m "Commit Message"
$ git push heroku master
```

```sh
Counting objects: 7957, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (6883/6883), done.
Writing objects: 100% (7957/7957), 13.01 MiB | 256.00 KiB/s, done.
Total 7957 (delta 2068), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Using set buildpack heroku/python
remote: -----> Python app detected
remote:      $ pip install -r requirements.txt
remote: 
remote:      $ python manage.py collectstatic --noinput
remote:        101 static files copied to '/app/mysite/staticfiles', 101 post-processed.
remote: 
remote: 
remote: -----> Discovering process types
remote:        Procfile declares types -> web
remote: 
remote: -----> Compressing...
remote:        Done: 62.7M
remote: -----> Launching...
remote:        Released v6
remote:        https://sysu-team-builder.herokuapp.com/ deployed to Heroku
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/sysu-team-builder.git
 + 0280acb...63abc4a master -> master (forced update)
```