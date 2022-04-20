Push custom branch

`git push heroku custom_branch:master`

Run migration

`heroku run rake db:migrate`

Open console

`heroku run rails console`

Reset database

```
heroku pg:reset DATABASE_URL --confirm APP_NAME
heroku run rake db:migrate
heroku run rake db:seed
```