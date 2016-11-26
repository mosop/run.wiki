To run commands, create an instance of Run::Command or Run::CommandGroup, and call its #run method.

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

## Waiting

All commands are asynchronously running in forked processes.

Command#run and CommandGroup#run return a instance of Run::Process or Run::ProcessGroup respectively. The instance is used for accessing running processes.

If you want to wait for a command to exit, use the instance's #wait method.

```crystal
process = Run::Command.new("wget", "http://heavy.com").run

# do other things

process.wait

# get the results from wget
```

If you want to test if a command is successfully terminated, use the instance's #success? method.

```crystal
process = Run::Command.new("try-somthing-command").run
if process.success?
  puts ":)"
else
  puts ":("
end
```

For more information about Run::Process and Run::ProcessGroup, see [API Documentation](https://mosop.gihub.io/run).