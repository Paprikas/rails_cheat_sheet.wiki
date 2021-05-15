## Finding warnings

Insert to application.rb before `Bundler.require(*Rails.groups)` or require as lib

```ruby
# lib
if defined?(Bundler)
  ...
  require_relative '../lib/warning_handlers/ruby'
  ...
end
```

```ruby
module WarningHandlers
  module Ruby
    class Warning < StandardError; end

    def warn(message)
      exception = Warning.new(message)
      raise exception # Or send to notification system
    end
  end
end

Warning.singleton_class.prepend(WarningHandlers::Ruby)
```