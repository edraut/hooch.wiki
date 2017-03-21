## Emptier Helper

```HTML+ERB
<a <%= emptier("#new_user_container") %>>cancel</a>
```

In this example, clicking the link will empty the dom element with the id `new_user_container`.

## Remover Helper

```HTML+ERB
<a <%= remover("#new_user_container") %>>cancel</a>
```

In this example, clicking the link will remove the dom element with the id `new_user_container`.