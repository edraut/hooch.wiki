Works for both `<select>` tags and `<input type="checkbox">`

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

#### revealer(id, highlander: boolean)
Use this helper to designate a select that should control the visibility of other elements.

`id` - a string that connects this revealer to its subordinate elements

`type` - a subclass for the revealer

#### revealer_attrs(id, highlander: boolean)

Same as `revealer`, but generates raw html attributes instead of a ruby hash of attributes. Use this if you are not inside an ERB block.

#### revealer_option(id, trigger: &lt;string&gt;, triggers: &lt;json array&gt;)
Use this helper to designate a subordinate element that should show/hide based on the selected value of the associated revealer.

`id` - a string that matches one from a revealer, tying this option to said revealer.

`trigger` - a value from the revealer which, when selected, will reveal this option.

`triggers` - a json array of values, any of which can be selected on the revealer to reveal this option.

#### revealer_option_attrs(id, trigger: &lt;string&gt;, triggers: &lt;json array&gt;)

Same as `revealer_option`, but generates raw html attributes instead of a ruby hash of attributes. Use this if you are not inside an ERB block.

## There can be only one

`highlander` - In some cases, the alternative revealable options must not all be in the form at the time it is submitted. In this case, add the `highlander` option.

```HTML+erb
<%= form_for :transaction do |f| %>
  <%= f.select :vendor, Vendor.all, {},
      revealer(:vendor, highlander: true) %>

  <div <%= revealer_target_attrs(:vendor) %> ></div>

  <%= Vendor.all.each do |vendor| %>
    <%= f.select :product, vendor.products, {}, revealer_option(:vendor, trigger: vendor.id) %>
  <% end %>
<% end %>
```

In the example above, when the user chooses the vendor, hooch will display the products from the chosen vendor and move the product selects for the other vendors outside the form so they won't be submitted.

It doesn’t matter where you render the revealer_options on the page. They will be automatically hidden and moved outside the form by hooch, and the selected one will be revealed in the target, as described below.

#### revealer_target_attrs(id)

`id` the id must match the id of a revealer. When the revealer is changed, the triggered option is moved into this DOM element.

## Radio Buttons

```HTML+erb
<input type="radio" name="animal" value="narwhal" <%= revealer_attrs(:animal) %>> Narwahl!
<input type="radio" name="animal" value="otter" <%= revealer_attrs(:animal) %>> Otter!

<div <%= revealer_option_attrs(:animal, trigger: 'narwhal')%> 
   style="display: none;" >
  Narwhals have snaggleteeth!
</div>
	
<div <%= revealer_option_attrs(:animal, trigger: 'otter')%>
   style="display: none;" >
  Otters are both adorable and vicious. Don't piss an otter off.
</div>
```

## Check Boxes
```HTML+erb
<input type="checkbox" name="otter" <%= revealer_attrs(:otter) %>> Otter!
<input type="checkbox" name="narwhal" <%= revealer_attrs(:narwhal) %>> Narwhal!

<div <%= revealer_option_attrs(:narwhal, trigger: 'true')%> 
   style="display: none;" >
  Narwhals have snaggleteeth!
</div>
	
<div <%= revealer_option_attrs(:otter, trigger: 'true')%>
   style="display: none;" >
  Otters are both adorable and vicious. Don't piss an otter off.
</div>
```
