# Functions and instructions for dialogue module
> _Notice: Functions must have the prefix 'dialogues.'_

> This module **needs** to be edited in order to suit your mod

> All of these commands are supported by [Donut Team's `game.lua` module](https://docs.donutteam.com/docs/hitandrun/resources/donut-team/scripts/game-lua?q=game.lua), make sure you have that in your mod.
## Mission console commands
### speak(Name)
Plays a dialog audio file at the end of a stage | _Returns a SetCompletionDialog() function with a random sound_
* **`Name`**: [Character](https://docs.donutteam.com/docs/hitandrun/misc/characters);
## Module settings
### This module provides the option to add characters to it. To do that, simply add `dialogues['character'] = n` inside the script.
* **`character`**: [Character](https://docs.donutteam.com/docs/hitandrun/misc/characters);
* **`n`**: float;