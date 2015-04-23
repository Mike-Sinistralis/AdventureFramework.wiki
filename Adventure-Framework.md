The Adventure Framework aims to bring highly customizable rulesets for more interesting combat and progression for Minecraft servers. 

As development continues, we will create documentation on what each of the modules do, how to configure each module, and how to extend our content to create your own abilities, attributes, equipment, etc.

# As of now, we are currently planning to create the following modules:

### Adventure Abilities

This module will allow modders to hook into our Ability API to create their own abilities and spells. This library will be implementable by any entity, not just players, to help create more interesting and engaging monsters to fight. 

### Adventure Content

We plan to use this framework for our own use! With this mod, we will also include any custom content we have created with this framework. You may extend our work, perhaps by adding more abilities or creating new fights with our existing content, or you may integrate completely new features such as skill trees, classes, or attributes!

### Adventure Dimensions

What good is an RPG ruleset without a way to make awesome dungeons to use them in? This module will be focused on the creating of advanced dungeon mechanics. We plan to have support for both Custom NPC's and Forge Essentials with this module, allowing you to be able to select areas of a dungeon to run scripts on, create boss events, and much more the likes of which Minecraft has never seen.

### Adventure Equipment

Configure how much power each piece of equipment can contain, if it is craftable, and much more with this module. Give your players something to adventure for!

### Adventure Entities

This will be a set of AI scripts to aid in the use of our Ability library. In addition, we will have utility classes here for modders to extend to more easily create entities that implement our system.

### Adventure Progression

Minecraft's current EXP behavior does not lend itself to an RPG framework. This module is going to introduce a brand new one, and will have hooks for other mods to hook into and manipulate. Custom NPC quests that grant EXP? Done! Crafting grants EXP? Done!

### Adventure Stats

The core of everything this framework has to offer. This module intercepts combat and replaces it with our own system that can be extended or configured. Critical Hits, Ability Resource Pools, Block Power, Chance on Hit, if you want more interesting combat, you will find it here.

### Custom NPC's Support

We plan to work closely with the Custom NPC's team once we have some development done to integrate everything we bring into their NPC's to give you Dungeon Master like control over your server. Make the ultimate adventure map, or create a living persistent mini-RPG world for your players.

### Configuration Files

The Adventure Framework plans to supply extensive configuration files so server owners can completely customize as many facets of Adventure Framework as possible. Configure settings such as Attribute Diminishing Returns, Loot Tables, Equipment Prefix Lists, EXP Tables, and much more!
