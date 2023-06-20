## Welcome to the minescript wiki!

Minescript is a language built to add features of typical programming into the Minecraft datapack system beyond what it is normally capable of as a Domain-Specific language. It allows for both raw functions and template macros for common use cases like consumables and custom crafting recipes.

### Quickstart Guide

Currently, the only way to run minescript is by compiling the rust source code using [cargo](https://crates.io/). Navigate to the project's root in a terminal and run the following command:
```
cargo run -- <path> <namespace>
```
`path` is the relative path to your source file relative to the project root. `namespace` is the name of your project. The datapack will be placed in a folder with that name.

If you have a binary, you can use the following syntax instead:
```
minescript <path> <namespace>
```

### Important Sections
* [Simple Types](https://github.com/PokeJofeJr4th/minescript/wiki/simple-types)
* [Variables](https://github.com/PokeJofeJr4th/minescript/wiki/variables)
* [Arrays and Objects](https://github.com/PokeJofeJr4th/minescript/wiki/arrays-and-objects)
* [Macros](https://github.com/PokeJofeJr4th/minescript/wiki/macros)