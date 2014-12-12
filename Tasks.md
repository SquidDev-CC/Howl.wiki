# Tasks
## Defining a task

The simplest way to define a task is through the `Tasks:Task` functions

```lua
Tasks:Task "compile"(function()
	print("Compiling now...")
end)
```

You can define dependencies:

```lua
Tasks:Task "test"({"compile"}, function()
	print("Running tests")
end)
```

You can also chains functions together:

```lua
Task:Task "test"(function()
	print("Running tests")
end)
	:Depends("compile")
	:Description("Compile and run tests")
```

You can also use the `Tasks:AddTask` function. This also supports chaining:

```lua
TaskRunner:AddTask("test", {"compile"}, function()
	print("running tests")
end):Description("Compile and run tests")
```

## Predefined tasks
Some tasks have predefined functions. These normally follow the pattern `Tasks::TypeName(name, options, taskDependencies)`

### Clean
Clean removes a directory/file from the filesystem. It is worth noting that the directory is global, so you must use `fs.combine`

```lua
Tasks:Clean("clean", fs.combine(CurrentDirectory, "build"))
```

### Combine
Combines a dependency tree into one file

```lua
local sources = Dependencies(CurrentDirectory)
sources:Main "Thing.lua"
	:Depends "Another"
sources:Main "Another.lua"
	:Name "Another"

Tasks:Combine("combine", sources, "build.lua", {"clean"})
```

You can read more on dependencies [here](Dependencies).

### Minify
There are multiple ways to minify files:

#### The minify all task:
This allows you to define a task that can minify any file based on a wildcard.
```lua
-- All these arguments are optional
-- We define a task called _minify that reads in anything called
-- *.lua and produces a *.min.lua file
Tasks:MinifyAll("_minify", "wild:*.lua", "wild:*.min.lua")

-- So now we can do
Tasks:AddTask "minify"
	:Requires(File "Result.min.lua")
	:Description("Produces a minified version of the code")
-- And it runs any task needed to create Result.min.lua and minifies it
```

#### The normal minify task
This is much more simple, but much less flexible:
```lua
Tasks:Minify("minify", "Result.lua", "Result.min.lua", {"combine"})
```
