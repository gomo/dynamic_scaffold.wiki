Suppose you have `shops` table, and want to store json object string in `data` column at `shops` table ...

# Setup

## Prepare Model to handle json object

```ruby
# app/models/shop_data.rb
class ShopData
  include ActiveModel::Model
  include ActiveModel::Attributes
  include DynamicScaffold::JSONObject::Model

  # https://www.rubydoc.info/gems/activemodel/ActiveModel/Attributes
  attribute :foobar, :string
  attribute :quz, :string

  # validations
  validates :foobar, presence: true
end
```

## Prepare shops table model

```ruby
# app/models/shop.rb
class Shop < ApplicationRecord
  include DynamicScaffold::JSONObject::Attribute

  # Specify column name with handler model.
  json_object_attributte :data, ::ShopData
end
```

## Add the json_object form item in the controller

```ruby
class ShopsController < BaseController
  include DynamicScaffold::Controller
  dynamic_scaffold Shop do |c|
    # ... setting other dynamic_scaffold

    c.form.item(:json_object, :data) do |form|
      form.item(:text_field, :foobar)
      form.item(:text_area, :quz)
    end
  end
end
```

# Notes



