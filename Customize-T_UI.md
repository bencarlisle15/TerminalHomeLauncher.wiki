t-ui customization files are located in the t-ui folder (more info [here](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/T_UI-folder)).

That folder contains many files that tell t-ui how to work and decorate itself.  

- behavior.xml -> many options that define the behavior of t-ui in many situations
- cmd.xml -> options for the behavior of some commands
- suggestions.xml -> color codes for text and background of suggestions
- theme.xml -> color codes of ui elements (input color, bg color, output, ...)
- toolbar.xml -> options for toolbar
- ui.xml -> enable/disable ui element, define some behaviors

## How

There are two ways:
- command
- file

**IMPORTANT:**
When you change a value you need to restart t-ui in order to get your value applied. Use the command
`restart`

### Command

Use the command  
`config -set`  
to change the value of a field.

For example, this:  
`config -set input_color #123456`  
will set input_color to #123456.

The bad aspect of this command is that there are some duplicated options (like "enabled"): same name, but refers to different files. "enabled" refers to notifications.xml and toolbar.xml.  
But this is very rare, and will happen only with "enabled".

### File

Use the command  
`config -open file.xml`  
but replace "file.xml" with one of suggestions.xml, behavior.xml, ui.xml, ...  
This will open the corresponding file.

Then, locate the option that you want to change and replace what's after the equal mark ("=") with your custom value.