``` ruby
require 'Consequence'
include Consequence

class SafeHash < Monad
  include Consequence::Utils

  def to_proc
    ->(_, monad) do
      value.reduce(monad) { |m, key| m >> send_to_value(:[], key) }
    end
  end
end

hash = {user: {orders: {1 => {price: 3.99} } } }

Something[hash] >> SafeHash[[:user, :orders, 1, :price]] # Consequence::Something[3.99]
Something[hash] >> SafeHash[[:user, :orders, 0, :price]] # Consequence::Nothing[nil]
```