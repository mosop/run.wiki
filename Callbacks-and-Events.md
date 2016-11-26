You can set callbacks to command groups. A callback is a Proc object and called when the corresponding event is occurred.

```crystal
class WhatsWrong < Run::CommandGroup
  on_abort do |cg, pg|
    puts "what's wrong on #{pg.single_processes.first.context.command}"
  end
end

cg = CallingOnAbort.new
cg.command ":P"
cg.run.wait # prints "what's wrong on :P"
```

You must inherits Run::CommandGroup and use the inheriting class for setting callbacks because callbacks are set to the class-level variables.

## Events

### on_abort(&block : (CommandGroup, ProcessGroup) -> _)

Occurs when all single processes in the process group are killed or timed out on abort.

### on_process_abort(cg: CommandGroup, pg : Process): 

Occurs when a single process are killed or timed out on abort.