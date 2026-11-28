# Kernlang Scripting Guide

**Kernlang** (`.kl`) is a lightweight line-oriented scripting language built into Testix OS (`libsys/include/kernlang.hpp` and `/bin/kernlang`).

## Supported Commands

| Command | Syntax | Description |
| :--- | :--- | :--- |
| `var` | `var <name> = <value>` | Defines or updates a string variable (up to 32 variables). |
| `print` | `print "text" $var` | Prints strings and expanded `$var` values followed by a newline. |
| `sleep` | `sleep <ms>` | Pauses execution for approximately `<ms>` milliseconds. |
| `clear` | `clear` | Clears the terminal screen. |
| `halt` | `halt` | Exits the script immediately. |
| `#` | `# comment` | Lines starting with `#` are ignored. |

## Example Script (`demo.kl`)

```text
# Sample Testix script
var os = Testix
var ver = v0.1
print "Running on " $os " " $ver
sleep 500
print "Done!"
```

Run it from the shell with either `kernlang demo.kl` or `run demo.kl`.
