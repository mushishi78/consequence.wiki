``` ruby
require 'consequence'
require 'consequence/core_ext/utils'

module CreateUser
  class << self
    include Consequence
 
    def create(attributes)
      Success[attributes] >> User.m(:new) >> m(:validate) >> :save
    end

    private
 
    def validate(user, monad)
      validator = UserValidator.new(user)
      validator.valid? ? monad : Failure[validator.errors]
    end
  end
end
 ```
 
If the `User#new` raises an exception, the `validate` and `save` methods won't be called, and a `Failure` monad will be returned with the exception as it's `value`.

If the `validator` finds the new user to be invalid, the `save` method will not be called and a `Failure` monad will be returned with the errors as it's `value`.