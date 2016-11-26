To run commands, create an instance of Run::Command or Run::CommandGroup, and call its #run method.

Run::Command is for running a single command and Run::CommandGroup is for running multiple commands.

```crystal
Run::Command.new("echo", [":)"]).run # => prints ":)"
```

```crystal
cg = Run::CommandGroup.new
cg.command "sleep", ["5"]
cg.command "echo", ["X("]
cg.run # sleeps 5 seconds and prints "X(" 
```

## Waiting

