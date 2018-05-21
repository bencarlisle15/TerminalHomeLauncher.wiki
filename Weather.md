t-ui 6.7 introduced the new weather feature.

######## **Actually this is still in BETA** ########

## Enable

`$ tuiweather -enable`

## Disable

`$ tuiweather -disable`

# Troubleshooting

`The weather API is busy. Trying again at...`
<br><br>
This happens because t-ui uses a **free** API to gather info about the weather in your area (I can't afford a paid service). But there's a limit, **60** requests **per minute**. So, if the maximum amount of requests have already been reached, you'll have to wait **a minute**, and so on, until you find a free slot.

### How can I avoid this?

1. Open [this](https://home.openweathermap.org/users/sign_up) link
2. Sign up. You can use **any** email, any password, any username, you **won't** need them **anymore**
3. Open the page "**API keys**" (or click on [this](https://home.openweathermap.org/api_keys) link)
4. Copy the **first** key, the **alphanumeric** sequence below the **Key** header
5. Open t-ui, type `$ weather -set_key ` and paste your key
6. Restart t-ui

# Format

The current weather is stored with **JSON**. You can see an **example** [here](http://samples.openweathermap.org/data/2.5/weather?q=London,uk&appid=b6907d289e10d714a6e88b30761fae22).
<br><br>
You can gather the information that you want inside t-ui with this format:<br>
`%[name]`<br>
For instance, if you want to know only the humidity level, you will change your format to:
`%humidity` or better `Humidity: %humidity%`<br>
The second example will appear like this:
`Humidity: 56%`

