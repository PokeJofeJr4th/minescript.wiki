One of the most important ergonomic advantages Minescript has over Minecraft commands is its ability to create and use scoreboard variables. Each variable assignment is represented by an [operation](https://github.com/PokeJofeJr4th/minescript/wiki/operations). The left side of the operation is a variable name, described below, and the right side can be a variable name or an integer.

### Variable Names
- `identifier` references the `dummy` objective of an imaginary player called `%identifier`
- `identifier:objective` references the specified objective of the specified imaginary player
- `@s` references the `dummy` objective of the targeted entity
- `@s:objective` references the specified objective of the targeted entity
- `@p::lvl` or `@p::level` reference the experience level of the targeted player
- `@p::xp` or `@p::experience` reference the experience points of the targeted player

When using selectors, be aware that Minecraft requires these selectors to only match one entity.

### Allowed Operations
- `=` -- assign
- `+=` -- add and assign
- `-=` -- subtract and assign
- `*=` -- multiply and assign
- `/=` -- divide and assign
- `%=` -- modulo and assign
- `><` -- swap values. This is the only operation that affects the value on the right side of an operation
- `<` -- choose the lesser value
- `>` -- choose the greater value

### Shortcuts
Some operations don't require a syntax element on the right side.
- `++` -- add one (increment)
- `--` -- subtract one (decrement)

### Experience
Because experience has a low level of support from Minecraft commands, its uses in Minescript are similarly limited. On the right side, it acts just like a variable except it isn't affected by `><`. On the left side, the only operations that can be applied to it are `+`, `-`, `++`, `--`, and `=`.

### Floats
Minecraft doesn't normally allow floating-point operations on the scoreboard, but Minescript has a workaround. If you multiply or divide by a decimal number, the compiler will find a fraction close to that decimal and perform a multiplication followed by a division to lead to as close an answer as possible.
```
x *= 1.618
```
```mcfunction
scoreboard players set % dummy 13
scoreboard players operation %x dummy *= % dummy
scoreboard players set % dummy 8
scoreboard players operation %x dummy /= % dummy
```
This effectively multiplies the value of x by 1.625. The compiler would actually use a maximum denominator of 100, so the optimal fraction would be 144/89, which is 1.61797. Note that you still cannot perform the other operations with floats.

### Under the Hood
Minescript figures out how to represent what you want to do in Minecraft commands so you don't have to think about such unnecessary details. Consider the following minescript:
```
x = 1
y = x
x += 1
x += y
```
Despite how similar they look, some of these statements compile to quite different Minecraft commands:
```mcfunction
scoreboard players set %x dummy 1
scoreboard players operation %y dummy = %x dummy
scoreboard players add %x dummy 1
scoreboard players operation %x dummy += %y dummy
```
It can also compile some specific examples:
```
x %= 2
```
to multiple commands:
```mcfunction
scoreboard players set % dummy 2
scoreboard players operation %x dummy %= % dummy
```