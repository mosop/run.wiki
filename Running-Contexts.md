A *running context* is a main concept in the library. The context has several attributes, command names, arguments, working directories..., etc.

Running contexts can be nested. For exmample, you can specify a base directory and relative directories to the base directory.

```crystal
cmd = Command.new(chdir: "/path/to/base")
cmd.run(chdir: "relative").wait
cmd.run(chdir: "../parent_directory").wait
cmd.run(chdir: "/path/to/another_absolute").wait
```

