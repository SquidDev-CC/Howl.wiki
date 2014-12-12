Arguments are parsed when the program launches in the following patterns:

 - `--key=value` Sets the options `key` to be `value`
 - `--key` Sets the option `key` to be true.
 - `-vt` Sets the options `v` and `t` to be true.

## Argument options
All options can be called like:
```lua
Options:Option("verbose")
  :Alias("v")
  :Default()
```
or
```lua
Options:Alias("verbose", "v")
Options:Default("verbose")
```

You can define the following values:

 - `:Default(defaultValue = true)` Sets the default value
 - `:Alias(alias)` Sets an alias, multiple aliases can be used
 - `:TakesValue(takesValue = true)` Sets if this option has a value passed to it (used in printing help messages)
 - `:Description(description)` Sets the description of the option (used in printing help messages)

## Getting values

 - `:Get(default)` Gets the option, if no value is passed, and no default value is set then it will return the value of `default`.
 - `:Ensure()` Errors if the value is not passed, returns the resulting value.