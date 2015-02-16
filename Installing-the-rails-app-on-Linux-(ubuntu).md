Install `git`, `ruby`, `postgres` and `rails` on windows using these instructions:

http://monkeyhacks.com/setting-up-ruby-on-rails-and-postgresql-on-ubuntu-14-04

**No need to install mongodb or redis** 


Clone the repo:

```git
git clone git@github.com:CodeGurukul/ror-sample-project.git
```

```bash
cd ror-sample-project/upcoming
```


```bash
bundle install
```

Next, create the `upcoming_development` database in `postgres`

Then change the `username` in `config/database.yml` to your username. Same for `password` field

Then `rake db:migrate`

And finally, `bundle exec rails server`

