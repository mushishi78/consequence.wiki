## Utils

### `send_to_value` and `send_to_monad`

`send_to_value` and `send_to_monad` are utility methods that can be included from `Consequence::Utils`. They create procs that pass their arguments to the send method on the value and monad respectively.

``` ruby
include Consequence::Utils

Monad[2] << send_to_value(:**, 3) # Monad[8]
```

To include into Object to be available within all objects:

``` ruby
require 'consequence/core_ext/utils'
```

### `Object#m`

As a shorthand for the `Object#method` method, it can be useful to alias this to `m`, such as in the Success/Failure example. To do this for all objects:

``` ruby
require 'consequence/core_ext/m_alias'
```

### `Symbol#to_proc`

`Symbol#to_proc` can't be used to call private methods. This is inconvenient if you want an object to wrap itself up and call it's own private methods with symbols. To use that style of notation, you can add this:

``` ruby
require 'consequence/core_ext/private_symbol_proc'
```