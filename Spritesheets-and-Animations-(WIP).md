Spritesheets and Animations are new features added in v0.2  
Here's how to use them:  
## Spritesheets
Defenition: `helium.Spritesheet(<src>, <rows>, <cols>)`  
`<src>` is the URI to the image.  
`<rows>` is the number of rows (left to right).  
`<cols>` is the number of collums (top to bottom).

***
## Animations
Defenition: `helium.Animation(<spritesheet>, <framerate>, <x>, <y>)`  
`<spritesheet>` is the Spritesheet to use.  
`<framerate>` the frames per second.  
`<x>` and `<y>` are the position of the sprite.