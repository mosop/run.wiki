You can set callbacks to command groups. A callback is a Proc object and called when the corresponding event is occurred.

```crystal
class WhatsWrong < Run::CommandGroup
  on_abort do |cg, pg|
    puts "what's wrong, #{pg.first.context.command}!!"
  end

  on_abort_process do |cg, p|
    puts "what's wrong, #{p.context.command}!"
  end
end

cg = WhatsWrong.new
cg.command ":P", abort_on_error: true
cg.run.wait
```

This prints:

```
--: :P: command not found
what's wrong, :P!
what's wrong, :P!!
```

You must inherits Run::CommandGroup and use the inheriting class for setting callbacks because callbacks are set to the class variables.

## Events

### on_abort(&block : (Run::CommandGroup, Run::ProcessGroup) -> _)

Occurs when all single processes in the process group are killed or timed out on abort.

### on_process_abort(&block : (Run::CommandGroup, Run::Process) -> _)

Occurs when a single process are killed or timed out on abort.