# Uploading a Config to the Workshop
The Steam Workshop doesn't allow .txt files to be uploaded to the Workshop, neither does it allow anything inside the `/data/` folder. This guide will show you how you can get your config uploaded to the workshop in a way that will make the gamemode load it with the "Workshop" label.

## Prerequisites

- A config that works fully in-game (Be sure to test!)
- A square image to work as a thumbnail
- A navmesh file if the map doesn't already have or you edited it

### 1) Creating your addon folder

This is probably easy for many who has done it before. Basically you would just go to `/garrysmod/addons` and create a new folder by any name there.

(Picture coming)

__The folder needs the following:__
- Your config in `youraddon/lua/nz`
- If you have an edited navmesh file, that file in `youraddon/maps`
- An `addon.json` or `addon.txt` in the root folder of your addon `/youraddon`