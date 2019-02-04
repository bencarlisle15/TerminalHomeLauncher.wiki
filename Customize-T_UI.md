t-ui customization files are located in the t-ui folder (check [T_UI Folder](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/T_UI-Folder) to get further information).

That folder contains many files that tell t-ui how to work and decorate itself.  

- [**behavior.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#behaviorxml)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-> define the behavior of t-ui in many situations
- [**cmd.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#cmdxml)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-> behavior of some commands
- [**suggestions.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#suggestionsxml) -> color of text and background of suggestions
- [**theme.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#themexml)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-> color of ui elements (input, bg, output, ...)
- [**toolbar.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#toolbarxml)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-> options for toolbar
- [**ui.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#uixml)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-> enable/disable ui elements, define some behaviors
- [**notifications.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#notificationsxml)
- [**apps.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#appsxml)
- [**rss.xml**](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Customize-T_UI#rssxml)

**Note that colors are defined in the configuration files in hexadecimal format. Refer to [Defining Colors](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) if you are not familiar with this format.**

# How to

There are two ways:
- using the t-ui command-line
- editing the file

**IMPORTANT:**
When you change a value you need to restart t-ui in order to get your value applied. To do so use the command
`restart`.

## Command-line approach

Use the command  
`config -set optionName value`  
The autocompletion will give you a list of available options to change.

For example, this:  
`config -set input_color #123456`  
will set input_color to #123456.

Don’t forget to use the command `restart` in order to apply your changes.

## File approach

Use the command  
`config -open file.xml`  
The autocompletion will give you a list of available files to open.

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

<br><br>

# Options Index



## apps.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
default_app_n1 | app | most<br>_used | The first default-suggested app
default_app_n2 | app | most<br>_used | The second default-suggested app
default_app_n3 | app | com.andro<br>id.vending | The third default-suggested app
default_app_n4 | app | nu<br>ll | The fourth default-suggested app
default_app_n5 | app | nu<br>ll | The fifth default-suggested app
app_groups_sorting | int | <br>2 | 0 = time up->down; 1 = time down->up; 2 = alphabetical up->down; 3 = alphabetical down->up; 4 = most used up->down; 5 = most used down->up

<br>

## behavior.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
double_tap_lock | boolean | tr<br>ue | If true, t-ui will lock the screen on double tap
double_tap_cmd | text | <br> | The command that will run when you touch two times the screen quickly
random_play | boolean | tr<br>ue | If true, music player will play your tracks in random order
songs_folder | text | <br> | The folder that contains your music files
songs_from_mediastore | boolean | tr<br>ue | If true, t-ui will get tracks from the system mediastore
tui_notification | boolean | fa<br>lse | If true, there will always be a notification in your status bar, telling you that t-ui is running
auto_show_keyboard | boolean | tr<br>ue | If true, your keyboard will be shown everytime you go back to t-ui
auto_scroll | boolean | tr<br>ue | If true, the terminal will be automatically scrolled down when the keyboard is open
show_hints | boolean | tr<br>ue | If true, t-ui will tell you some useful hints sometime
show_alias_content | boolean | fa<br>lse | If true, when you use an alias you'll also be able to know what command has been executed
show_launch_history | boolean | tr<br>ue | If false, t-ui won't show the apps that you launch
clear_after_cmds | int | -<br>1 | Auto-clear after n commands (if -1, this feature will be disabled)
clear_after_seconds | int | -<br>1 | Auto-clear after n seconds (if -1, this feature will be disabled)
max_lines | int | -<br>1 | Set maximum number of lines that will be shown in the terminal (if -1, this feature is be disabled)
time_format | [Time Format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#time) | d MMM yyyy HH:mm:ss@HH:mm:ss | Define the time format (see also Time Format)
time_format_separator | text | <br>@ | This is the separator between your different time formats
battery_medium | int | 5<br>0 | The percentage below which the battery level will be considered "medium"
battery_low | int | 1<br>5 | The percentage below which the battery level will be considered "low"
device_format | [Device format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#device) | %d:<br> %u | Define the device format
ram_format | [RAM format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#ram) | Available RAM: %avgb<br> GB of %totgb<br> GB (%av%%) | Define the RAM format
battery_format | [Battery format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#battery) | %(Chargi<br>ng: /)%v% | Define the battery format
storage_format | [Storage format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#storage) | Internal Storage:<br> %iavgb GB / %itotgb<br> GB (%iav%%) | Define the storage format
network_info_format | [Network info format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#network) | %(WiFi - %wn/%[Mobile<br> Data: %d3/No<br> Internet access]) | Define the network format
input_format | [Input format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#format-input) | [%t] <br>%p %i | Define the input format 
output_format | [Output format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#format-output) | %<br>o | Define the output format 
session_info_format | [Session info format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#format-session-info) | %u@%<br>d:%p | Define the session info format
enable_app_launch | boolean | tr<br>ue | If false, you won't be able to launch apps from t-ui, unless you use "apps -frc"
app_launch_format | [App-Launch Format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#format-app-launch) | --><br> %a | Define app launch format 
alias_param_marker | text | <br>% | Define the marker that will be replaced with a provided param
alias_param_separator | text | <br>, | Define the separator between a group of params
alias_replace_all_markers | boolean | tr<br>ue | If true, if you pass a lower number of parameters to an alias, t-ui will use the first one to replace the others
multiple_cmd_separator | text | <br>; | The separator between two or more commands in a single input
alias_content_format | [Alias content format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Alias#format-alias-content) | %a --<br>> [%v] | Define the format used to show your alias contents 
external_storage_path | text | [Path to external<br> storage] | The path to your external storage (used to evaluate free/total space)
home_path | text | [Path to internal<br> storage] | The path to your home directory
app_installed_format | [App installed format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#format-app-installeduninstalled-message) | App inst<br>alled: %p | The format of the "app installed" message 
app_uninstalled_format | [App uninstalled format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/UI-Format#format-app-installeduninstalled-message) | App unins<br>talled: %p | The format of the "app uninstalled" message 
enable_music | boolean | fa<br>lse | If true, you will be able to use t-ui as a music player. Otherwise, the music command will try to communicate with the music player that your using
max_optional_depth | int | <br>2 | A value which is used to tell how deep t-ui can go in a nested optional value
network_info_update_ms | int | 35<br>00 | The time between two network info updates
tui_notification_title | text | T-<br>UI | The title of the T-UI notification
tui_notification_subtitle | text | T-UI is<br> running | The subtitle of the T-UI notification
tui_notification_click_cmd | text | <br> | The command ran when the T-UI notification is clicked
tui_notification_click_showhome | boolean | tr<br>ue | If false, the click on the T-UI notification won't bring you to your phone home
tui_notification_lastcmds_size | int | <br>5 | The number of used commands that will appear inside the T-UI notification (<0 will disable the feature)
tui_notification_lastcmds_updown | boolean | tr<br>ue | If true, the last used command will appear on top
tui_notification_priority | int | <br>0 | The priority of the T-UI notification (-2 maximum priority, 2 minimum)
long_click_vibration_duration | int | 1<br>00 | The duration (in milliseconds) of the vibration when you long click a notification or an RSS item (<0 will disable the feature)
long_click_duration | int | 7<br>00 | The minimum duration of the long click on a notification or an RSS item
click_commands | boolean | tr<br>ue | If true, you will be able to use a command again clicking on it
long_click_commands | boolean | tr<br>ue | If true, you will be able to put a used command in the input field long-clicking it
append_quote_before_file | boolean | fa<br>lse | If true, t-ui will automatically append a quote before a file inserted clicking on a suggestion
optional_values_separator | text | <br>/ | The separator between two optional values (doesn't affect notification optional values)
notes_sorting | int | <br>0 | 0 = time up->down; 1 = time down->up; 2 = alphabetical up->down; 3 = alphabetical down->up; 4 = locked before; 5 = unlocked before
notes_allow_link | boolean | tr<br>ue | If false, adding links to notes will be disallowed (may slightly increase performance)
orientation | int | <br>2 | 0 = landscape, 1 = portrait, 2 = auto-rotate
htmlextractor_default_format | text | %t -> %v%n%a(%an =<br> %av)(%n) | The default format used by htmlextract -use
htmlextractor_notfound_message | text | Not <br>found | The message printed when there are no result inside your htmlextract query
tui_notification_time_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #03<br>A9F4 | The time color inside the t-ui notification
tui_notification_input_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>0ff00 | The input color inside the t-ui notification
weather_key | text | 1f798f99228596c20ccfda51b9771a86 | The key of your account on OpenWeatherMap. You can keep the default one, or create your custom key (check the wiki)
weather_temperature_measure | text | met<br>ric | metric = Celsius; imperial = Fahrenheit; standard = Kelvin
weather_location | int | nu<br>ll | The ID of your country (check the wiki) or your coords separated by a comma (lat,lon)
weather_format | text | Weather: %main, Temp:<br> %temp | The format used to show the weather
clear_on_lock | boolean | fa<br>lse | If true, t-ui will clear the screen when you lock the phone
unlock_counter_format | text | Unlocked %c times<br> (%a10/)%n%t(Unlock<br> n. %i --> %w)3 | The format used to show the unlock counter
unlock_time_divider | text | %<br>n | The divider between the last unlock times
unlock_time_order | int | <br>1 | 1 = up-down. 2 = down-up
unlock_counter_cycle_start | int | 6.<br>00 | The starting hour of the unlock counter cycle (hh.mm)
not_available_text | text | n<br>/a | The text shown when a value is not available
back_button_enabled | boolean | tr<br>ue | If true, the back button will put the previous command inside the input area
weather_update_time | int | 36<br>00 | The weather update time in seconds. This can only be used if you're using a custom weather key
location_update_mintime | boolean | 2<br>0 | The amount of time between two location updates (in minutes, must be an integer value)
location_update_mindistance | int | 5<br>00 | The minimum distance (in meters) to get a location update
show_weather_updates | boolean | tr<br>ue | If false, t-ui won't show information about the weather in the output field

<br>

## cmd.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
default_search | text | -<br>gg | The param that will be used if you type "search apples" instead of "search -param apples"

<br>

## notifications.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
show_notifications | boolean | fa<br>lse | If true, t-ui will show every incoming notification
app_notification_enabled_default | boolean | tr<br>ue | If true, t-ui will show notifications from all apps, unless they are explicitly excluded. If false, t-ui won't show a notification from a specific app unless it was 	explicitly included
default_notification_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #00<br>FF00 | The default color
notification_format | text | [%t] %pkg: %[100][teal]title --- %text | The default format
click_notification | boolean | tr<br>ue | If true, T-UI will perform the operation associated with the original notification when you click it
long_click_notification | boolean | tr<br>ue | If true, you will be able to perform some quick operations long-clicking a notification
notification_popup_exclude_app | boolean | tr<br>ue | If false, the "Exclude app" option won't be shown in the long click popup menu
notification_popup_exclude_notification | boolean | tr<br>ue | If false, the "Exclude notification" option won't be shown in the long click popup menu
notification_popup_reply | boolean | tr<br>ue | If false, the "Reply to the last notification" option won't be shown in the long click popup menu

<br>

## reply.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
reply_enabled | boolean | tr<br>ue | If false, notification reply will be disabled

<br>

## rss.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
rss_default_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #f4<br>4336 | The default color
rss_default_format | [RSS format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/RSS-reader#format-guidelines) | %[50][green]title<br> ### %[100][teal]description (%pubDate) | The default format
include_rss_default | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | tr<br>ue | If true, a filter will exclude an item if it matches. If false, a filter will include an item if it matches
rss_hidden_tags | text | i<br>mg | A list of excluded tags (separated by comma)
rss_time_format | text | %<br>t0 | The time format used by RSS items
show_rss_download | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | tr<br>ue | If true, you will see a message when T-UI downloads a feed
rss_download_format | [Download message format](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/RSS-reader#download-message-format) | RSS: %id --- Downloaded %sb bytes | The message shown when an RSS feed is downloaded
rss_download_message_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | aq<br>ua | The color of the download message
click_rss | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | tr<br>ue | If true, you will be able to click on an RSS item to open the associated webpage

<br>

## suggestions.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
show_suggestions | boolean | tr<br>ue | If false, suggestions won't be shown
transparent_suggestions | boolean | fa<br>lse | If true, the background will be transparent
default_text_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #00<br>0000 | The default text color
default_bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff<br>ffff | The default background color
apps_text_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | <br> | Apps suggestions text color
apps_bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #00<br>897B | Apps suggestions background color
alias_text_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | <br> | Aliases suggestions text color
alias_bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #FF<br>5722 | Aliases suggestions background color
cmd_text_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | <br> | Commands suggestions text color
cmd_bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #76<br>FF03 | Commands suggestions background color
song_text_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | <br> | Songs suggestions text color
song_bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #EE<br>FF41 | Songs suggestions background color
contact_text_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | <br> | Contacts suggestions text color
contact_bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #64<br>FFDA | Contacts suggestions background color
file_text_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | <br> | Files suggestions text color
file_bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #03<br>A9F4 | Files suggestions background color
suggest_alias_default | boolean | tr<br>ue | If true, your alias will be shown when the input field is empty
suggest_appgp_default | boolean | tr<br>ue | If true, your app groups will be shown when the input field is empty
click_to_launch | boolean | tr<br>ue | If true, some suggestions will be executed as soon as you click them
suggestions_size | int | 1<br>2 | The text size of the suggestions
double_space_click_first_suggestion | boolean | tr<br>ue | If true, t-ui will simulate a click on the current first suggestion if you double-click the space bar
noinput_suggestions_order | text | 0(5)1(5)<br>2(2)3(5) | The order and the number of suggestions that appears on-screen when the input field is empty. 0=apps, 1=alias, 2=cmds, 3=app groups. Put between round brackets the maximum number of suggestions of the leading type
suggestions_order | text | 2(2)0(5)<br>1(5)3(3) | The order and the number of suggestions that appears on-screen. 0=apps, 1=alias, 2=cmds, 3=app groups. Put between round brackets the maximum number of suggestions of the leading type
noinput_min_command_priority | int | <br>5 | The minimum priority of a command shown when the input field is empty
file_suggestions_minrate | int | -<br>1 | The minimum rate of a file suggestion
app_suggestions_minrate | int | -<br>1 | The minimum rate of an app suggestion
contact_suggestions_minrate | int | -<br>1 | The minimum rate of a contact suggestion
song_suggestions_minrate | int | -<br>1 | The minimum rate of a song suggestion
hide_suggestions_when_empty | text | alw<br>ays | If "always" the suggestion area will be hidden when there are no suggestions. If "true" it will be hidden only if also the input area is empty. "false" disables the feature
suggestions_spaces | text | 15,15<br>,25,20 | [External horizontal margin],[E. vertical margin],[Internal horizontal margin],[I. vertical margin]

<br>

## theme.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
input_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>0ff00 | Input color
output_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>fffff | Output color
bg_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | Background color
device_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>f9800 | Device label color
battery_color_high | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #4C<br>AF50 | Battery label color when the battery level is high
battery_color_medium | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #FF<br>EB3B | Battery label color when the battery level is medium
battery_color_low | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #FF<br>5722 | Battery label color when the battery level is low
time_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #03<br>A9F4 | Time label color
storage_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #9C<br>27B0 | Storage label color
ram_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>44336 | RAM label color
network_info_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #FF<br>CA28 | 
toolbar_bg | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #000<br>00000 | Toolbar background color
toolbar_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>f0000 | Toolbar icons color
enter_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>fffff | Enter icon color
cursor_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff<br>ffff | 
overlay_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #800<br>00000 | The overlay that overlaps to the background (only when system_wallpaper is true)
alias_content_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #1D<br>E9B6 | Alias content color
statusbar_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #00<br>0000 | Status Bar color (5.0+)
navigationbar_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #00<br>0000 | Navigation Bar color (5.0+)
app_installed_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #FF<br>7043 | App installed message color
app_uninstalled_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #FF<br>7043 | App uninstalled message color
hint_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #4C<br>AF50 | Hint color
mark_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #CD<br>DC39 | The background color that will be used as marker
notes_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #8B<br>C34A | The default color of your notes
notes_locked_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #3D<br>5AFE | The color of your locked notes
link_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #00<br>00EE | The color of the links
restart_message_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>fffff | The color of the restart message
weather_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>44336 | The color of the weather label
unlock_counter_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #fff<br>f9800 | The color of the unlock counter
session_info_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #88<br>8888 | The color of the session info
status_lines_bgrectcolor | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff000000,#ff000000<br>,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000 | The color of the rect behind the nth status line
input_bgrectcolor | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The color of the rect behind the input field
output_bgrectcolor | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The color of the rect behind the output field
toolbar_bgrectcolor | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The color of the rect behind the toolbar
suggestions_bgrectcolor | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The color of the rect behind the suggestions area
status_lines_bg | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff000000,#ff000000<br>,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000 | The bg color of the nth line
input_bg | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The background color of the input field
output_bg | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The background color of the output field
suggestions_bg | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The background color of the suggestions area
status_lines_shadow_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff000000,#ff000000<br>,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000,#ff000000 | The outline color of the nth line
input_shadow_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The outline color of the input field
output_shadow_color | [color](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Defining-Colors) | #ff0<br>00000 | The outline color of the output field

<br>

## toolbar.xml

**Name** | **Type** | **Default** | **Description**
--- | --- | --- | ---
show_toolbar | boolean | tr<br>ue | If false, the toolbar is hidden
hide_toolbar_no_input | boolean | fa<br>lse | If true, the toolbar will be hidden when the input field is empty

<br>