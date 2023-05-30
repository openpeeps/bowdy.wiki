### Variable declaration (compile-time)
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

### Conditional statements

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

### Loops
```bass
$mainColors = [blue, black]
for $color in $mainColors:
  .btn-{$color}
    background-color: $color
    color: white
```

### Magic functions
todo

- `@import`
- `@extend`
- `@json`
- `@mixin`
- `@startsWith`
- `@endsWith`
- `@contains`