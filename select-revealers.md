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

In the above example, different tasks have different associated fields that elaborate on the chosen task. Assume we have denormalized the Task model for good reasons to include fields that depend on the value of the task field. If I choose `Paint Zamboni`, I would then be able to choose `color`, but `amount` and `hours` would not be visible anymore.

## There can be only one

`highlander` - In some cases, the alternative revealable options must not all be in the form at the time it is submitted. In this case, add the `highlander` option.

