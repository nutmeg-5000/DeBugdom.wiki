This list is a work in progress.

For a quick overview, just compare these two - [Mac level 1](https://youtu.be/VPjpU1YhCCI?t=273) vs [Windows level 1](https://youtu.be/Vmp720kBLBU?t=47). The difference is astonishing.

## Rendering bugs
* Transparent textures
  * [Windows](https://i.imgur.com/4mSASPy.png) vs [Mac](https://i.imgur.com/FXzcVck.png)
* Skybox*
  * [Windows](https://i.imgur.com/Lk7R83d.png) vs [Mac](https://i.imgur.com/eCYxhuB.png)
* Ground texture mipmapping
  * Not present on Windows
* Particle effects
  * [Example](https://i.imgur.com/CfHRcFd.png)
* Use of NULL shaders
  * [Windows](https://i.imgur.com/3A98vWp.png) vs [Mac](https://i.imgur.com/5vFpVai.png)
* Darkened models*
  * e.g. Spider on the menu, ladybugs on save game screen
* Tile misalignment
  * [Example](https://i.imgur.com/RgFm1HQ.png)
* Grid pattern*
  * [Example](https://i.imgur.com/Lk7R83d.png)
* Lens flare
  * Not present on Windows
* Health bar color
  * [Windows](https://i.imgur.com/Lk7R83d.png) vs [Mac](https://i.imgur.com/FXzcVck.png)
* Top/bottom bar height
  * Mac: 62px top, 60px bottom; Windows: 62px top with bottom 2px covered, 60px bottom stretched to 62px

\*These appear to depend on hardware. They can be fixed with a wrapper like [GLDirect](https://sourceforge.net/projects/gldirect/), but this may result in severe frame drops (and breaks fog).

It appears they may be fixed with a newer version of Quesa, but the game breaks when trying to load some models (see [this thread](https://sourceforge.net/p/quesa/bugs/72/), by the actual porter himself!)

## Movement/control bugs
* Rolling physics
  * Something is so broken here
* Honey/lava hopping
  * Holding jump allows the player to hop on honey and lava, where they should sink
* Water taxi/dragonfly turn speed
  * Turn speed is much too fast on modern processors, likely tied to clock speed