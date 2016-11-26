You can set callbacks to command groups. A callback is a Proc object and called when the corresponding event is occurred.

```crystal
class WhatsWrong < Run::CommandGroup
  on_abort do |cg, pg|
    puts "what's wrong on #{pg.first.context.command}!!"
  end

  on_process_abort do |cg, p|
    puts "what's wrong on #{p.command}!"
  end
end

cg = CallingOnAbort.new
cg.command ":P"
cg.run.wait
```

This prints:

```
what's wrong on :P!
what's wrong on :P!!
```

You must inherits Run::CommandGroup and use the inheriting class for setting callbacks because callbacks are set to the class variables.

## Events

### on_abort(&block : (Run::CommandGroup, Run::ProcessGroup) -> _)

Occurs when all single processes in the process group are killed or timed out on abort.

### on_process_abort(&block : (Run::CommandGroup, Run::Process) -> _)

Occurs when a single process are killed or timed out on abort.