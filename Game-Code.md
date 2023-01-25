### Game specific code
This is our game. We use the engine to write the game here. Then we create an instance of the game on our platform. Most code changes happen here.

---

### Screens
Screens are like scenes in unity. Or Rooms in game maker. Or blueprints or whatever. Levels. Pages. Windows. <br>
This is just for organization purposes really. And monogame.extended gives us nice screen transitions

---

### Entity
Entities are like gameobjects in unity. Or really they are more like components. If you look on the engine page, you'll see that I mention that the ECS idea isn't fully fleshed out. 

---

### Data Files and Tile Loading
I'm calling these data files for now? <br>
Right now we have 3 types:

* .character
* .weapon
* .tile. 

This was intended to allow for random item and character creation <br>
It's a format I made up
* name: value;value2;value3
* Ex. 'Description: a stupid regular human person; a brilliant not so regular human person'

The idea being that we pick a random semi-colon separated value when building our item <br>
Right now we are not seeding our RNG so we are just getting the first option <br>
The Flags field is really stupid <br>
The whole inheritance structure of tiles and tile objects is stupid <br>

