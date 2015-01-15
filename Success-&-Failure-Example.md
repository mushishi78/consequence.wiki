``` ruby
require 'consequence'

module CreateUser
  class << self
    include Consequence
    alias_method :m, :method
 
    def create(attributes)
      Success[attributes] >> m(:build) >> m(:validate) >> m(:persist)
    end

    private
 
    def build(attributes)
      User.new(attributes)
    end
 
    def validate(user)
      validator = UserValidator.new(user)
      validator.valid? ? Success[user] : Failure[validator.errors]
    end

    def persist(user)
      user.save
    end
  end
end
 ```
 
If the `User#new` raises an exception, the `validate` and `persist` methods won't be called, and a `Failure` monad will be returned with the exception as it's `value`.

If the `validator` finds the new user to be invalid, the `persist` method will not be called and a `Failure` monad will be returned with the errors as it's `value`.