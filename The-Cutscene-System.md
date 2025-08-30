## How does it work?
The cutscene system is pretty much a queue you can add actions to. The object that executes the said actions is `o_cutscene_inst`, which is very, very simple in its insides. It just has a pause timer that only allows the next action to be performed while pause is equal to exactly zero.

To start making a cutscene call `cutscene_create()`. It returns the an instance of `o_cutscene_inst`. What it does is creates a cutscene and automatically assigns `global.current_cutscene` to the created instance. To set `global.current_cutscene` to an instance of your own, use `cutscene_set()`.

Then, once you have that sorted out you can call whatever you want, as long as it begins with `cutscene_`. If I had to dumb down the system as much as possible, it all is just a version `cutscene_custom`, which takes this a struct. The struct would need these variables:

| Hash          | Type                               | Notes  |
| ------------- |:--------------------------------   | :----- |
| action        | _array<[function, arg0, arg1...]>_ | the action to perform upon the event's start |
| continue_func | _function_                         | the function that is run to check whether the cutscene may resume or not. must return `boolean` |
| continue_args | _array_                            | the arguments that are passed onto `continue_func` |
| pause         | _boolean_                          | whether to pause the cutscene when reaching this point, and then await until it's unpaused when `continue_func` returns `true` |

To not bother you to deal with this as much, however, I made a lot of different presets! To find all of them you can look either through some of the sample cutscenes included in the test zones, or look into the `cutscenes` script located in `@Engine/scripts/systems/general/external/cutscenes`.

Then, once your cutscene is all finished, you can use `cutscene_play()` to start the cutscene in `global.current_cutscene`.

## Why do I need it?
The Cutscene system is probably the thing that's used the most in the Engine, aside from Structs and Constructors. It's used in things like Acts in Encounters, Spells in Encounters, etc.