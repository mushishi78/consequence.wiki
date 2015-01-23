``` ruby
require 'consequence'
require 'net/http'
require 'json'

class MakeGetRequest
  include Consequence

  def self.create(url, &b)
    eventually = Eventually[new(url)] >> ParseJSON
    eventually.execute(b)
  end

  def initialize(url)
    @url = url
  end

  def call(callback)
    Thread.new { callback.(Net::HTTP.get(URI(@url))) }
  end
end

module ParseJSON
  def self.call(callback)
    ->(v) { callback.(JSON.parse(v)) }
  end
end

thr = MakeGetRequest.create('https://rubygems.org/api/v1/gems/rails.json') do |result|
  p result['authors']
end

thr.join
# $ David Heinemeier Hansson
```