t-ui allows you to see notifications directly inside the launcher, alongside your commands.

# Activation

1. Open the file `notifications.xml`  
`config -open notifications.xml`  
2. Look for the line named "enabled" (`<enabled value="false"/>`)  
3. Change "value" to "true" (`<enabled value="true"/>`)

Then **save**, go back to t-ui and use the command `restart`.

The next time you start t-ui, you will be asked if you want to grant notifications access to t-ui.