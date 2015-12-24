## Expander

```HTML+erb
<a <%= expander('profile_content')> see more </a>
```

## Collapser

```HTML+erb
<a <%= collapser('profile_content')> see less </a>
```

## Exapanded

If the target content should be visible by default, use the `expanded` helper.

```HTML+erb
<div <%= expanded('profile_content')> Here is some extended content that starts out visible and will be hidden if the collapser is clicked. </div>
```

## Collapsed

If the target content should be hidden by default, use the `collapsed` helper.

```HTML+erb
<div <%= collapsed('profile_content')> Here is some extended content that starts out hidden and will be revealed if the expander is clicked. </div>
```
