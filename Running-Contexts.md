The *running context* is a main concept in the library. A running context has several attributes, command names, arguments, working directories..., etc.

Running contexts can be nested. For exmample, you can specify a base directory and relative directories to the base directory.

```crystal
cmd = Command.new(chdir: "/path/to/base")
cmd.run "pwd", chdir: "relative" # => prints "/path/to/base/relative"
cmd.run "pwd", chdir: "../sibling" # => prints "/path/to/sibling"
cmd.run "pwd", chdir: "/path/to/absolute" # => prints "/path/to/absolute"
```

