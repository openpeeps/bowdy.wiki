## Variable declaration (compile-time)
Variables can hold values like `NTString`, `NTInt`, `NTSize`, `NTColor`, `NTBool`, `NTFloat`, `NTArray`, `NTObject`
```bass
$color = lightgreen

$sizes = {
  extraSmall: .75rem
  small: .9rem
  normal: 1rem
  medium: 1.25rem
  big: 2rem
  extraBig: 3.25rem
}
```

## Conditional statements

`if`, `elif`, `else` conditionals
```bass
if $color == lightgreen:
  // if body
elif $color == blue:
  // elif body
else:
  // else body
```
`case` block

```bass
case $color:
  of lightgreen:
    // body
  of blue:
    // ...
  else:
    // ...
```

## Loops
```bass
$mainColors = [blue, black]
for $color in $mainColors:
  .btn-{$color}
    background-color: $color
    color: white
```

## Magic functions

- `@import`
- `@extend`
- `@json`
- `@yaml`
- `@mixin`
- `@startsWith`
- `@endsWith`
- `@contains`

### @import
Import partials or any other stylesheets
```bass
@import "button.bass"
```

### @extend
Similar with SASS `@extend`, no need for introduction
```bass
.form-control
  border-width: 2px

.form-control-dark
  @extend .form-control
```

### @json
Transforms a `JSON` stream into a stylesheet
```bass
$config = @json "sample.json"

for $color in $config.colors:
  .btn-{$color}
    color: $color
```

### @yaml
Basically, similar with `@json`
```bass
$config = @yaml "sample.yaml"

for $color in $config.colors:
  .btn-{$color}
    color: $color
```

## Debugging with `echo`
Similar with `@debug` from SASS, `echo` outputs variable values and other expressions at compile-time.
```bass
$colors = [yellow, green, blue]
for $color in $colors:
  echo $color // yellow...
```
