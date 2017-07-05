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

Then, look for the line that starts with "<optionName" (where "optionName" is the option that you want to change) and replace the value of the attribute "value".

For example, let's say that you want to set your output color to green.  
Use the command  
`config -open theme.xml`  

Then look for the line that begins with "<output_color".

When you find it, it should look like that:  
`<output_color value="#123456"/>

We want output_color to be green (#00ff00).

So, change what's after "value=", and it will look like that:  
`<output_color value="#00ff00">`

Then **save**, go back to t-ui and use the command `restart`.


# Options Index

## behavior.xml

|     **NAME**      |    **TYPE**    |    **DEFAULT**    |  
|--------------------------------------------------------|  
|double_tap_closes  |boolean         |true               |  
|--------------------------------------------------------|  


| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |