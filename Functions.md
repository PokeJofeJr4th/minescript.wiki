Defining a function in Minescript is very simple:

```
function my_function {
	...
}
```

You can also use folders:

```
function "give/something_unique" {
	...
}
```

These functions compile to a simple `.mcfunction` file. You can call your function later with the `@function` [annotation](annotations).

```
@function my_function
@function "give/something_unique"
```

### Special Functions

If you name your function `__tick__` or `__load__`, Minescript will run it on each tick or whenever your datapack is loaded or reloaded in-game, respectively. Any folder or function with double-underscores is reserved for use by Minescript. Naming any of your objects with double underscores may result in undefined behavior.

## Asynchronous Functions

Minescript has a low level of support for async functions, but they can still be useful. You can write code as normal, or include the special `delay` annotation. This annotation only works inside async functions and delays the rest of the function's execution by the specified number of ticks. Currently, you can only use it in the top level. Here's an example:

```
async rainstorm {
	@raw "weather rain"
	@delay 24000
	@raw "weather clear"
}
```

This will compile to the following two files:

`rainstorm.mcfunction`

```mcfunction
weather rain
schedule function __internal__/async_12345 24000 append
```

`__internal__/async_12345.mcfunction`

```mcfunction
weather clear
```

> #### Important Note
>
> Because of how the `/schedule` command works, asynchronous functions lose all [Execution Context](Execution-Context) after every `@delay`. You can use tags and scores to try to preserve your desired functionality.

### Nested Async Functions

When using async functions, it's important to note that nested async functions will essentially work in parallel. For example, you might expect the following set:

```
async outer {
	@raw "say 1"
	@function inner
	@delay 20
	@raw "say 4"
}

async inner {
	@raw "say 2"
	@delay 30
	@raw "say 3"
}
```

to say `1 2 3 4`, but it actually says `1 2 4 3`. This is because `outer` doesn't wait for `inner` to finish executing, so it schedules `4` at the same time `inner` schedules `3`. Since the delay on `4` is lower, it happens first.
