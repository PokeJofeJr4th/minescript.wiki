Minecraft advancements are JSON objects. They generally follow this format:

```json
{
  "criteria": {
    "requirement": {
      "trigger": "minecraft:tick"
    }
  },
  "rewards": {
    "function": "my_datapack:my_function"
  }
}
```

Minescript allows you to create advancements and embed commands directly into the reward:

```
advancement my_advancement {
  criteria: {requirement: {trigger: "minecraft:tick"}},
  reward: tellraw @s "Hello There"
}
```

This creates a new function and puts the given commands into it. If you want to use an existing function, you can use the default syntax:

```
advancement my_advancement {
  criteria: ...
  rewards: {function: "<NAMESPACE>:my_function"}
}
```

You can also mix different reward types and use any criteria supported by minecraft. I recommend [Misode's generator](https://misode.github.io/advancement/) for getting the json data from advancements.

Finally, you can automatically revoke an advancement every time it's received.

```
advancement my_advancement {
  criteria: {requirement: {trigger: "minecraft:bred_animals"}},
  reward_each: tellraw @s "You just bred two animals!"
}
```

With this option, minescript automatically revokes the advancement whenever it's earned, so the code in `reward_each` runs every time the player breeds a pair of animals.
