To save localized values, you need to set accepts_nested_attributes_for in your model.

```rb
class Shop < ApplicationRecord
  translates :keyword
  accepts_nested_attributes_for :translations
```

If you wont validate, use [globalize-accessors](https://github.com/globalize/globalize-accessors).

```rb
class Shop < ApplicationRecord
  translates :desc, :keyword
  accepts_nested_attributes_for :translations
  globalize_accessors :locales => [:en, :ja], :attributes => [:keyword]
  [:en, :ja].each do |locale|
    validates :"keyword_#{locale}", presence: true
  end
```