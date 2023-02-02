## Ideas

- A dnd style character
- dropped in some environment
- forced to survive, build, defend
- combat, stat based
- tile based

---

## Art
 [See Tiles folder](https://github.com/MegaChuck64/Dungineer/tree/master/Platform_OpenGL/Content/Tiles)

- Sprites taken from http://pousse.rapiere.free.fr/tome/ 
- A million files put into /Platform/Content/Sprite folder
- I edit them and put them in /Platform/Content/Tiles folder which gets built using mgcb 

Here's some of the edited ones <br/>
![GnomeMage_32](https://user-images.githubusercontent.com/13451309/216220543-1146535e-acea-4dfc-ac2a-118ddcc106cb.png) <br/>
![ghost_32](https://user-images.githubusercontent.com/13451309/216220594-fbe26442-f29d-41d6-a02c-debd5b3523f6.png) <br/>
![trees_32](https://user-images.githubusercontent.com/13451309/216220619-f04c23e5-37b2-45e4-a0f2-cb5cee4648fc.png)

---

# Systems

## Tile System

### TileObject
Our base unit. Everything in the game world we see is a tile object. There are tile objects, and there is UI.
- Name
- Location
- Texture 
- Flags

Flags are a bit stupid right now. I just made them strings. Might be able to get away with it performance wise, but its dumb.

### Ground Tile
Only difference from TileObject is that we add a Speed Modifier to it. Ground tiles make up our map. We have a ground layer and an object layer. <br>
The idea with the SpeedMod is that it gets applied to a characters moveSpeed when they are moving on the tile. 

` var timeToTravelTile = tile.SpeedMod * character.MoveSpeed ` <br/>
Characters movespeed is in tiles Per tick (in our case tiles per second) <br/>
If characters movespeed was 1, but the tiles speed mod was 0.5f, it would take 2 ticks for the character to cross the tile <br/>
Think mud. or you make a ground tiles speed Mod = 2.2f for ice. <br/>








