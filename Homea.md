## Running Single Commands

```crystal
require "run"

cmd = Run::Command.new("echo", [":)"])
cmd.run # => ":)"
```

And you can run the command again and again.

```crystal
100.times do
  cmd.run
end
```