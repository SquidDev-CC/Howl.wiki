Howl comes with an argument parser, which allows you to define options for a task:

```lua
Tasks:Task "compile"(function()
  Options:Parameter("output") 
    :Shortcut("o")
    :Default("build.lua")

  -- Call Options:Options() to get the passed arguments
  local output = Options:Options().output 

  print("Compiling to " .. output)
end)
```

You can also define global options, in the main Howlfile, or define defaults for existing options:

```lua
Options:Get("verbose"):Default(true)
```

## Argument types

All Argument types support the `:Default(value)` method, to set a default value.
### Parameter

`Options:Parameter(name)` creates a parameter. This can take the form ``--key=value` or `-key value`.

 - `:Multi(multi)` Defines if the parameter can have a list of values instead.
 - `:Shortcut(shortcut)` Defines a shortcut for the value (`:Shortcut('k')` allows you to use `-k value` instead)

### Switch

`Options:Switch(name)` creates a switch. This takes the form `-name`. Using `-not-name` turns the value to false instead, if the default is true.

 - `:Shortcut(shortcut)`. Defines a shortcut for the value (`:Shortcut('k')` allows you to use `-k` instead). To turn a value off with a shortcut you can prefix `n` to it. (`-nk`).

### Argument

`Options:Argument(name)` creates an argument. This takes the form `value`.

 - `:Count(count)` define the number of times this value occurs, use `*` to have an infinite amount.