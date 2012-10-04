Returns the value of the reputation with the given name.

`reptuation_for(reputation_name)`

Returns the normalized reputation value of the reputation with the given name.
The normalization is computed using the following equation (assuming linear distribution):
* normalized_value = (x - min) / (max - min) if max - min&nbsp;﻿is not 0
* normalized_value = 1 if max - min is 0

`normalized_reptuation_for(reputation_name)`

Returns the rank of the reputation among models with the reputation with the given name.

`rank_for(reputation_name)`
