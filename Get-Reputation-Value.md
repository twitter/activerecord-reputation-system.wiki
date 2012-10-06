## Reputation Value

You can get a reputation value by:

```ruby
reputation_for(reputation_name)
```

## Normalized Reputation Value

You can get a normalized reputation value of by:

```ruby
normalized_reputation_for(reputation_name)
```

The normalization is computed using the following equation (assuming linear distribution):
* normalized_value = (x - min) / (max - min) if max - min&nbsp;﻿is not 0
* normalized_value = 1 if max - min is 0

## Reputation Rank

You can get a rank of the reputation among models by:

```ruby
rank_for(reputation_name)
```
