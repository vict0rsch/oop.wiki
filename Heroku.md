### Apps
* `oop-stage` to test
* `oop-pro`  for prod

### Connect
`heroku login`

### Create PostgreSQL DB
(hobby-dev plan)

`heroku addons:create heroku-postgresql:hobby-dev --app oop-stage`

### Upgrade DB

`heroku run python manage.py db upgrade --app oop-stage`

### Push to app

`git push stage master`

### Populate DB
Only once from empty but upgraded DB, with `data.min.json` in `/static/`

`heroku run python populate.py --app oop-stage`