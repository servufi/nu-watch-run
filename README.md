# watch_run

Simple helper for watching file changes and running a command automatically in Nushell.

---

## Install

1. Add the following function to your `config.nu`
2. Reload with `source $nu.config-path`

```nu
# Usage:
#   watch_run --glob <pattern> --cmd <command>
#
# Example (Rust):
#   watch_run --glob '**/*.rs' --cmd 'rustc test.rs && test.exe'
#
# Notes:
#   - Only triggers on Write events.
#   - Recursively watches from the current directory down.
def watch_run [
  --glob: string
  --cmd: string
] {
  let is_windows = (sys host | get name | str starts-with "Windows")
  watch . -d 1000 --glob=$glob { |op, path|
    if $op != "Write" { return }
    print $"🔁 ($op) - ($path)(char nl)"
    do -i {
      if $is_windows { ^cmd /c $cmd } else { ^sh -c $cmd }
    }
  }
}
```
