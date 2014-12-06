Howl comes with an argument parser, which allows you to define options for a task:

```lua
Tasks:Task "compile"(function()
  Options:Parameter("output") -- A Parameter takes the form `--key=value` or `-key value`
    :Shortcut("o")
    :Default("build.lua")

  local output = Options:Options().output -- Call Options:Options() to get the passed arguments
end)
```

You can also define global options, in the main Howlfile, or define defaults for existing options:

```lua
Options:Get("verbose"):Default(true)
```