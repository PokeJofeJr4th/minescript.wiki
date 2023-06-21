## Operations

Operations consist of three parts: the left side, operation, and right side. The left side and operation are limited, but the right side can be any syntax element.

### Left Side

The left side has four possible states:

* Identifier -- `x`
* Identifier with Colon -- `x:score`
* Selector -- `@s`
* Selector with Colon -- `@s:score`
* Selector with Double Colon -- `@s::level`

Most applications of operations only permit the identifier case. The main application for the other cases is [variables](https://github.com/PokeJofeJr4th/minescript/wiki/variables).

### Operation

The following list contains the characters used to invoke operations and the cases in which they are used.

* `:` -- [key-value pair](https://github.com/PokeJofeJr4th/minescript/wiki/arrays-and-objects)
* `::` -- [experience](https://github.com/PokeJofeJr4th/minescript/wiki/variables)
* `.` -- unused
* `=` -- [equality check](https://github.com/PokeJofeJr4th/minescript/wiki/control-flow), [value assignment](https://github.com/PokeJofeJr4th/minescript/wiki/variables)
* `<` -- less than
* `<=` -- less than or equal
* `>` -- greater than
* `>=` -- greater than or equal
* `!=` -- not equal
* `+=` -- [add and assign](https://github.com/PokeJofeJr4th/minescript/wiki/variables)
* `-=` -- subtract and assign
* `*=` -- multiply and assign
* `/=` -- divide and assign
* `%=` -- modulo and assign
* `><` -- swap values
* `in` -- [check in range](https://github.com/PokeJofeJr4th/minescript/wiki/control-flow)