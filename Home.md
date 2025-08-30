What I'd recommend you to do to start understanding the Engine is to just launch it. Sounds simple and kind of weird but it is true - at least for me, it's the best way to get familliar with anything. When you launch the Engine you will be put into the main room, and you are pretty much free to explore from there. Once you've run it and ran through all rooms, you should be familliar with the capabilites of the Engine.

One important thing, too: if you have any questions, I would recommend you to check out JSDocs for a function if you have questions about it. I tried to add descriptive commentary for all of them as much as I can!

To feel comfortable with the Engine you must be familliar with these things:
1. [The Cutscene System](https://github.com/tweenko/tldr-engine/wiki/The-Cutscene-System)
2. [Structs & Constructors](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)
3. [Object Parents & Children](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Parent_Objects.htm)
4. Console Object

Everything else should be pretty straightforward, contrary to what you might believe. To continue, I'd recommend you to press on these things to check out how to actually use them.

## Workflow & Best Practice
Generally, I think it's best if you stick to what is already shown in examples in the engine and the test rooms. Naming scheme and such, for your own sake, should be kept the same. Here's a quick explanation of how the naming scheme works.

`o_ex_bullet_sguy_note` is made up on a lot of moving parts: 
| part | explanation |
|---|---|
| o      | stands for "object" |
| ex     | stands for "example" and should be put after the asset prefix to establish which project you're currently working on |
| bullet | stands for the object type this is. this is a bullet. |
| sguy   | stands for which enemy uses this bullet |
| note   | stands for which exact bullet this is in the established enemy's turn |

While naming things is important, it's not the only thing to worry about. Something that is also quite important is LEAVING @Engine ALONE. If you absolutely need to change the source code and just actually fully change everything, be my guest and branch off, however, if it isn't a necessity, I strongly advise you to not change things inside @Engine.

Because the engine is still in development, it may recieve more updates in the future, and some of them may be substancial, which is something you would want to pull. It is likely that updates will change objects and scripts inside @Engine that you would want to touch, so be wary of what you adjust and how you'd want to adjust it without really changing the source code. 

We may find a workaround if somebody suggests something good in the future, but as of right now I cannot think of a good solution for this.