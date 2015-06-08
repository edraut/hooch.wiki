## Example

```HTML+erb
<ul <%= tab_set('account_sections')%>>
  <li <%= tab_trigger('profile')%>>Profile</li>
  <li <%= tab_trigger('orders')%>>Orders</li>
  <li <%= tab_trigger('friends')%>>Friends</li>
</ul>

<div <%= tab_content('profile')%>> ...profile info here... </div>
<div <%= tab_content('orders')%>> ...orders here...</div>
<div <%= tab_content('friends')%>> ...friends here... </div>
```

## Hooch tabs consist of 3 parts.

1. The Tab Set <br>
  This is a wrapper around all the tab controls for this particular set of tabs.
2. The Tab Triggers <br>
  These are the clickable elements which, when clicked, open an associated piece of content.
3. The Tab Content <br>
  These are the content blocks controlled by the Tab Triggers
