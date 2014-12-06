A basic dependency tree looks like this:
```lua
local sources = Dependencies(CurrentDirectory)
sources:Main "Thing.lua"
	:Depends "Another"
sources:File "Another.lua"
	:Name "Another"
```

## Dependency functions:

 - *Main:* `sources:Main(path)` Defines a 'core' file, one which is executed at the end of the combined file
- *File:* `sources:Main(path)` Defines a 'extension' file, which is executed in a sandbox.
- *Export:* `sources:Export(shouldExport)` Set to true to use globals to store the files instead.
- *Combine:* `sources:Combine(outputFile)` Combine the dependencies into one file.

## Options
Each file can use several options:

 - *Depends:* `:Depends(path or alias)` This file depends on another file
 - *Name:* `:Name(name)` The variable this file should be assigned to, this automatically sets the `alias` to.
 - *Alias:* `:Alias(name)` A name that can be used to refer to this file, cannot be used in conjunction with `Name`
 - *Export:* `:Export(shouldExport)` Slightly broken, used to define if the file should be exported from the resulting file or not.