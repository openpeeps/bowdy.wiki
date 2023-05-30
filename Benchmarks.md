
## Boot time
Runs: once
```sass
.a
  font-style: bold

.b
  @extend .a
  font-size: 12px
```

Results
```
Benchmark 1: ./dart sass.snapshot test.sass:test.css --no-source-map --style=compressed
  Time (abs ≡):        193.6 ms               [User: 183.7 ms, System: 43.9 ms]
 
Benchmark 2: bro test.sass --minify
  Time (abs ≡):          1.5 ms               [User: 0.0 ms, System: 1.7 ms]
 
Benchmark 3: sassc test.sass test.css --style=compressed
  Time (abs ≡):          1.9 ms               [User: 1.9 ms, System: 0.0 ms]
 
Summary
  'bro test.sass --minify' ran
    1.32 times faster than 'sassc test.sass test.css --style=compressed'
  131.36 times faster than './dart sass.snapshot test.sass:test.css --no-source-map --style=compressed'
```