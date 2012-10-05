## Get evaluators

You can get all records that have evaluated the target by:

```ruby
evaluators_for(reputation_name) 
```

## Get evaluated records

You can get all records that have been evaluated by a given source by:

```ruby
ActiveRecord::Base.evaluated_by(reputation_name, source)
```

For example:
```ruby
Question.evaluated_by(:votes, @user)
```
