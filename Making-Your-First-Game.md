Here is how to make your first HeliumJS game.  
(The finished product can be found [here](https://github.com/CalSch/HeliumJS/blob/master/examples/first-game.html))  
Let's start with the HTML, here's the base code:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Game</title>
    <link href="style.css" rel="stylesheet" type="text/css" />
    <script src="../lib/lib.js"></script>
</head>
<body>

</body>
</html>
```
When linking the script remember to put in the correct path to `lib.js`, or it wont work.  
  
Now lets add the canvas inside the body for the game to draw on:
```html
...
<body>
    <canvas id="gameScreen"></canvas>
</body>
...
```
In my example the canvas' id is `gameScreen`, but you can change it  to something else if you want, just remember it for later!  
  
Now lets make the script:
```html
<script>
let canvas=helium.Canvas(300,200,"gameScreen");
let game=helium.Game(canvas,60);
</script>
```
This will make a new Canvas object with the dimensions 300 x 200 (width x height), and the id set to `gameScreen` (if you have a different id for the canvas, then change this too).  
Next, it makes a Game object with the canvas we just defined, and a frame rate of 60fps.  
  
Now add the Camera:
```js
let camera=helium.Camera(0,0);

game.setCamera(camera);
```
This makes a Camera at position (0,0) and sets the game's active camera to it.  
  
Now add the player:
```js
let player=helium.Rectangle(40,30,20,20,"#ff0000");

game.addSprite(player)
```
This makes a Rectangle at position (40,30), the dimensions 20x20, and the color set to #ff0000 (red).  
**Note:** (40,30) is the center of the rectangle, not the top-left corner.  
  
Now lets make the game start:
```js
game.start()
```
Now the script should look like this:
```js
let canvas=helium.Canvas(300,200,"gameScreen");
let game=helium.Game(canvas,60);
let camera=helium.Camera(0,0);

let player=helium.Rectangle(40,30,20,20,"#ff0000");

game.addSprite(player);
game.setCamera(camera);

game.start();
```

This tutorial is incomplete, I'll get done with it soon :)