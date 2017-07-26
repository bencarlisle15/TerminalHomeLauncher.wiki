## Format input

Values:
- input text: `%i`
- prefix: `%p` (check [input_prefix](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#uixml) and [input_root_prefix](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#uixml))
- time/date: `%t` (check [time_format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#behaviorxml))
- newline: `%n`

### Some examples

- `[%t] %p %i` [09.12.54] $ echo t-ui!
- `%t%n%p %i`  
09.12.54  
$ echo t-ui!

## Format output

Values:
- output text: `%o`
- time/date: `%t` (check [time_format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#behaviorxml))
- newline: `%n`

### Example

- `[%t] %o` [09.12.54] t-ui!

## Format session info

Values:
- username: `%u`
- device: `%d`
- path: `%p`

### Example

- `%u@%d:%p` andre@bullhead:~
- `%d --> %u : %p` bullhead --> andre : /storage/emulated/0/Downloads

## Format app launch

Values:
- activity name: `%a`
- package name: `%p`
- application name: `%n`
- time/date: `%t`
- newline: `%n`

### Example

- `--> %a` --> ohi.andre.consolelauncher.LauncherActivity
- `Launching: %n (%p)` Launching: T-UI (ohi.andre.consolelauncher)