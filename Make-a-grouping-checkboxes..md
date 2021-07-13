```ruby
    config.form.item(:block, :sales_type_ids, multiple: true) do |form, field|
      tag.div class: 'wrapper' do
        # Need when submitted with empty check.
        concat(form.hidden_field(:sales_type_ids, value: '', multiple: field.multiple))

        # Group iteration
        SalesTypeCategory.eager_load(:sales_types).merge(SalesType.alived).ordered.merge(SalesType.ordered).each do |category|
          concat(
            tag.div(class: 'category mb-3') do
              concat(
                tag.div(category.name, class: 'category_name font-weight-bold border-bottom')
              )
              concat(
                tag.div(class: 'items py-2') do

                  # Item iteration
                  category.sales_types.each do |sales_type|
                    id = "#{field.name}_#{sales_type.id}"
                    concat(
                      tag.div(class: 'form-check form-check-inline', style: 'width: 390px;') do
                        concat(
                          form.check_box(field.name, {
                            checked: form.object.sales_type_ids.include?(sales_type.id),
                            id: id,
                            multiple: field.multiple,
                            include_hidden: false,
                            class: 'form-check-input',
                          }, sales_type.id)
                        )
                        concat tag.label sales_type.name, for: id, class: 'form-check-lable'
                      end
                    )
                  end
                end
              )
            end
          )
        end
      end
    end.label(_('メニュー'))
```