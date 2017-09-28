t-ui supports `.ttf` and `.otf` font extension.
You can set a custom font renaming it to "font.extension":
<br><br>
`AwesomeFont.ttf` -> `font.ttf`
<br><br>
Then move it to the "t-ui" folder with the command
<br><br>
`config -apply pathToMyFont`
<br><br>
i.e. `config -apply Downloads/font.ttf`
<br><br><br>
If your font doesn't appear, check if the option `system_wallpaper` is true or false (it must be **false**).