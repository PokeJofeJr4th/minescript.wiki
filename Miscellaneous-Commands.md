## Damage
```
damage @p 10
damage @p {
  amount: 10
  source: fire
  by: @r
}
```
This command turns into the [`/damage`](https://minecraft.fandom.com/wiki/Commands/damage) command. The second argument can either be a number or object. If it's a number, that number will be the amount of damage. The object properties are as follows:

* amount -- integer, amount of damage taken. Defaults to 1
* source *alias `damage_type`, `source`* -- string/identifier, type of the damage. Must be a valid input to the `/damage` command. Defaults to `entity-attack`.
* by *alias `attacker`, `from`* -- selector, cause of the damage. Defaults to `@s`.

## Teleport
```
tp @s (~ ~10 ~)
tp @s (^1 ^2 ^1)
tp @s (~, 255, ~)
```
Internally, the compiler expects an array of three coordinates. Since it ignores most whitespace, it cannot differentiate between `~255` and `~ 255`, so commas or semicolons are recommended in those cases.