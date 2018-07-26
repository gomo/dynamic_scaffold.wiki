We support the [cropper](https://fengyuanchen.github.io/cropper/) for `carrierwave_image`.

First, you load javascript and css in you edit view. You must read both new and edit.

```erb
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.4.1/cropper.css" />
<script src="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.4.1/cropper.js"></script>
<%= render 'dynamic_scaffold/bootstrap/edit' %>
```

```erb
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.4.1/cropper.css" />
<script src="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.4.1/cropper.js"></script>
<%= render 'dynamic_scaffold/bootstrap/new' %>
```

Then pass the options of cropper to item method in your controller.

```rb
class ShopController < ApplicationController
  include DynamicScaffold::Controller
  dynamic_scaffold Shop do |config|

    config.form.item(
      :carrierwave_image,
      :image,
      cropper: { aspectRatio: 16.0 / 9.0, }
    )
```

And, mount image uploader and add virtual attribute `cropper_{attribute_name}` to model,

```rb
class Shop < ApplicationRecord
  mount_uploader :image, ShopImageUploader
  attr_accessor :cropper_image
```

And, add the process to the uploader. We have set cropper information in the model 'cropper_ [column_name]` attribute with JSON format.

```rb
class ShopImageUploader < CarrierWave::Uploader::Base
  include CarrierWave::MiniMagick

  process :crop

  def crop
    if model.cropper_image
      detail = JSON.parse(model.cropper_image)
      manipulate! do |img|
        img.crop("#{detail['width']}x#{detail['height']}+#{detail['x']}+#{detail['y']}")
        img
      end
    end
  end
```

If you want to process after validate, use before_save hook of the model instead of the uploader's `process`.

```rb
class ShopImageUploader < CarrierWave::Uploader::Base
  include CarrierWave::MiniMagick

  def crop
...
```

```rb
class Shop < ApplicationRecord
  mount_uploader :image, ShopImageUploader
  attr_accessor :cropper_image
  before_save :crop_image

  def crop_image
    return unless image_changed?
    return if image.blank?
    image.crop
  end
```



