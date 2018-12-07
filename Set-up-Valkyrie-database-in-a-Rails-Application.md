After adding the gem to your Rails application, run the following to install Valkyrie's migrations and migrate them:

```sh
bin/rails valkyrie_engine:install:migrations && bin/rails db:migrate
```

## Engines

If you're trying the above with an engine in the `dummy` app and it can't find the rake task, ensure your library has the following:

```ruby
require 'valkyrie'`
```

in its main file (usually `lib/gemname.rb`)