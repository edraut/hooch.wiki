## Key Bindings

```HTML+ERB
<a href="go_forward" <%= bind_key_attrs("right") %>>forward</a>
```

In this example, pressing the right arrow key will click the forward link.

```HTML+ERB
<%= ajax_link 'backward' go_back_path, bind_key("left"), '#some_target' %>
```

In this example, pressing the left arrow key will click the backward link, submitting it via [Thin Man](https://github.com/edraut/thin-man/wiki) ajax (requires [Thin Man](https://github.com/edraut/thin-man/wiki)).

These are the keys you can bind:
```
backspace
tab
return
return
shift
ctrl
alt
pause
capslock
esc
space
pageup
pagedown
end
home
left
up
right
down
insert
del
;
=
0
1
2
3
4
5
6
7
8
9
*
+
-
.
/
f1
f2
f3
f4
f5
f6
f7
f8
f9
f10
f11
f12
numlock
scroll
-
;
=
,
-
.
/
`
[
\
]
```