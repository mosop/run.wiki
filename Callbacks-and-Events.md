You can set callbacks to command groups. A callback is a Proc object and called when the corresponding event is occurred.

```crystal
class WhatsWrong < Run::CommandGroup
  after_success do |cg, p|
    puts "good, #{p.context.self_name}."
  end

  after_group_success do |cg, pg|
    puts "good, #{pg.context.self_name}."
  end

  after_error do |cg, p|
    puts "what's wrong, #{p.context.self_name}!"
  end

  after_group_error do |cg, pg|
    puts "what's wrong, #{pg.context.self_name}!"
  end

  after_abort do |cg, p|
    puts "poor, #{p.context.self_name}..."
  end

  after_group_abort do |cg, pg|
    puts "poor, #{pg.context.self_name}..."
  end
end

cg = WhatsWrong.new :"home", parallel: true, abort_timeout: 10 do |g|
  g.group(WhatsWrong.new(:kitchen)) do |g|
    g.command :sister, "echo", [":)"]
    g.command :mom, "/bin/bash", ["-c", "echo 'darling!!'; exit 1"], abort_on_error: true
  end
  g.group(WhatsWrong.new(:"living room")) do |g|
    g.command :dad, "/bin/bash", ["-c", "trap 'exit 1' TERM ; while : ; do : ; done"]
  end
end
cg.run.wait
```

```
:)
good, sister.
darling!!
what's wrong, mom!
poor, kitchen...
what's wrong, dad!
what's wrong, living room!
poor, dad...
poor, living room...
poor, home...
what's wrong, kitchen!
what's wrong, home!
```

You must inherit Run::CommandGroup and use the inheriting class for setting callbacks because callbacks are set to the class variables.

## Events

### on_abort(&block : (Run::CommandGroup, Run::ProcessGroup) -> _)

Occurs when all the descendant processes in a process group are killed or timed out on abort.

### on_process_abort(&block : (Run::CommandGroup, Run::Process) -> _)

Occurs when a single process are killed or timed out on abort.