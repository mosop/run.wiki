## command

A command name as a String. If multiple commands are defined, the nearest one is used.

## args

Arguments as an Array(String). If multiple values of args are defined, all the values are concatenated from one of the outside.

## env

Environment variables as a Hash(String, String). If multiple envs are defined, all the values are merged from one of the outside. 

## clear_env

A Bool that specifies whether the current environment variables are inherited by child processes that run  commands. If true, variables are not inherited. If multiple clear_env are defined, the nearest one is used. The default value is false. 