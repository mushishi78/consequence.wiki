`Consequence::Utils` houses a few utility methods that can be included into classes to help work with monads.

## `#m`

As a shorthand for the `Object#method` method, it can be useful to alias this to `m`, such as in the Success/Failure example.

## `send_to_value` and `send_to_monad`

`send_to_value` and `send_to_monad` are utility methods that can be included from `Consequence::Utils`. They create procs that pass their arguments to the send method on the value and monad respectively.

``` ruby
include Consequence::Utils

Monad[2] >> send_to_value(:**, 3) # Monad[8]
```

## core_ext

To include this utilities into Object,  so that they are available within all objects:

``` ruby
require 'consequence/core_ext/utils'
```