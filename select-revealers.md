## Example

```ruby
class Task < ActiveRecord::Base
  KINDS = ['Eat Apples','Wait for Godot','Paint Zamboni']
end
```

```HTML+erb
<%= f.select :kind, Task::KINDS, {}, revealer(:task_kind) %>

<%= f.text_field :amount, revealer_option(:task_kind, trigger: 'Eat Apples') %>
<%= f.text_field :hours, revealer_option(:task_kind, trigger: 'Wait for Godot' %>
<%= f.select :color, Zamboni::COLORS, {},
      revealer_option(:task_kind, trigger: 'Paint Zamboni') %>
```

In the above example, different tasks have different associated fields that elaborate on the chosen task. Assume we have decided to denormalize the `Task` model to include fields that depend on the value of the task field. If I choose `Paint Zamboni`, I would then be able to choose `color`, but `amount` and `hours` would not be visible anymore.

## The Helpers

#### revealer(id)
Use this helper to designate a select that should control the visibility of other elements.

`id` - a string that connects this revealer to its subordinate elements

#### revealer_option(id, trigger: <string>, trigger: <json array>)
Use this helper to designate a subordinate element that should show/hide based on the selected value of the associated revealer.

`id` - a string that matches one from a revealer, tying this option to said revealer.

`trigger` - a value from the revealer which, when selected, will reveal this option.

`triggers` - a json array of values, any of which can be selected on the revealer to reveal this option.

## There can be only one

`highlander` - In some cases, the alternative revealable options must not all be in the form at the time it is submitted. In this case, add the `highlander` option.

```HTML+erb
<%= form_for product do |f| %>
  <%= f.select :terms_source, ['delegate','edit here'], {},
      revealer(:terms_source, highlander: true) %>

  <div <%= revealer_target_attrs(:terms_source) %></div>

  <%= f.text_field :terms, revealer_option(:terms_source, trigger: 'edit here') %>

  <div <%= revealer_option_attrs(:terms_source, trigger: 'delegate')>
    Vendor Terms: <%= product.vendor.terms %>
  </div>
<% end %>
```

In the example above, the user chooses the source for the terms for the product. If they choose 'delegate', it will simply display the terms from the product's vendor and move the terms field outside the form so it won't be submitted. If the user chooses 'edit here', the vendor terms will be hidden and moved outside the form, while the terms field will be displayed and placed inside the form for submittal. We assume that the product model only delegates to the vendor if the terms field is null, so that the terms must not be submitted and saved if they should be delegated to the vendor.

#### revealer_target_attrs(id)

`id` the id must match the id of a revealer. When the revealer is changed, the resulting option is moved into this DOM element.

