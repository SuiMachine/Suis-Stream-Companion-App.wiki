Basic Twitch Sound Player was written to store configuration files inside of its own directory.

To use it, download the required files from [release section](https://github.com/SuiMachine/Basic-Twitch-Sound-Player/releases/latest) (note these may be slightly outdated) **or** [entire repository](https://github.com/SuiMachine/Basic-Twitch-Sound-Player/archive/master.zip) and copy over content of release directory.

1. Launch **BasicTwitchSoundPlayer.exe** and click File -> Connection settings.
1. In **Username** field type in a username you use for logging in on Twitch (can be either your own username or separate bot account, but since the program generally doesn't send messages, you might as well use your own account).
1. In **Channel to join** type in the name of a channel you want to join (usually your own).
1. Click **Obtain New Login Data** to request Oauthy token from Twitch (make sure you are using the account you are using correct account - as in if you want to use seperate account for the program, make sure you are logging in from that separate account). Obtaining outhy is a bit junky as it uses local HTTP server to receive response with some javascript to convert javascript anchor to a format that is visible by the program itself.<p align="center"><img src="../raw/master/Wiki_Images/Connection_Settings.png"></p>
1. Leave **Google Sheet ID** empty, unless you want to export the table of available sounds from Sound Database editor.
1. If everything goes correctly, after clicking save the program should connect to specified channel and start monitoring the chat.
<p align="center"><img src="../raw/master/Wiki_Images/Successful_Connection.png"></p>

Connection configuration and colors are stored in **Config.xml** in root directory of the program.