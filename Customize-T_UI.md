t-ui customization files are located in the t-ui folder (more info [here](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/T_UI-folder)).

That folder contains many files that tell t-ui how to work and decorate itself.  

- behavior.xml -> many options that define the behavior of t-ui in many situations
- cmd.xml -> options for the behavior of some commands
- suggestions.xml -> color codes for text and background of suggestions
- theme.xml -> color codes of ui elements (input color, bg color, output, ...)
- toolbar.xml -> options for toolbar
- ui.xml -> enable/disable ui element, define some behaviors

# How

There are two ways:
- command
- file

**IMPORTANT:**
When you change a value you need to restart t-ui in order to get your value applied. Use the command
`restart`

## Command

Use the command  
`config -set`  
to change the value of a field.

For example, this:  
`config -set input_color #123456`  
will set input_color to #123456.

Then use the command `restart` in order to apply your changes.

## File

Use the command  
`config -open file.xml`  
but replace "file.xml" with one of suggestions.xml, behavior.xml, ui.xml, ...  
This will open the corresponding file.

Then, look for the line that starts with `<optionName` (where "optionName" is the option that you want to change) and replace the value of the attribute "value".

For example, let's say that you want to set your output color to green.  
Use the command  
`config -open theme.xml`  

Then look for the line that begins with `<output_color`.

When you find it, it should look like that:  
`<output_color value="#123456"/>`

We want output_color to be green (#00ff00).

So, change what's after "value=", and it will look like that:  
`<output_color value="#00ff00">`

Then **save**, go back to t-ui and use the command `restart`.


# Options Index
<br>

## behavior.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
double_tap_closes | boolean | true | If true, t-ui will lock the screen on double tap
double_tap_cmd | String | "" | The command that will run when you touch two times the screen quickly
random_play | boolean | true | If true, music player will play your tracks in random order
songs_folder | String | "" | The folder that contains your music files
songs_from_mediastore | boolean | true | If true, t-ui will get tracks from the system Mediastore 
tui_notification | boolean | false | If true, there will always be a notification in your status bar, telling you that t-ui is running
auto_show_keyboard | boolean | true | If true, your keyboard will be shown everytime you go back to t-ui
donation_message | boolean | true | If true, t-ui will remind you that you can offer me a coffee with a small donation 
show_alias_content | boolean | true | If true, when you use an alias you'll also be able to know what command has been executed
show_launch_history | boolean | true | If false, t-ui won't show the apps that you launch
show_alias_suggestions | boolean | true | If true, t-ui will suggest aliases

<br>

## cmd.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
default_search | Param | "-gg" | The param that will be used if you type `search apples` instead of `search -param apples` 

<br>

## suggestions.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
enabled | boolean | true | If false, suggestions won't be shown
transparent | boolean | false | If true, background will be transparent
default_text_color | color | #000000 (black) | The default text color
default_bg_color | color | #ffffff (white) | The default background color
apps_text_color | color | "" (null) | Apps suggestions text color
apps_bg_color | color | #00897B (teal) | Apps suggestions background color
alias_text_color | color | "" (null) | Aliases suggestions text color
alias_bg_color | color | #FF5722 (orange) | Aliases suggestions background color
cmd_text_color | color | "" (null) | Commands suggestions text color
cmd_bg_color | color | #76FF03 (green) | Commands suggestions background color
song_text_color | color | "" (null) | Songs suggestions text color
song_bg_color | color | #EEFF41 (yellow) | Songs suggestions background color
contact_text_color | color | "" (null) | Contacts suggestions text color
contact_bg_color | color | #64FFDA (light blue) | Contacts suggestions background color
file_text_color | color | "" (null) | Files suggestions text color
file_bg_color | color | #03A9F4 (blue) | Files suggestions background color