## Abort

An abort is an unwanted or unexpected termination of commands suspended by several reasons.

In Crystal Run, all the running processes are separated and asynchronous. So, even if some command is aborted, others will be continued.

If you want to send exit signals to running processes when one of them is aborted, set the `abort_on_error` attribute into contexts.

```crystal
cg = Run::CommandGroup.new do |g|
  g.command "wget", %w(http://essential.com), abort_on_error: true,
  g.command "wget", %w(http://optional.com)
end

cg.run
```

In this example, if `wget http://essentail.com` returns an error status, the following command will never run.

```crystal
cg = Run::CommandGroup.new do |g|
  g.command "wget", %w(http://essential.com), abort_on_error: true,
  g.command "wget", %w(http://optional.com)
end

cg.run
```

a TERM signal is sent to the process of `wget http://optional.com`. 


