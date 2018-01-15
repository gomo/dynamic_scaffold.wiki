```rb
# controller
class EventTypesController < ScaffoldController
  include DynamicScaffold::Controller
  dynamic_scaffold EventType do |config|
    # Display color block in list.
    config.list.item(:color, style: 'width: 120px;').label(_('Color')) do |rec, name|
      content_tag(
        :div,
        '',
        style: "width: 18px; height: 18px; background-color: #{rec[name]}; border-radius: 3px;"
      )
    end

    # If you set a label, the form block will be displayed even if the element is hidden.
    config.form.hidden_field(:color, id: 'color-picker').label(_('Color'))
```

```erb
<% # view %>
<%= stylesheet_link_tag    'https://cdnjs.cloudflare.com/ajax/libs/spectrum/1.8.0/spectrum.min.css', media: 'all', 'data-turbolinks-track': 'reload' %>
<%= javascript_include_tag 'https://cdnjs.cloudflare.com/ajax/libs/spectrum/1.8.0/spectrum.min.js', 'data-turbolinks-track': 'reload' %>
<%= javascript_include_tag 'https://cdnjs.cloudflare.com/ajax/libs/spectrum/1.8.0/i18n/jquery.spectrum-ja.min.js', 'data-turbolinks-track': 'reload' %>
<script>
  jQuery(function($){
    $("#color-picker").spectrum();
  });
</script>
```