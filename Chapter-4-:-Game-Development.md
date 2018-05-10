This chapter will detail the development of the game with the library P5JS, the game development will be mentioned at this level plus the final chapter of these development overviews.

As usual, a bibliography is at the bottom of the page.

# Choice of Platformers
After developing the sound engine we would be using for the game, we came across a tiny problem with our game. We originally envisioned with our proposal that it would be in the style of Super Mario Bros which is slow-paced enough to notice the change in music. However, one thing that became apparent to us is that the user wouldn't be able to feel the speed of the song since they would be in control with left, right and jump which means the tempo of the song might not match with the level.

Picture of dinosaur game here

We found a solution to this problem and a rather basic one, a solution that you can find in your browser right now (if you are using Chrome). The dinosaur game which can be activated if you cannot get an internet connection showcases a way we could go about designing of this game. Instead of giving the player the right to move, just make them move constantly in one direction and make the player dodge the obstacles as they come along.

# Functions and functions
![Imgur](https://i.imgur.com/Plj0HJx.png)
There is a lot of custom functions we used that are available in P5.play that are integral to the javascript that we have written. It's worth quickly going over some of the techniques we used and why.

1. We assigned all our in-game sprites and assets to variables in the setup function, these commands are done in the setup so there are only executed once, saving performance in the long run.
![Imgur](https://i.imgur.com/6DLeC5h.png)
2. We used a function called `Group()`, a group acts as an array for sprites, this means you can group up sprites so that every coin in the world could collide with the player just in one line of code instead calling out every coin possible in the game.
![Imgur](https://i.imgur.com/TrkumoK.png)
3. `createSprite()` is an essential function that is evident throughout the program, the sprite is stored inside a variable and the sprite supports a multitude of functions such as `overlap` and `collide` which are both incredibly useful since we don't have to write the rules for collision for the sprite, the library does the heavy lifting for us!

# Art Style
To briefly touch on it, we decided to use a mix of images that Tamas created himself plus some basic images that fall under the creative commons license. A list of used assets can be found here.

# Bugs, Bugs and Bugs

Link to prototype

At this point of development, we had a complete game of sorts. It wasn't groundbreaking but it was functional at this point, it had a collision system, health and even a coin system. However from the limited testing of this prototype there is a laundry list of problems that we reported : 
- Character seems to be falling under the ground for no apparent reason
-  

We thought of an idea that we touched in our graphics module, using p5 filters as a way of making already existing assets change and react to our actions, there is a list of filters that can be found here : 
We also decided that it might a good idea making the background a little more simple but create a more reacting background. We also decided to create a little sun that would change when the treble levels in the song start to appear. 
