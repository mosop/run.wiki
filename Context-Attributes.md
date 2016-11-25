## command

A command name as a String. If it is specified multiple times in nested contexts, the nearest one is used.

## args

Arguments as an Array(String). If it is specified multiple times in nested contexts, all the values are concatenated from outside.

## env

Environment variables as a Hash(String, String). If it is specified multiple times in nested contexts, all the values are merged from outside. 

## clear_env

A Bool that specifies whether to pass the current environment variables to runner processes. If true, the variables are not passed. If it is specified multiple times in nested contexts, the nearest one is used. The default value is false. 

## input, output, error

IOs passed to runner processes. The types are:

* `Run::Io::PIPE`: a new pipe
* an object of `IO::FileDescriptor`: an arbitrary file IO
* `true` or `Run::Io::PARENT`: the standard IO of the parent process of a running process (STDIN/STDOUT/STDERR)
* `false` or `Run::Io::NULL`: no IO (/dev/null)

If it is specified multiple times in nested contexts, the nearest one is used. The default value is true.

## shell

A Bool that specifies whether to run commands in the system's shell. If it is specified multiple times in nested contexts, the nearest one is used. The default value is true.

## chdir

A working directory's path as a String. If it is specified multiple times in nested contexts, all the paths are concatenated from outside. Relative paths are resolved.

## async

A Bool that specifies whether to run commands asynchronously. If it is specified multiple times in nested contexts, the nearest one is used. The default value is false.

Note: This attribute is only for command groups. Running a single command is always asynchronous.