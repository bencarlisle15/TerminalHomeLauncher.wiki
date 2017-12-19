# Changing t-ui font

t-ui supports `.ttf` and `.otf` font extension.

## Setting a custom font:
1. Rename your font to `font.extension`  
i.e. `AwesomeFont.ttf` -> `font.ttf`
2. Move it into the "t-ui" folder  
so `config -apply Downloads/font.ttf`
3. Done!


If your font doesn't appear, check if the option `system_wallpaper` is true or false (it must be **false**).

## Font sites
- [fontspace.com](http://www.fontspace.com/category/android)
- [fontsquirrel.com](https://www.fontsquirrel.com/fonts/list/popular)

# Setting the font size

Since t-ui 6.4, you can change the font size setting one of the following values:  
- `ram_size`
- `battery_size`
- `device_size`
- `time_size`
- `storage_size`
- `network_size`
- `suggestions_size`
- `input_output_size`

So, the command is (for example):  
`config -set input_output_size 17`