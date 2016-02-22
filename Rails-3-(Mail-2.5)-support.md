## merge_vars/global_merge_vars/templates
To make them work with Rails 3 (Mail 2.5), you should monkey-patch you `Mail` class with this code:
```ruby
require 'mail'

module MailFieldMonkeyPatch
  def initialize(name, value = nil, charset = 'utf-8')
    @value = value unless defined?(@value)
    super
  end
end

module Mail
  class OptionalField
    prepend MailFieldMonkeyPatch
  end
end
```
This patch should work on Ruby 2.0+!

Ruby 1.9 users would need to use `alias_method` to get prepend-like functionality.
[stackoverflow example](http://stackoverflow.com/questions/25187071/does-an-equivalent-to-prepend-method-exist-in-ruby-1-9-3)