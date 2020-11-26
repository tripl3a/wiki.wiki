# Bash Scripting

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

