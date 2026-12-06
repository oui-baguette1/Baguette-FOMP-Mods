# Chaos mod
**THIS IS A PREVIEW BUILD (V0.1.0), ERRORS PROBABLY WILL OCCUR. If so, contact oui.baguette1 on discord.**
>This mod was made by Oui_baguette1. You can support me on [Twitch](https://www.twitch.tv/oui_baguette1) (I usually stream variety at least once a week).
>Any issues can be sent to me on discord like mentioned at the top.

## Features:
* Compatibility:
	* Checks clients to see if they have the mod installed. The indicator next to their stars shows their state.														
		* Gray = checking...
		* Red = doesn't have mod
		* Yellow = has mod, but not same version (let them know to update)
		* Green = has mod, everything checks out
	* Start button animates red if the mod will activate on start game
* Events:
	* All kinds of events can happen. Frequency is decided by configuration and night number
	* Duration depends on night number and danger level
	* An in-game overlay will appear, showing all active events, their descriptions and duration
	* All kinds of events, ranging from memey to just straight up being blind
* Playstyle:
	* Best played in Purple Guy mode if you want fun
	* Best played in Story mode if you want some difficulty
	* If you want craziness, open the config file and up the frequency multiplier

# HOW TO USE:
1. Install Melonloader (plenty of guides, or use VoidMaster's mod manager)
2. Extract the mod's .zip file into the Game folder->mods folder
3. Launch the game like normal (first time might take longer than expected). You should see the mod in the list of detected mods

# Changelog:
## *V0.1.0-beta2:*
* Melon compatability added
* License for used libraries are now properly included
## *V0.1.0-beta:*
* Fixed bugs from last playtest
* Fixed duration of hazardous events being outrageous (night 7 was 40 seconds instead of 12)
* Added visual indicator to see which players have the mod and if the mod will work
* Made global events happen a third of the time
* Blindness, deafness and blurriness can no longer happen together.
* Added credits
## *V0.0.3:*
* Fixed a bug where Purple guy doesn't get any events (he is dead)
* Fixed a bug where the blur did not disappear and just stayed frozen
* Fixed some values being incorrect and unbalanced
* Some events that were coded weren't being triggered due to me forgetting to add them to the networking
* added support for more kinds of image files and Gif files, to make mod smaller
* Made events occur more often for more chance at event buildup
* Added Config for Low Performance Mode (currently only affects blur)
## *V0.0.2:*
* Added support for BMP and OGG embedded resources
* More events
* Added Version checking
* Added custom coroutine runner, to prevent garbage collection
## *V0.0.1:*
* Added actual events
* Bugfixes with my stupid ass code
* Added config for frequency multiplier
* built base code like networking and randomisation
* created base structs and classes