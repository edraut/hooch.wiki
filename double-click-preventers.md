## Links

#### Example

```HTML+erb
<%= link_to 'start long process', long_process_starter_path, prevent_double_click %>
```

This link will stop responding to clicks after the first one.

## Forms

#### Example

```HTML+erb
<%= form_for payment do |f| %>
  <%= f.submit 'Make Payment', prevent_double_submit %>
<% end %>
```

This submit button will stop responding to clicks after the first one.