# Mira Voice privacy policy

Mira Voice is the Android voice assistant previously named Mira. Mira has no sign-in, advertising, analytics, backend, or saved conversation history. The app has no Internet permission. Microphone permission is used by the optional on-device Hey Mira listener, which processes short audio buffers in memory and keeps no recordings. Commands and replies are held in memory while you use the app. Android cloud backup and device transfer of app data are disabled.

With Hey Mira enabled, the wake listener checks for the phrase while the phone is locked or the screen is off. It uses the microphone in an Android foreground service and can be turned off inside Mira or from its notification. While the phone is locked, Mira uses Android’s on-device recognizer for the command. Mira holds a command awaiting unlock briefly in memory and clears it when the request expires. Android must unlock the phone before Mira can use contacts, launch apps, place calls, or take photos.

When unlocked, Mira opens a system speech recognizer and receives its text result. Your recognizer may send audio to its provider. Its processing and retention depend on the recognizer and your device settings. You can use the keyboard to enter a command. Mira uses its installed text-to-speech engine only when the selected voice reports offline support.

Mira asks for Android permissions when you ask it to look up a contact by name, place a call, or use the camera. Contact lookups stay on your device. Mira shows the recipient before a direct call or a messaging handoff. The Phone and messaging apps handle call and message activity. Photos are stored on your device. Android 10 and later saves them to Pictures / Mira, where gallery or backup apps may access them under your device settings. Older versions use Mira’s app storage.

Clock handles timers and alarms. For a map or web search, Mira shows the query and asks you to confirm. A confirmed search passes the query to the receiving app. Web searches go to Google Search. Maps, browsers, speech engines and keyboards can process data under their own privacy policies.

Mira has no account or conversation database to delete. You can clear Mira's Android app data or uninstall it. To manage anything saved by another app or provider, use that app's settings.

For privacy or app support, open an issue in the official release repository. Keep personal details and actual commands out of public reports. [Mira support](https://github.com/Abhay01221/mira-android/issues)
