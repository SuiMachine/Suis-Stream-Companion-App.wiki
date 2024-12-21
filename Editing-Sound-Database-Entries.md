Once you have your [connection to Twitch](Connection-Configuration) configured you and working, you can proceed to editing your own sound database entries.

General settings on how to play sound, volume etc. are stored in **Config.xml** in root directory of the program. Sound database is stored in `%APPDATA%\BasicTwitchSoundPlayer\Sounds.xml`.

# Adding entries
<p align="center"><img src="../raw/master/Wiki_Images/Sound_Entry.png"></p>

1. Click **Sounds -> Sound Database Editor**.
1. Click **Add** to add new sound command.
1. Type in the name of command that is going to be used.
1. Right click in Files field and **Add files** that are going to be used for playback (if there is more than 1 sounds, a random file will be picked each time a command is used). Alternatively files can be also manually dragged and dropped into a field window.
1. Note that wav, ogg and mp3 files are supported.
1. In **Requirement** field specify role required in order to play the sound. These are handled in hierarchical order, so selecting **Public** allows every chat user to use the sound command. Selecting **Subscribers / Trusted** allows **Subscribers** and users on **Trusted** list as well as **Moderators** and **Broadcaster** himself/herself. Selecting **Moderators** allows only **Moderators** and **Broadcaster** to use it etc.
1. You can also fill in additional **Description**, which will be used for exporting sounds.
1. Make sure to **Save** the the changes.
1. To test the command as broadcaster you can use -COMMAND_NAME at any time (as long as the program is connected to a chat) regardless of redemption logic.

# Editing entries
1. To edit entries go to Sound Database editor and double click on command.
1. This will open the window identical to the one used when adding new sound command.

# Removing entries
1. To remove sound command go to Sound Database editor and select sound command to delete.
2. Click either **Remove** button or **Delete** key on your keyboard to remove the entry.
3. If you want to remove a single sound from entry, just edit the entry (see section above) select unwanted sound file, right click on it and Remove it.

# Sound Playback Settings
**Basic Twitch Sound Player** allows for additional configuration of how the sounds are being played.

One of the options available is to set up manually an **Output device**. This is useful in cases when a streamer wants to use sound playback, but prefers to **keep a clean track in OBS recording**. This can be achieved using Virtual Cables in a way identical which is used when setting OBS to not record music played by streamer.

Additionally it's possible to set up **Sound Redemption Logic**. Because not every streamer is going to be an Affiliate or Partner an option is available to set it to **Legacy (command and user cooldowns)**. In this mode, users can use **-SOUND_COMMAND** in a chat. 

A better option available for Affiliates and Partners is using **Twitch channel points** - in this mode a specific channel points reward can be specified (with a text field) that is going to be recognized and used by the program to play the sound. **In both modes the same role requirements are used.**

**Playback volume** can and **cooldown/delay** can be configured using [Command](Chat-Commands). Volume can also be set up using the slider in main window of application.

## Configuring redeeming sound as channel reward
1. First of all make sure you've configured a separate custom reward. This can be done in your [Twitch Dashboard](https://dashboard.twitch.tv/) under **Community / Channel Points**.
1. Add a custom reward and configure it. Make sure to check fields **Require Viewer to Enter Text** and preferably **Skip Reward Requests Queue** (so it doesn't clatter reward request queue). A good idea might be to set up cooldown limit or at least 1 min (or higher depending on how active chat is). As reward icon you might use a custom icon available in [Release directory](../tree/master/Release/Twitch_Reward_Images/Sounds). Below is an example of such configuration: <p align="center"><img src="../raw/master/Wiki_Images/Channel_Points_Configuration.png"></p>
1. Once you have a custom reward set up and enabled. Connect to a chat with program and go to **Sounds -> Sound Database Editor** and open **Sound Playback Settings**.
1. Now open Twitch chat and use your custom reward (as broadcaster there is no point limit).
1. Press **Use last Reward ID** to copy over the last used reward ID and set it as reward id to be used when redeeming sounds. <p align="center"><img src="../raw/master/Wiki_Images/Sound_Reward_Settings.png"></p>