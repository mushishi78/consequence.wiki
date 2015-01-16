``` ruby
require 'consequence'

module LongProcess
  include Consequence

  def self.run(&b)
    e = Eventually[ASYNCHRONOUS] >> APPEND
    e.execute(b)
  end

  private

  ASYNCHRONOUS = ->(callback) do
    Thread.new do
      sleep 1
      callback.('hello')
    end
  end

  APPEND = ->(callback){ ->(v) { callback.(v << ' world') } }
end

thr = LongProcess.run { |v| puts v }
thr.join
# $ hello world
```