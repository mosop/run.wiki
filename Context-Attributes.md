## command

A command name as a String. If it is specified multiple times, the nearest one is used.

## args

Arguments as an Array(String). If it is specified multiple times, all the values are concatenated from one of the outside.

## env

Environment variables as a Hash(String, String). If it is specified multiple times, all the values are merged from one of the outside. 

## clear_env

A Bool that specifies whether to pass the current environment variables to runner processes. If true, the variables are not passed. If it is specified multiple times, the nearest one is used. The default value is false. 

## input

## output

## error

##

## chdir

A working directory's path as a String. If it is specified multiple times, all the paths are concatenated from one of the outside. Relative paths is converted to absolute ones.

## async