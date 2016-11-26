To run commands, create an instance of Run::Command or Run::CommandGroup and call its #run method.

Run::Command is for running a single command.

```crystal
Run::Command.new("echo", [":)"]).run # => prints ":)"
```

Run::CommandGroup is for running multiple commands.

```crystal
cg = Run::CommandGroup.new
[":)", ":P", ":X"].each do |face|
  cg.command "echo", [face]
end
cg.run # prints these faces 
```

## Parallel Processing

Child commands in a command group are run sequentially as default, To run them asynchronously, use the parallel context attribute.

```crystal
cg = Run::CommandGroup.new
cg.command "sleep", ["100"]
cg.command "echo", ["leave you, sleepy"]
cg.run parallel: true
```