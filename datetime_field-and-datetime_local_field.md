datetime_field and datetime_local_field are not supported. Because the seconds of time is displayed in the field, but you can not edit it(I tried it with chrome).

If you use them, I recommend using `:block`.

```rb
      c.form.item(:block, :created_at) do |form, _field|
        date = form.object.created_at ? form.object.created_at : Time.zone.now
        form.datetime_field(:created_at, value: date.strftime('%Y-%m-%dT%H:%M'))
      end
```