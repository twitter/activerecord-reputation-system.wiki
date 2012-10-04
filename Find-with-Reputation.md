ActiveRecord Reputation System allows you to find records with reputation values.

Includes the specified reputation value for the given name via a normal Active Record find query.

```ruby
ActiveRecord::Base.find_with_reputation(reputation_name, find_scope, options)
```

For example:
```ruby
User.find_with_reputation(:karma, :all, {:select => "id", :conditions => ["karma > ?", 3], :order => "karma"})
```

Includes the specified normalized reputation value for the given name via a normal Active Record find query.

```ruby
ActiveRecord::Base.find_with_normalized_reputation(reputation_name, find_options)
```

For example:
```ruby
User.find_with_normalized_reputation(:karma, :all, {:select => "id", :conditions => ["karma > ?", 0.5], :order => "karma"})
```

Includes the specified reputation value for the given name via a normal Active Record count query.

```ruby
ActiveRecord::Base.count_with_reputation(reputation_name, find_options)
```

This method returns a SQL statement as a string rather than a query result.

```ruby
ActiveRecord::Base.find_with_reputation_sql(reputation_name, find_options)
```
