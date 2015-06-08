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

## All the Options

### tab_set(name, type: nil, default_tab: nil)
`name` the identifier for this set of tabs. Used as the key when adding history changes to the url.

`type` if set to `:ajax`, this will cause the tab content elements to be filled via ajax when tabs are clicked the first time.

`default_tab` this is the label of the tab to be loaded when the tab set is initialized.

### tab_trigger(target_id, push_state: nil)
* 


