## Example
```HTML+erb
<div>
  This mid-century modern desk glows from a
    glorious meeting of stainless steel and rosewood. (<%= link_to '?', '', hide_show('#explanation')%>)</div>
<div id="explanation" class="hidden">
  This is where we put a very long explanation of the desk
  materials that would clutter the page if we left it visible by default.
</div>
```

#### hide_show(target_selector) => Hash

The `target_selector` is a css selector that identifies the content to be toggled. This returns a hash to be used in an ERB tag for a clickable element.

#### hide_show_attrs(target_selector) => String (of HTML element attributes)

This version returns a string of HTML element attributes for inserting into plain HTML
