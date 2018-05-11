This chapter will detail the development of the game with the library P5JS, the game development will be mentioned at this level plus the final chapter of these development overviews.

A **bibliography** is can be found at the end of this chapter.

# Choice of Platformers
After developing the sound engine we would be using for the game, we came across a tiny problem with our game. We originally envisioned with our proposal that it would be in the style of Super Mario Bros which is slow-paced enough to notice the change in music. However, one thing that became apparent to us is that the user wouldn't be able to feel the speed of the song since they would be in control with left, right and jump which means the tempo of the song might not match with the level.

![Imgur](https://i.imgur.com/CyH2AI9.png)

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
To briefly touch on it, we decided to use [pixelart](https://www.pixilart.com/draw) which is a browser-based painting program which creates pixel art. With this tool, we started creating assets for everything in the game since we wanted to create a specific style. We made sure that the assets were a high resolution, this is so that the game can scale to higher resolutions and look fine for the most part.

We did use placeholder images we found online for some of the earlier prototypes but the final version of this program contains all original pixel created assets. 

# Bugs, Bugs, and Bugs

Our early version of the game can be found here[here](http://igor.gold.ac.uk/~odime001/CreativeProjectYear1/EarlyPrototype/)

At this point of development, we had a complete game of sorts. It wasn't groundbreaking but it was functional at this point, it had a collision system, health, and even a coin system. However, from the limited testing of this prototype, there is a laundry list of problems that we found : 

- The character seems to be falling under the ground for no apparent reason
- Frame Skipping
- The player doesn't always die
- Collision issues
- Performance issues (almost a gigabyte of RAM during play)

![Imgur](https://i.imgur.com/nxgqAOA.jpg)

We managed to mostly fix most of these issues we experienced during our testing : 
- In order to fix the character falling under the ground bug, we simply noticed that our ground collision worked on a `==` basis so sometimes the velocity and gravity built up by the character falling would cause the character to just fall through, we fixed this by using `<` and `>` as reference points to fix the problem.
- Frame Skipping seemed to be caused by the ground bug, we think the frame skipping was another effect.
- The player not always dying was caused by using `==` instead of `>`, because of the values we used for damage and coins, we made two different values, 10 and 20. The problem occurred when you had 10 health left but you get hit by a 20 health point enemy, it would just end up going under the value.
- Collision issues seemed to be an ongoing theme of the game and we fixed some of them by adjusting the collision points of the sprites, however, due to the level generation according to sound it's really difficult to find collision bugs since each level will be slightly different for each user.
- Performance issues were caused not by the loading of things in the draw loop but an issue with the links to soundDesign.js. Because of the way we developed the js files, we made it so that the sound values are updating 60 times a second, now this matches with the gameplay `frameRate` which is 60 frames per second but the soundDesign.js functions where causing a lot of stress on the RAM because it was being added on top of the load. Now we could make the soundDesign.js functions work where they update once a second but it would look very unsmooth, we decided to create a variable called `frameBuffer` and create a loop that resets after 60 counts, and this would make it so that `soundDraw` would only execute 30 times a second which would result in the music processing to run at 30 frames per second and the game running at 60fps. It isn't as smooth but it's a worthy compromise since we cut a third of our memory usage with the method. 

# A quick word on AudioContext
As of **10/05/2018**, there was an update pushed to Google Chrome which made it so that music wouldn't autoplay without user interaction. This a very strange bug because even when the file is uploaded the program refuses to play the song. It seems to occur only on Chrome and more importantly, there doesn't seem to be a workaround as of yet but using Microsoft Edge and Firefox seems to not have this issue.

# Final tweaks
We made some final adjustments to the program when compared to prototype.
- We changed the static background and made it a changing color that reacts to the bass, using HSB color mode we've created a good looking background that makes the game more reactive.
- Added a weapon feature, which can take out enemies and you have to

# Bonus - Another use case
Code from SoundDesign.js was utilized in a slightly different way.

Oliver used the code from this project to work on a Generative Drawing project which was a recreation of the game of life, an early example of a cellular automaton, you can run a simulation of the original on [playgameoflife.com](https://playgameoflife.com/)

![Imgur](https://i.imgur.com/E6XK6En.png)

With this code, Oliver modified it and created the rules around the sound, an example of this can be found here : 
http://igor.gold.ac.uk/~odime001/Agameofsound/

# Bibliography : 
We used a lot of functions from P5.play and other sources : 
- P5play.molleindustria.org. (2018). Camera Reference. [online] Available at: http://p5play.molleindustria.org/docs/classes/Camera.html [Accessed 7 May 2018].
- P5play.molleindustria.org. (2018). Group Reference. [online] Available at: http://p5play.molleindustria.org/docs/classes/Group.html [Accessed 7 May 2018].
- P5play.molleindustria.org. (2018). Sprite Reference. [online] Available at: http://p5play.molleindustria.org/docs/classes/Sprite.html [Accessed 7 May 2018].