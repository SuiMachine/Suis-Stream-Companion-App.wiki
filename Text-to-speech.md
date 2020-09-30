**Basic Twitch Sound Player** can also be configured to read out messages that start either with !tts or are custom channel points rewards. Do note however that the **Text to Speech is rather limited**, as it's based on Microsoft's solution built in system and not advanced (and payed) Amazon Alexa Voice Cloud Service.

First all all, installation of voice synthesizer is needed. This can be done in Windows' Voice settings. For me personally the best (yet far from perfect) choice is using **Microsoft David Desktop**. After installing the voices they should become available to select from in program under **Sounds -> TTS**.

A minimum role can be set up for TTS. Unlike sound playback however the logic for redeeming TTS is different.
* **Require role & reward ID** - is a mode in which the program checks if a user who used specific reward ID meets minimum role requirements.
* **Use role for !tts** - is a mode in which anyone who redeems a custom reward will have the message played out and additionally users with specified role (or higher) will be able to use "**-tts TEXT**" command to play messages. This method is enforced if no reward ID is specified.