ActiveRecord Reputation System allows you to query for records with reputation values.

## Query with reputation

You can query for records with a reputation value by:

```ruby
ActiveRecord::Base.with_reputation(reputation_name, scope)
```

For example:
```ruby
User.with_reputation(:karma).where("karma > ?", 3).order("karma")
```

## Query with normalized reputation

You can query for records with a normalized reputation value by:

```ruby
ActiveRecord::Base.with_normalized_reputation(reputation, scope)
```

For example:
```ruby
User.with_normalized_reputation(:karma).where("karma > ?" > 0.5).order("karma")
```

Note: Above query methods does not support calcualtion methods such as count, sum and etc, and includes yet.
