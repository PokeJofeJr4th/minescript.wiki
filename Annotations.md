annotations are a very important feature of Minescript, as they interface with the templates that are used to reduce boilerplate. A annotation is invoked with an `@` sign and its name, and takes one syntax element, often an [object](arrays-and-objects). Each annotation does something different, described below.

## Function

```
@function "give/my_custom_item"
```

This annotation compiles down to a function call with your project's namespace inserted. The example above would compile to the following command:

```mcfunction
function my_datapack:give/my_custom_item
```

## Raw

```
@raw "kill @r"

@raw ["function <NAMESPACE>:give/my_custom_item"; "give @s diamond 64"]
```

This annotation allows you to do anything that's not covered by the rest of the Minescript system. The only way the compiler changes the commands you place into the string or list is by replacing any occurrences of `<NAMESPACE>` with the namespace of your datapack.

## Random

```
@random flower_type in 10..20
@rand x in 1
```

This annotation sets the value of the variable name, `flower_type` and `x` in these examples, to a random value in the range. If given a number instead, it will use a lower range bound of 0.

You can also use this annotation on the right side of a score operation

```
@s:score += @rand 1..10
```

> ##### Under the Hood
>
> This annotation uses Minecraft's loot table system. It creates a table that can give any value in the range, then spawns that loot deep under the world and stores the result in a variable.

## Item

```
@item {
    base: bread,
    name: "My Custom Item"
}
```

The item annotation uses a object with many optional properties. The only two required fields are the base, which is the Minecraft item underlying the custom item, and the name. This version of the item annotation only generates a give function, but the optional properties make it more powerful.

### Nbt

This option adds nbt data to the item when it is given and checked for. This can include customModelData or other tags.

### On_consume

This option adds an effect that happens when the item is consumed. If the corresponding value is a string, it runs that function when it's consumed. If the value compiles to a list of commands, it runs those commands when the item is consumed. This option only applies to items that trigger the [consume_item](https://minecraft.fandom.com/wiki/Advancement/JSON_format#minecraft:consume_item) advancement trigger.

> #### Under the Hood
>
> This option, as well as `while_using` below, creates an advancement that is triggered by the relevant player action. The reward for the advancement is a function that contains the provided code as well as a command to revoke the trigger advancement.

### On_use

This option adds an effect that happens when the item is used. This follows the same rules as `on_consume` but applies to items that trigger a `minecraft:used` [scoreboard objective](https://minecraft.fandom.com/wiki/Statistics#Statistic_types_and_names) when they're used.

> #### Under the Hood
>
> This option creates a scoreboard objective that increments by 1 every time a player uses the base item and tags all players that are holding the custom item. Every tick, the game runs the provided code for any player who is holding the custom item and has used the base item, then resets both the score and tag.

### While_using

This option adds an effect that is continuously run while the item is being used. This follows the same rules as `on_consume` but applies to items that trigger the [using_item](https://minecraft.fandom.com/wiki/Advancement/JSON_format#minecraft:using_item) advancement trigger.

### Recipe

```
recipe: {
    pattern: [
       "ooo"
       " l "
       " l "
    ],
    key: {
        l: stick,
        o: string
    }
}
```

This option creates a crafting recipe for the custom item. In the crafting table, it looks like it results in a recipe book, but the datapack replaces the item as soon as it's crafted. The syntax above supports shaped recipes, but you can also include other types:

```
recipe: @shaped {
  pattern: [...],
  key: {...}
}

recipe: @shapeless [
  cookie, lapis_lazuli, [melon_seeds, pumpkin_seeds]
]

recipe: @stonecutter pumpkin

recipe: @smithing [chorus_fruit, diamond]
```

> #### Under the Hood
>
> This option creates three files. First, the recipe contains the pattern and key, and states that the result is a recipe book. Next, an advancement is created that triggers when the recipe unlocks and gives a function as a reward. Finally, the function revokes both the recipe and advancement and replaces the recipe book with the actual item.

## Raycast

```
@raycast {
  max: 200
  step: 0.2
  each: @raw "particle smoke"
  hit: { ... }
}
```

This annotation runs the `hit` commands at the location where the current player's line of sight intersects with any non-air block. Internally, it uses a Marker entity.

### Max

The maximum amount of steps the Marker will take. If the marker doesn't encounter a solid block before this many steps, it will run the `hit` function as if it hit an invisible sphere.

### Step

_alias:_ amount

The size of each step the Marker takes. If this is larger, the ray will reach further with fewer commands but will clip through more corners.

### Each

Optional command to run at each step. The example above creates a line of smoke particles.

### Hit

_alias:_ callback

The command(s) to run when the ray hits something. These commmands will be executed `at` the point of contact and `as` the Marker.

## Sound

_alias:_ `playsound`

This annotation expands into a `/playsound` command. The following is a minimal implementation:

```
@sound {
  sound: "entity.pig.ambient"
}
```

The following implementation contains all of the default values:

```
@sound {
  pos: (~ ~ ~),
  source: master,
  target: @e,
  volume: 1,
  pitch: 1,
  min_volume: 0,
}
```

Just like in the game, `volume`, `pitch`, and `min_volume` (_alias `minvolume`_) support floats as well.

## Effect

The effect annotation simply compiles down to a single command. The annotation object format allows for optional values.

```
@effect {
     effect: strength
}
```

### Selector

_default:_ `@s`

The selector determines which entity(ies) the effect is given to.

### Duration

_default:_ `infinite`

The duration of the effect in seconds. It also allows an identifier or string for the `infinite` case.

### Level

_default:_ `1`

The level of the effect.

### Short Form

```
@effect strength
```

The effect object can also be omitted. If invoked in this form, the argument is treated as a potion name and the rest of the default values are used.
