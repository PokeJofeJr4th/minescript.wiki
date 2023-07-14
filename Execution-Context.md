The execution context of a command refers to everything that influences the command's effect other than the command itself. This includes who the command is run `as`, the `@s` selector; the location the command is run, which affects things like `@p` and `~ ~ ~`; and the direction it is facing, which affects things like `^ ^ ^`.

## Anchored

```
anchored feet { ... }
anchored eyes { ... }
```

Changes the execution position to the current entity's eyes or feet.

## As and At

```
as @r {
  ...
}
at @p {
  ...
}
as @a at @s {
  ...
}
as at @a {
  ...
}
as_at @a {
  ...
}
```

These options simply compile to an execute command. The last two blocks are the same:

```mcfunction
execute as @r run ...
execute at @p run ...
execute as @a at @s run ...
execute as @a at @s run ...
execute as @a at @s run ...
```

Since commands are often meant to be run both `as` and `at` an entity, Minescript provides a convenient syntax to do so, ensuring no unexpected side effects.

## Facing

```
facing @p {
  ...
}
facing ~ ~ ~1 {
  ...
}
```

Changes the current rotation to look towards the entity or block selected.

## Positioned

```
positioned ~ ~ ~1 {
  ...
}
```

Changes the current position to the specified coordinates.

## Rotated

```
rotated @p { ... }
```

Changes the current rotation to match the direction the entity selected is looking.

```
rotated 0 0 { ... }
```

Changes the current rotation to the given yaw and pitch. This supports relative coordinates (`~ ~`).

## Summon

```
summon sheep {
  ...
}
```

This compiles to an execute command like the following:

```
execute summon sheep run ...
```

This execute option summons an entity at the current location and changes `@s` to the newly summoned entity.
