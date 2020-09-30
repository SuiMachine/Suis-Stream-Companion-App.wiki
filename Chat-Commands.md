There are few additional commands available in Basic Twitch Sound Player:

| Command | Role requirement| Description |
|----------|:-------------:|:------|
| -volume X | Moderator | Sets the volume to X, where minimum is 0 and maximum is 100 (100%)  |
| -delay X | Moderator | Sets the delay/cooldown between sounds for one user to X seconds. |
| -stopallsounds | Moderator  | Stops playback of all sounds |
| -stopallsounds | Moderator  | Stops playback of all sounds |
| -removesound COMMAND_NAME | Moderator  | Removes the sound command from the list. |
| -suboverride true/false | Moderator | Enables/disables Sub sound override allowing normal users to use sounds restricted to subscribers / trusted. |
| -tts Text | Moderator (or specified) | Reads out the text using Text to speech |
| -command_name | Broadcaster (or specified) | Plays out the sound (if set to use channel points the command is restricted to broadcaster only, otherwise if legacy mode is used the command is restricted to role required in sound command itself). |