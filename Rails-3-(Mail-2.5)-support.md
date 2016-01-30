## merge_vars/global_merge_vars/templates
To make them work with Rails 3 (Mail 2.5), you should monkey-patch you `Mail` class with this code:
```
module Mail
  class OptionalField < UnstructuredField
    def initialize(name, value, charset = nil)
      @value = value unless defined?(@value)
      super(name, value, charset)
    end
  end
end
```