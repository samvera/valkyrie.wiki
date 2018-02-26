After adding the gem to your Rails application, run the following to install Valkyrie's migrations and migrate them:

```sh
bin/rails valkyrie_engine:install:migrations && bin/rails db:migrate
```