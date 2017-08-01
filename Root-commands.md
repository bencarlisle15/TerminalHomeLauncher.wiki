This is a small collection of useful **root** commands. "**root**" means that you can't use them if your phone is not rooted, so don't try one if you don't know what I'm speaking about.

These commands are very comfortable if used with as [Aliases](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Alias).

<br>

## Wifi

`su -c svc "wifi enable/disable"`

## Mobile data

`su -c svc "data enable/disable"`

### Enable airplane mode

`su -c "settings put global airplane_mode_on 1 && su -c am broadcast -a android.intent.action.AIRPLANE_MODE"`

### Disable airplane mode

`su -c "settings put global airplane_mode_on 0 && su -c am broadcast -a android.intent.action.AIRPLANE_MODE"`

## Reset battery stats

`su -c "dumpsys batterystats --reset"`

## Pull down status bar

`su -c "service call statusbar 1"`

## Clear notifications

`su -c "service call notification 1"`

## Media Player - Next

`su -c "input keyevent KEYCODE_MEDIA_NEXT"`

## Media Player - Previous

`su -c "input keyevent KEYCODE_MEDIA_PREVIOUS"`

## Media Player - Stop

`su -c "input keyevent KEYCODE_MEDIA_STOP"`

## Media Player - Pause

`su -c "input keyevent KEYCODE_MEDIA_PREVIOUS"`

## Trigger tasker task

`su -c "am broadcast -a net.dinglisch.android.tasker.ACTION_TASK --es task_name 'Task name'"`  
(I'm using two type of quotes here: single to delimit the task name, double to delimit the entire command)