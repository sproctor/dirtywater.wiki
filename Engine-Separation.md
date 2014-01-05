This document describes the different categories of mud development and how the separation of engine and mudlib code applies to each.

Characters:

Characters have different attributes like race, class, family, and religion in our mud. We want the engine to provide for defining attributes like the above but allow the mudlib to actually define that goes into making a character and what options the player has for those attributes. The engine should provide useful functions for the mudlib to build a play creation dialog. The creation dialong with need to be a function that is registered with the engine to be called whenever a newbie logs in.

Guilds and Jobs:

...

Magic:

Create all spells in the mudlib code. It's derivative of the knowledge base class. No provisions for magic are in the engine but there are provisions for knowledge and for effects on objects. Effects can be used to model the super natural as well as common everyday things. For example hunger could be an effect on an object; so could a charm spell. Things like fireballs don't really need the effects system, they merely create new objects in the world.

Mana needs to be present within rooms in order for some magic system to work. To facilitate this the mudlib programmer needs to derive a room that has mana. There's no notion of mana in the mud engine.

Alchemy:

Players can experiment with different chemicals in the world and combine them to create interesting effects. Knowledge of how these chemicals combine can also be coded up. All chemicals of the world are created in the mudlib code. Alechemy's based on the Chemistry part of the the engine likely.

Economy:
Politics:
Construction/Destruction:
Death/Resurection:
Hiding:
Combat:
Physics/Chemistry:
Biology:
Space/Time:
Network Connection:
Chatting:
Character Creation:
Experience:
Knowledge:
Signal Passing:
Weather:
Ability:
AI: