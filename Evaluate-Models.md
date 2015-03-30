## Add or update an evaluation

```ruby
add_evaluation(reputation_name, evaluation_value, source)

update_evaluation(reputation_name, evaluation_value, source)

add_or_update_evaluation(reputation_name, evaluation_value, source)
```

`add_evaluation` raises an exception if the source has already evaluated for the reputation. You can use `add_or_update_evaluation` to avoid this.

## Add or delete an evaluation

```ruby
add_or_delete_reputation(reputation_name, evaluation_value, source)
```

## Delete an evaluation

```ruby
delete_evaluation(reputation_name, source)

delete_evaluation!(reputation_name, source)
```

`delete_evaluation` returns true or false, while `delete_evaluation!` raises an exception on failure. 

## Increase or decrease an evaluation value

With the following methods, you can increase and decrease evaluation value, instead of add or remove them. They add a new evaluation if it does not exist.

```ruby
increase_evaluation(reputation_name, value, source)

decrease_evaluation(reputation_name, value, source)
```

## Check if evaluated

You can check if the target record has already been evaluated by a given source:

```ruby
has_evaluation?(reputation_name, source)
```

## Get evaluation value

You can get evaluation value for the target record by a given source:

```ruby
evaluation_by(reputation_name, source)
```

It will return `nil` if the target record hasn't been evaluated by a given source.
