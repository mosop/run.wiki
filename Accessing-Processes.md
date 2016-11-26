Command#run and CommandGroup#run return a instance of Run::Process or Run::ProcessGroup respectively. The instance is used for accessing running processes.

## Testing processes

If you want to wait for a command to exit, use the #wait method.

```crystal
process = Run::Command.new("wget", "http://heavy.com").run

# do other things

process.wait

# get the results from wget
```

If you want to test if a command is successfully terminated, use #success? method.

```crystal
process = Run::Command.new("try-somthing-command").run
if process.success?
  puts ":)"
else
  puts ":("
end
```

For more information about Run::Process and Run::ProcessGroup, see [API Documentation](http://mosop.me/run).