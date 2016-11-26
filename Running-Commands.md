To run commands, create an instance of Run::Command or Run::CommandGroup and call its #run method.

Run::Command is for running a single command.

```crystal
Run::Command.new("echo", [":)"]).run # => prints ":)"
```

Run::CommandGroup is for running multiple commands.

```crystal
cg = Run::CommandGroup.new
cg.command "sleep", ["5"]
cg.command "echo", ["X)"]
cg.run # sleeps 5 seconds and prints "X)" 
```

## Parallel Processing

To run multiple commands asynchronously, use the parallel context attribute.

```crystal
cg = Run::CommandGroup.new
cg.command "sleep", ["100"]
cg.command "echo", ["leave you, sleepy"]
cg.run parallel: true
```