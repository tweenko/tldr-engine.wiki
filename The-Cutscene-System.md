## How does it work?
The cutscene system is pretty much a queue you can add actions to. The object that executes the said actions is `o_cutscene_inst`, which is very, very simple in its insides. It just has a pause timer that only allows the next action to be performed while pause is equal to exactly zero.

To start making a cutscene call `cutscene_create()`. It returns the an instance of `o_cutscene_inst`. What it does is creates a cutscene and automatically assigns `global.current_cutscene` to the created instance. To set `global.current_cutscene` to an instance of your own, use `cutscene_set()`.

Then, once you have that sorted out you can call whatever you want, as long as it begins with `cutscene_`. If I had to dumb down the system as much as possible, it all is just a version `cutscene_custom`, which takes this a struct. The struct would need these variables:
**action** *(array - function, arg0, arg1...)* - the action to perform upon the event's start
**continue_func** *(function)* - the function that is run to check whether the cutscene may resume or not. must return boolean
**continue_args** *(array)* - the arguments that are passed onto continue_func
**pause** *(bool)* - whether to pause the cutscene (if there is a continue_func, if you will)

| Hash          | Type                             | Notes  |
| ------------- |:-------------------------------- | :----- |
| action        | array<[function, arg0, arg1...]> | the action to perform upon the event's start |
| continue_func | function                         | the function that is run to check whether the cutscene may resume or not. must return `boolean` |
| continue_args | array                            | the arguments that are passed onto `continue_func` |
| pause         | boolean                          | whether to pause the cutscene when reaching this point, and then await until it's unpaused when `continue_func` returns `true` |

