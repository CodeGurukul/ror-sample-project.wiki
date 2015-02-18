Install `git`, `ruby 2.2.0`, `postgres` and `rails 4.2.0` on windows using these instructions:

http://www.developingandrails.com/2015/02/install-ruby-on-rails-in-windows-and.html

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

Then change the `username` in `config/database.yml` to your username. Same for password

Then `rake db:migrate`

And finally, `bundle exec rails server`


