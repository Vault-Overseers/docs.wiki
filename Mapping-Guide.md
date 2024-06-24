# Intro
This is the mapping guide for Nuclear14.

For reference, [here's](https://docs.spacestation14.com/en/space-station-14/mapping/guides/general-guide.html) the upstream mapping guide which I wrote. Sections that are useful to us are under workflow and are "Start Mapping", "Common Tools and Commands" and further down "Decals".

The main differences between mapping for SS14 and Nuclear14 are that we predominantly use our mapping server, so no setup is required for mappers and you can map together in multiplayer, and that we use planetmaps rather than space stations. More on that soon.

# Getting Started on the mapping server
1. Connect to the mapping server with the direct connect button in the launcher at this address: **ss14://game.nuclear14.com:1401**
2. Once in game hit the tilde key to open the console "`"(left of 1) and type `lsmaps`. This is the list maps command and will output a bunch of numbers usually 1 to 5 or more. These are the map IDs. Beside that number is the map name if it has one, whether it is initialised or paused and the number of grids / grid entity ID. We run this command to see if anyone is already mapping or has created a map to work on since the last time the server restarted.
3. We typically write a high number to map on like map 100, 200 etc, so if no such number exists, assume nobody is mapping and jump to step 4. If there is a high map number or you know someone is mapping, jump to step 5.
4. If nobody is mapping we can follow the [upstream start mapping guide](https://docs.spacestation14.com/en/space-station-14/mapping/guides/general-guide.html#start-mapping) by opening the console and typing `mapping 100 [filename.yml]`, which creates a new map on map ID 100 with our file name. For example `mapping 100 Maps/sunnyvale2-1.yml` would open the sunnyvale map on map 100. If map 100 is occupied, change that to 200. This should then teleport you to that map in mapping mode as an aghost.
5. If someone is already mapping, make sure to first run the `aghost` command in console to turn into an admin ghost. When mapping the map is paused and not initialised, so you can't move there as a player and shouldn't place mobs as they won't work or save. So always change to an aghost first, then teleport to that map either with the tpto command followed by a grid ID, through the admin menu in F7 > Objects > Right click the map or grid and teleport, or by using teh ghost warp to a warp point.
