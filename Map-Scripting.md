This is a introductory guide to creating a map script that runs along your config. A map script is essentially just a Lua script that runs along with your config.

_This will require Garry's Mod Lua knowledge._

[Refer to the Garry's Mod wiki for functions, reference, and tutorials.](http://wiki.garrysmod.com/page/Main_Page)

A map script can be used to make easter eggs, modify how the game is ran, edit music, or even adding your very own spawning system.

***

# Table of Contents

- [Setting Up](https://github.com/Zet0rz/nzombies/wiki/Map-Scripting#setting-up)
- [Hooks, functions, and variables]()
- [Tips and Tricks]()
- [Advanced Map Scripting]()
- [Reference/Copy-paste snippets]()

***

### Setting Up

A map script is a single .lua file that will run when the config tied to it is loaded and the loader pressed Yes to load map script. The Lua file must be called the same thing as your map, with the exception of the Workshop ID. It needs to be placed in _/lua/nzmapscripts/_ It should look something like:

`lua/nzmapscripts/gm_map_name;ConfigName.lua`