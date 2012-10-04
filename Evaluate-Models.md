Adds an evaluation for the reputation with the specified name. This method throws an exception if the source has already evaluated the target.

```ruby
add_evaluation(reputation_name, evaluation_value, source)
```

Updates an existing evaluation for the reputation with the specified name by the specified source.

```ruby
update_evaluation(reputation_name, evaluation_value, source)
```

Adds an evaluation for the reputation with the specified name if it exists; otherwise it updates the existing evaluation.

```ruby
add_or_update_evaluation(reputation_name, evaluation_value, source)
```

Deletes an evaluation for the reputation with the specified name submitted by the specified source. It returns nil if it does not exist.

```ruby
delete_evaluation(reputation_name, source)
```

Deletes an evaluation for the reputation with the specified name submitted by specified source. Raises an exception if it does not exist.

```ruby
delete_evaluation!(reputation_name, source)
```

Increase an evaluation value for the reputation with the specified name by given value. This method adds a new evaluation if the source has not already evaluated the target.

```ruby
increase_evaluation(reputation_name, value, source)
```

Decrease an evaluation value of the reputation with the specified name by given value. This method adds a new evaluation if the source has not already evaluated the target.

```ruby
decrease_evaluation(reputation_name, value, source)
```
