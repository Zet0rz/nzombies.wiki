This page contains references to all nZombies related functions and features you can use in your map script. It will not cover all available functions as there are simply too many core gamemode functions that you can also use, but it will instead focus on the most map script-specific and useful functions and utilities.

_For guides on how these utilities work, see [Advanced Map Scripting](https://github.com/Zet0rz/nzombies/wiki/Map-Scripting-Advanced)._

***

# Table of Contents

- [Item Carry System](#item-carry-system)
 - [Items](#items)
 - [Player](#player)
 - [Snippets](#items)
- [Buildables](#buildables)
 - [Snippets]()
- [nzEE.Major](https://github.com/Zet0rz/nzombies/wiki/Map-Scripting-Advanced#item-carry-system)
 - [Snippets]()
- [nzEE.Cam](https://github.com/Zet0rz/nzombies/wiki/Map-Scripting-Advanced#item-carry-system)
 - [Snippets]()

***

# Item Carry System

_See [Item Carry System](https://github.com/Zet0rz/nzombies/wiki/Map-Scripting-Advanced#item-carry-system)._

***

## Items

***
#### Create Category
```Lua
item = nzItemCarry:CreateCategory("id")
```
Creates an item object with this ID and returns the object. Overwrites any previous item with this ID.

***
#### Set Text
```Lua
item:SetText("String")
```
Sets the text to display when players look at entities registered to this item. 

_Defaults to "Press E to pick up."_

***
#### Set Has Text
```Lua
item:SetHasText("String")
```
Sets the text to display when players look at entities registered to this item and they are already carrying an item of this ID. 

_Defaults to "You already have this."_

***
#### Set Model
```Lua
item:SetModel("models/path/model.mdl")
```
__Optional.__ Sets the model to display on the HUD when an item of this ID is being carried. 

_Either Model or Icon has to be set for the item to be visible on the HUD!_

***
#### Set Icon
```Lua
item:SetIcon("materials/path/icon.png")
```
__Optional.__ Sets the model to display on the HUD when an item of this ID is being carried.

_Either Model or Icon has to be set for the item to be visible on the HUD!_

***
#### Set Shared
```Lua
item:SetShared(true/false)
```
If set to true, when any player picks up this item, all players get it in their inventory, and when used will remove from all player's inventories.

***
#### Set Drop On Downed
```Lua
item:SetDropOnDowned(true/false)
```
If set to true, will call Drop Function _(Set in [ItemCarry/SetDropFunction](#set-drop-function))_ when the carrying player goes down.

***
#### Set Show Notification
```Lua
item:SetShowNotification( true/false )
```
Sets whether the item will show a global notification to all players when any player picks it up. Shared items will not display avatar of the player who picked it up, but non-shared will.

***
#### Set Drop Function
```Lua
item:SetDropFunction( function( player ) )
```
Sets the function to call when the player goes down and Drop On Downed is set to true. This is where you want to re-create the prop/model and re-register it to the object. Remember to remove the item from the player's inventory with [ItemCarry/player/RemoveCarryItem](#remove-carry-item).

***
#### Set Reset Function
```Lua
item:SetResetFunction( function() )
```
Sets the function to call when calling `item:Reset()` or when a player carrying the item disconnects with Drop On Downed set to false. This is where you want to create the initial models that can be picked up. You will want to call `item:Reset()` when the game begins in your script, as this function should be responsible for initializing and resetting.

***
#### Set Condition
```Lua
item:SetCondition( function( player ) )
```
Sets the function to determine whether the player can pick up items registered to this object. Should return __true__ to allow, __false__ to not.

***
#### Set Pickup Function
```Lua
item:SetPickupFunction( function( player, entity ) )
```
Sets the function to call when a player picks up an entity registered to this item object. The entity picked up is `entity`. If you overwrite this, remember to give the player the item with [ItemCarry/player/GiveCarryItem](#give-carry-item) and remove the entity.

***
#### Update
```Lua
item:Update()
```
Networks all changes made to the object that the client needs to know. This includes _Text, HasText, Icon, Model._ You will want to call this after setting all the values as they are not networked by themselves.

***
#### Reset
```Lua
item:Reset()
```
Runs the Reset function.

***
#### RegisterEntity
```Lua
item:RegisterEntity( entity )
```
Registers an entity to this item object. When registered, this item will display text when looked at, and will run Condition and PickupFunction when interacted with. You will want to run this on all models/props that you want to be able to pick up in this item's category.

***
#### Get Entities
```Lua
table = item:GetEntities()
```
Returns a table of all entities registered to this item object.

***
## Player
***
#### Give Carry Item
```Lua
player:GiveCarryItem("id")
```
Gives a player this item into their inventory.

***
#### Remove Carry Item
```Lua
player:RemoveCarryItem("id")
```
Removes an item from this player's inventory.

***
#### Has Carry Item
```Lua
player:HasCarryItem("id")
```
Returns __true__ if the player is carrying this item, __false__ otherwise.

***
#### Get Carry Items
```Lua
table = player:GetCarryItems()
```
Returns a table of the IDs of all items this player is carrying.

***
## Snippets
***

Creates a gascan similar to Breakout's and makes it able to be dropped. When `gascanobject:Reset()` is called, it will spawn at a random position and angle in the table. You can add as many as you want.
```Lua
local gascanpositions = {
	{pos = Vector(1, 2, 3), ang = Angle(0, 0, 0)},
	{pos = Vector(4, 5, 6), ang = Angle(0, 0, 0)},
	{pos = Vector(7, 8, 9), ang = Angle(0, 0, 0)},
}

local gascanobject = nzItemCarry:CreateCategory("gascan")
gascanobject:SetModel("models/props_junk/gascan001a.mdl")
gascanobject:SetText("Press E to pick up the Gas Can.")
gascanobject:SetDropOnDowned(true)

gascanobject:SetDropFunction( function(self, ply)
	scriptgascan = ents.Create("nz_script_prop")
	scriptgascan:SetModel("models/props_junk/gascan001a.mdl")
	scriptgascan:SetPos(ply:GetPos())
	scriptgascan:SetAngles(Angle(0,0,0))
	scriptgascan:Spawn()
	self:RegisterEntity( scriptgascan )
end)

gascanobject:SetResetFunction( function(self)
	local ran = gascanpositions[math.random(table.Count(gascanpositions))]
	if ran and ran.pos and ran.ang then
		scriptgascan = ents.Create("nz_script_prop")
		scriptgascan:SetModel("models/props_junk/gascan001a.mdl")
		scriptgascan:SetPos(ran.pos)
		scriptgascan:SetAngles(ran.ang)
		scriptgascan:Spawn()
		self:RegisterEntity( scriptgascan )
	end
end)

gascanobject:Update()
```

***

# Buildables

_See [Buildables](https://github.com/Zet0rz/nzombies/wiki/Map-Scripting-Advanced#buildables)._

***

#### Creation
```Lua
workbench = ents.Create("buildable_table")
```
Buildable Tables are accessed by creating entities of the class _buildable_table_.

#### Add Valid Craft
```Lua
workbench:AddValidCraft("id", table)
```
Adds a craftable item to this workbench's list of things that can be crafted at it. Takes a table containing crafting data, see (Creating a Buildable)[https://github.com/Zet0rz/nzombies/wiki/Map-Scripting-Advanced#creating-a-buildable].