Returns all active record instances evaluated by a given source for a given reputation name.

```ruby
ActiveRecord::Base.evaluated_by(reputation_name, source)
```

For example:
```ruby
Question.evaluated_by(:votes, @user)
```
