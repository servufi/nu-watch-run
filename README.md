# watch_run

Wrapper for `watch`:
 - Watches glob matched files for Write events and runs the closure in the current directory
 - Optionally clears terminal before each run
 - Prints errors and continues watching

---

## Install

1. Add the following function to your `config.nu`:

```nu
#Example:
#  > watch_run '**/*.rs' { rustc test.rs; test.exe }
def watch_run [
  glob: string,
  cmd: closure,
  --clear # Clear the terminal before running the command
] {
  watch . --debounce-ms 1000 --glob=$glob { |op, path, new_path|
    if $op != "Write" { return }
    if $clear { clear }
    print $"🔁 ($op) - ($path)(char nl)"
    try { do $cmd } catch { |err| print $err.rendered }
  }
}
```

2. Reload with `source $nu.config-path` or restart shell
