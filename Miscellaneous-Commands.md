## Teleport
```
tp @s (~ ~10 ~)
tp @s (^1 ^2 ^1)
tp @s (~, 255, ~)
```
Internally, the compiler expects an array of three coordinates. Since it ignores most whitespace, it cannot differentiate between `~255` and `~ 255`, so commas or semicolons are recommended in those cases.