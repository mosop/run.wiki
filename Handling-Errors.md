## Abort

An abort is an unwanted or unexpected termination of commands suspended by several reasons.

In Crystal Run, all the running processes are separated and asynchronous. So, even if some command is aborted, others will be continued.

If you want to abort running processes when some command fails, set the `abort_on_error` attribute into contexts.

```crystal
cg = Run::CommandGroup.new do |g|
  g.command "wget", %w(http://essential.com), abort_on_error: true,
  g.command "wget", %w(http://optional.com)
end

cg.run
```

In this example, if `wget http://essentail.com` returns an error status, the following command will never run.

In parallel processing, some processes may have been already started before other commands fail. In that case, exit signals are sent to the existing processes. 

```crystal
cg = Run::CommandGroup.new do |g|
  g.command "wget", %w(http://essential.com), abort_on_error: true,
  g.command "wget", %w(http://optional.com)
end

cg.run parallel: true
```

In this example, a TERM signal is sent to the process of `wget http://optional.com`, if the process is started and continued, when `wget http://essential.com` fails.   


