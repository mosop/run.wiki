Command#run and CommandGroup#run return an instance of Run::Process or Run::ProcessGroup respectively. The instance is used for accessing running processes.

For example, if you want to test if a command is successfully terminated, use #success? method.

```crystal
process = Run::Command.new("try-somthing-command").run
if process.success?
  puts ":)"
else
  puts ":("
end
```

For more detail, see [API Documentation](http://mosop.me/run).