## Welcome to the minescript wiki!

Minescript is a language built to add features of typical programming into the Minecraft datapack system beyond what it is normally capable of as a Domain-Specific language. It allows for both raw functions and template macros for common use cases like consumables and custom crafting recipes.

### Quickstart Guide

Currently, the only way to run minescript is by compiling the rust source code using [cargo](https://doc.rust-lang.org/cargo/getting-started/installation.html). Navigate to the project's root in a terminal and run the following command:

```
cargo run -- <path> <namespace>
```

`path` is the relative path to your source file relative to the project root. `namespace` is the name of your project. The datapack will be placed in a folder with that name.

If you have a binary, you can use the following syntax instead:

```
minescript <path> <namespace>
```

In order to send the datapack to minecraft, Minescript needs to know where the `.minecraft` folder is on your system. For example, on Windows, this is `C:\Users\<your username>\AppData\Roaming\.minecraft`. To avoid entering this path every time you run minescript, you can create a `.env` file in the folder where you run `minescript`.

```py
DOTMINECRAFT="C:\\Users\\<your username>\\AppData\\Roaming\\.minecraft"
```

### Important Sections

- [Command Line Syntax](../command-line)
- [Simple Types](../simple-types)
- [Variables](../variables)
- [Arrays and Objects](../arrays-and-objects)
- [Macros](../macros)
