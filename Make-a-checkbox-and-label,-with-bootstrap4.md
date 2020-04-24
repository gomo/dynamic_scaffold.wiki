```rb
config.form.item(:block, :is_off) do |form, field|
  tag.div class: 'form-check' do
    concat form.check_box field.name, id: field.name, class: 'form-check-input'
    concat tag.label _('休み'), for: field.name, class: 'form-check-lable'
  end
end
```