Welcome to the ActLikeIt wiki!

I'm Raz, and I made this heap of garbage.

# How do?
For the absolute bare-bones to make your own act, you need 2 things.
1. The dungeon backdrop (called a scene)
2. The dungeon class
So... let's get to it.

# Making a scene (in the good way)
A scene is a class extended from com.megacrit.cardcrawl.scenes.AbstractScene.
It has 1 constructor that accepts a filepath to a Texture Atlas. A texture atlas is merely a file that carries some information about other imagefiles in raw textform. An example taken from the basegame:
```
scene2.jpg
size: 2048,2048
format: RGBA8888
filter: Nearest,Nearest
repeat: none
campfire
  rotate: false
  xy: 2, 2
  size: 1920, 1136
  orig: 1920, 1136
  offset: 0, 0
  index: -1
```
This atlas entry refers to an image called "scene2.jpg" in the same folder as the atlas file. The image is 2048x2048 pixels large.
One atlasregion is defined called "campfire" with the size 1920 x 1136 in the top left of the image (offset 0, 0).
To fullfill the requirements for an AbstractScene means the atlas needs at least a "bg", a "campfire", "mod/campfireGlow", "mod/campfireKindling" and "event" (these things are covered in AbstractScene's constructor).
For more complex things, refer to how other mods or the basegame use their extensions of AbstractScene.