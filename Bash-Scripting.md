# Bash Scripting

Cycle through reverse-i-search in Bash by repeatedly hitting `Ctrl` + `R`.

## Explain Commands

https://explainshell.com/

## Cheat Sheet

https://devhints.io/bash

## How to conditionally do something if a command succeeded or failed

* `&&`: Run if preceding command exited with 0
* `;`: Run unconditionally
* `||`: Run if preceding command exited with a non-zero exit status.
* `&`: Run both commands in paralell, the first in background and second in foreground.

```bash
command || { echo "command failed"; exit 1; }
```

```bash
if command ; then
    echo "Command succeeded"
else
    echo "Command failed"
fi
```

## Bash variable scope

Processes put together with a pipe are executed in subshells (and therefore have their own environment). Whatever happens within the subshell does not affect anything outside of the pipe.

Might be rewritten to:

```bash
while ... do ... done <<< "$OUTPUT"
```

https://stackoverflow.com/a/124349

## Append to list/array 

```bash
$ arr=(1 2 3)
$ arr+=(4)
$ echo ${arr[@]}
1 2 3 4
```

Since Bash uses sparse arrays, you shouldn't use the element count `${#arr}` as an index. You can however, get an array of indices like this:

```
$ indices=(${!arr[@]})
```

https://stackoverflow.com/a/2013449