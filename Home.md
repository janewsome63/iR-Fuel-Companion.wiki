Welcome to the iR-Fuel-Companion wiki!

# Installation
1. Go to the [releases](https://github.com/janewsome63/iR-Fuel-Companion/releases) page, and click "Assets" for the latest listed release. From the files that are shown, download "iR_Fuel_Companion_Installer.exe". You can also download the installer from the mirror on my personal server [here](https://www.renovamenia.com/files/iracing/?sort_by=mod&sort_as=desc&dir=other/iR_Fuel_Companion/releases/). These are the only two official sources.
2. Run the installer. By default it will install in "C:\Program Files (x86)\iR Fuel Companion". You can select anywhere you wish, though, it won't have any impact on functionality.
3. That's it! Double click the icon created on your desktop and it will open and be ready to go. You may need to run it as an administrator for the keybindings to work, depending on your set-up.

# Logging
![Logging Screen](https://www.renovamenia.com/files/iracing/other/iR_Fuel_Companion/images/reference_1.png)
This is an example of what the logging screen looks like. This prints a log of many useful variables, and saves them to the logs directory in the user folder ("C:\User\%username%\AppData\Local\iR Fuel Companion"). It can easily be copied and pasted for sending to teammates and such. None of the text is dynamic, and once printed, it won't change. Here is a list of things that it will print:
* Program version (on startup)
* Update notifications (on startup, if enabled)
* Race weekend info (on sim connect, lists the track, car, track length, date, track rubber and max fuel percentage)
* Session info (on session change, the session type, cloud cover, air and track temperature, wind, humidity, pressure and air density)
* Air and track temperature changes (if enabled, prints significant changes)
* Lap results (on lap complete, lists lap time, est. laps of fuel remaining, fuel used, fuel economy; during a race session it also prints required fuel usage, economy and total level)
* Pit report (on tow/pit, lists the lap number, stint length, average lap time, average fuel used, average fuel economy, total fuel used, tire wears and tire temps)

# Settings
![Settings Screen](https://www.renovamenia.com/files/iracing/other/iR_Fuel_Companion/images/reference_2.png)
This is the settings screen. Here's descriptions of what each of them do:

## Fueling
* Auto Fuel - This controls whether or not fuel is automatically added during stops, and immediately stopped once the required amount is reached.
* Auto Fuel Type - These are the auto fuel "types". If set to "Average", auto fuel uses the average of the last five green flag laps as a basis for calculations. If set to "Max", it uses the maximum recorded fuel usage to that point in the race. If set to "Fixed", it only uses the number entered into the next setting.
* Fixed Usage Per Lap - The number entered here is used for the "Fixed" auto fuel type. This means that required fuel will be calculated only using this number. This is useful if, for example, you plan to be fuel saving from the start of a race with no full push laps. In this case, both your Average and Max will be low, and you could set this number to a full push lap's usage, in case cautions change the strategy or you just need to know when you can go all out.
* Extra Laps of Fuel - This simply controls how many extra laps of fuel that auto fuel will add to the calculations as a buffer. If you are racing in a series with green-white- checkereds, you should probably set this to 3 or more. 

## Alerts & System
* Check for Updates - Toggles update checking, which contacts my personal server on startup to see what the latest version of the program is. If your version isn't the latest, it will print a message in the log and alert you via text-to-speech.
* Engine Warnings - When this is enabled, you will be alerted through text-to-speech when the oil or water temperature starts to rise near unsafe levels.
* Fuel (TTS) - Toggles whether or not text-to-speech readouts of the previous lap's fuel usage will be played at the end of every lap.
* Fuel (Text) - Toggles whether or not the previous lap's fuel usage info will be printed to in-game chat at the end of every lap.
* Temperature - Toggles air and track temperature text-to-speech alerts. These play when the temperature changes a significant amount.

## Practice
* Laps for Practice Races - During practice sessions, this lap number will be used to calculate required fuel numbers.
* Fuel % for Practice Races - During practice sessions, this will be used as the max fuel percent. Useful when practicing for leagues with limited tank size.

## Keybindings
Most of these are toggles for settings that have been explained above, but below are descriptions of the ones that haven't. Unfortunately I haven't been able to get gamepad button binding to work correctly, so to use them with wheels/controllers/etc, you will need to use another program such as [VoiceAttack](https://voiceattack.com/) (highly recommended) or [AutoHotKey](https://www.autohotkey.com/).
* Set Fuel to Required - This sets your fuel to the current required amount that auto fuel would add. Meant to be used when auto fuel is disabled.
* Report Current Temperature - On trigger, reads aloud the current air and track temperatures.
* Print Previous Lap Info - This prints the previous lap's fuel usage info to the in-game chat. Ex: `## Previous lap - 20.4 laps, 0.345gal, 3.234mpg, 15.324gal(3.7) extra ##`
* Print Required Usage Info - Prints the remaining laps, required usage/lap, required fuel economy, and the required fuel totals for each of the auto fuel types, with the number of pit stops needed in parenthesis. Ex: `## Required - 150 laps, 0.442gal, 5.324mpg, 15.214gal(2.4) avg, 17.754gal(2.5) max, 13.467gal(2.3) fixed ##`

# Changing the Text-To-Speech Voice
There's no way to change the TTS voice through the program, but you can change it with the instructions below. Unfortunately this will change it for all programs that use this setting.
1. Open Control Panel, go to Ease of Access and click Speech Recognition
2. On the left hand side of the panel, click the Text to Speech link.
3. This is where you can change the TTS voice, speed and the audio adapter it will play through, and the program will follow these settings.