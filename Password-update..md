You would like to be able to update the password of the user model even if you submit it empty. However, you will want to make it required when newly registering.

It is possible using the `if`/`unless` method and the `proxy` method.

1. Add virtual attributes to the model.

```rb
# app/models/user.rb
class User < ApplicationRecord
  attr_reader :password_edit, :password_confirmation_edit

  def password_edit=(value)
    @password_edit = value
    # If the value is not empty, assign it to the original attribute.
    self.password = value if value.present?
  end

  def password_confirmation_edit=(value)
    @password_confirmation_edit = value
    # If the value is not empty, assign it to the original attribute.
    self.password_confirmation = value if value.present?
  end
end
```

2. Configure dynamic scaffold.

```rb
# app/controllers/users_controller.rb
class UsersController < ApplicationController
  include DynamicScaffold::Controller
  dynamic_scaffold User do |config|
    ...
    # When it is new, generate a form field with normal attributes.
    config.form.password_field(:password)
      # `if` will not be rendered if the specified block returns false.
      .if {|p| ['new', 'create'].include? p[:action]}
    config.form.password_field(:password_confirmation)
      .if {|p| ['new', 'create'].include? p[:action]}

    # When it is update, generate a form field with virtual attributes.
    config.form.password_field(:password_edit)
      # `proxy` uses the label and error messages with specified attribute.
      .proxy(:password)
      .if {|p| ['edit', 'update'].include? p[:action]}
    config.form.password_field(:password_confirmation_edit)
      .proxy(:password_confirmation)
      .if {|p| ['edit', 'update'].include? p[:action]}
    ...
```
