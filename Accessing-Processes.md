Command#run, FiberFunction#run and ProcessFunction#run return an Run::AsProcess instance. And CommandGroup#run returns an Run::ProcessGroup instance. These instances are used for accessing running processes.

For example, if you want to test if a command is successfully terminated, use #success? method.

```crystal
process = Run::Command.new("try-something-command").run
if process.success?
  puts ":)"
else
  puts ":("
end
```

For more detail, see [API Documentation](http://mosop.me/run/Run.html).