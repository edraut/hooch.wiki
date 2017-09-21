## Basic Example

### Set up the sorter container
Every direct child of this container will be treated as a sortable list element, so be sure not to include other non-sortable elements.
```HTML+erb
<div data-sorter href="<%= update_all_offerings_path %>">
  <%= render partial: 'show', collection: offering_kind.offerings, as: :offering %>
</div>
```

### Set up the sortable list elements
If you don't include a child element with the `data-drag-handle` attribute, the entire element will be draggable.

hooch will construct a params array for the list named after the class portion of the dom_id string. It assumes you use the same formatting as Rails' `dom_id` method. There is an option to have polymorphic ids for lists with disparate types, discussed later on this page.
```HTML+erb
<div id="<%= dom_id offering %>">
  <%= offering.name %>
  <div data-drag-handle>↕</div>
</div>
```

### Create your update_all action in your controller
This assumes you've set up the custom route for this action.
```ruby
def update_all
  offerings = Offering.find(params[:offering])
  offerings.each do |offering|
    new_sort_order = params[:offering].index(offering.id.to_s)
    offering.update_attribute(:sort_order, new_sort_order)
  end
  head(:ok)
end
```
Voilà!
Now when you drag the elements in the list around, they will automatically be re-sorted when you drop. You can customize the sort field you use in the controller action as desired, but the param will always match the first part of the `dom_id` string.

## Polymorphic Example

### Add the `data-polymorphic-id` attribute to get the behavior
```HTML+erb
<div data-sorter data-polymorphic-id="true" href="<%= update_all_offerings_path %>">
  <%= render partial: 'show', collection: offering_kind.offerings, as: :offering %>
</div>
```
Your individual sort elements can now have differing classes and still be submitted correctly. The param will now be named `polymorphic_items`, and it will be up to you to split the dom_id string for each, figure out what type of thing it is, and sort it according to your sort logic.
