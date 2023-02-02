
### Shared Project instead of class library
This was because that's how monogames default template was made. <br>
Consider making this a class library.

---

### Reusable game library
There's alot of game specific stuff in BaseGame and BaseScreen that needs to be generalized. Stuff like screen size. <br>
We're doing a pseudo ECS system. Really need to figure that out. <br>

---

### Content Loading
We have to use MGCB pipeline because of fonts. Textures can easily be loaded from files, but fonts can't be. So the options as I see it if we were to replace it are:
* Create font texture files and our own text system
* Look into what the pipeline does and implement ourselves
* Use the SpriteFont constructor which is really long
* Look into lower level or 3rd party systems

Going to continue using it for now with intent to automate the process a bit more (i.e. tie into the project build)
<br/>
*Edit 2/1/23 - Textures can't be 'easily loaded' from files if we want it to remain cross platform, unless we used a library like ImageSharp...

