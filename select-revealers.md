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

In the above example, different tasks have different associated fields that elaborate on the chosen task. If I choose `Paint Zamboni`, I should then be able to choose `color`, but `amount` and `hours` should not be visible anymore.

## There can be only one

`highlander` - In some cases, the alternative revealable options must not all be in the form at the time it is submitted. In this case, add the `highlander` option.

