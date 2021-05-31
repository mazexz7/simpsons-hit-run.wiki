# Functions for M_Game module
> _Notice: Functions must have the prefix 'M_Game.'_

> All of these commands are supported by [Donut Team's `game.lua` module](https://docs.donutteam.com/docs/hitandrun/resources/donut-team/scripts/game-lua?q=game.lua), make sure you have that in your mod.
## Mission console commands
### Talk(Icon, Text)
Creates a text dialogue |_Returns mission stage context_
* **`Icon`**: Image path;
* **`Text`**: Mission objective index;
### TalkNPC(Icon, Text, Npc, Locator)
Creates a text dialogue and spawns an NPC |_Returns mission stage context_
* **`Icon`**: Image path;
* **`Text`**: Mission objective index;
* **`Npc`**: Character model;
* **`Locator`**: [Locator 2 Type 3 (0x3000005);](https://docs.donutteam.com/docs/pure3d/chunk-types/chunk-3000005)
### TalkDrive(Icon, Text)
Creates a text dialogue, without stopping your car/character |_Returns mission stage context_
* **`Icon`**: Image path;
* **`Text`**: Mission objective index;
### Wait(Time)
'Pauses' the mission |_Returns mission objective_
* **`Time`**: Time in milliseconds;
### WaitNPC(Time, Npc, Locator)
'Pauses' the mission and spawns an NPC |_Returns mission objective_
* **`Time`**: Time in milliseconds;
* **`Npc`**: Character model;
* **`Locator`**: [Locator 2 Type 3 (0x3000005);](https://docs.donutteam.com/docs/pure3d/chunk-types/chunk-3000005)
### Dummy()
_Returns a dummy objective_
### SetBMP(Sprite)
Loads a presentation sprite (**must** be inside art/frotnend/dynaload/images) |_Returns stage command_
* **Sprite**: Sprite name;
### AddMorty(Vehicle)
**NOTICE:** THIS COMMAND ONLY WORKS IF THE CHARACTER MODEL 'morty' EXISTS IN YOUR GAME | Adds morty to a car |_Returns stage command_
* **Vehicle**: Car drawable name;
## Load Commands
### LoadCar(Car, Type)
Loads disposable car |_Returns load command_
* **`Car`**: Vehicle drawable name;
* **`Type`**: AI/OTHER/DEFAULT;
### LoadAICar(Car)
Loads disposable car of type 'AI' |_Returns load command_
* **`Car`**: Vehicle drawable name;
### LoadMainCar(Car)
Loads disposable car of type 'DEFAULT' |_Returns load command_
* **`Car`**: Vehicle drawable name;
### LoadIcon(Name, Type)
Loads an icon from inside msnicons file |_Returns load command or nil if no `Type` is specified_
* **`Name`**: Image sprite name;
* **`Type`**: Enum ([c = char], [l = location], [o = object], [v = vehicle]);
### LoadProp(Number, Name)
Loads prop for the mission |_Returns load command_
* **`Number`**: A number from 1 to 7, represents level number;
* **`Name`**: Prop file name;