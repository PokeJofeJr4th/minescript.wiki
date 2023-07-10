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

- amount -- integer, amount of damage taken. Defaults to 1
- source _alias `damage_type`, `source`_ -- string/identifier, type of the damage. Must be a valid input to the `/damage` command. Defaults to `entity-attack`.
- by _alias `attacker`, `from`_ -- selector, cause of the damage. Defaults to `@s`.

## Teleport

```
tp @s (~ ~10 ~)
teleport @s (^1 ^2 ^1)
tp @s (~, 255, ~)
```

Internally, the compiler expects an array of three coordinates. Since it ignores most whitespace, it cannot differentiate between `~255` and `~ 255`, so commas or semicolons are recommended in those cases.

You can also use a selector as the second argument:

```
tp @s @p
```

## Tellraw

```
tellraw @a [...]
```

The tellraw command allows text to be sent to any player as if it were a chat message. The second argument is either an array of components or a single non-array component. Each component becomes a segment of text displayed to the player. The components are described below.

### Plain Text

```
tellraw @a ["hello world"]
```

A string displays plain text to the player.

### Variable

```
tellraw @a [x, y:count]
```

An identifier displays the value of a variable by the same name. A colon can be used to select both the imaginary player name and objective name.

### Selector

```
tellraw @a [@p, @p:score]
```

A selector displays the name of the entity. If a colon is used instead after the selector, it displays their scoreboard objective.

### Rich Text

```
tellraw @a [["hello world", bold, italic, color:"red"]]
```

Displays text with the provided modifiers. Only one top-level object should be in the list. This could be any component. The following simple identifier modifiers are allowed:

- `bold`
- `italic`
- `underlined` (alias `underline`)
- `strikethrough`
- `obfuscated` (alias `obfuscate`)

#### Color

This changes the text color. It can either be a string in the form `#ffffff` or one of the sixteen [chat colors](https://minecraft.fandom.com/wiki/Raw_JSON_text_format#Java_Edition).

#### Font

This changes the text font. The only values Minecraft responds to are `default`, [`alt`](https://minecraft.fandom.com/wiki/Enchanting_Table#Standard_Galactic_Alphabet), and [`illageralt`](https://minecraft.fandom.com/wiki/Illager#Rune)
