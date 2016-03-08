## Key Bindings

```HTML+ERB
<a href="go_forward" <%= bind_key_attrs("right") %>>forward</a>
```

In this example, pressing the right arrow key will click the forward link.

```HTML+ERB
<%= ajax_link 'backward' go_back_path, bind_key("left"), '#some_target' %>
```

In this example, pressing the left arrow key will click the backward link, submitting it via [Thin Man](https://github.com/edraut/thin-man/wiki) ajax (requires [Thin Man](https://github.com/edraut/thin-man/wiki)).