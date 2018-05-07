Now time to evaluate what we have so far, the project at this point is fully functional so this section we focus on the goals we are meant to achieve and some basic testing in order to grab the bigger picture.

# Have we achieved our goals?
If we were to look back at our main goals found in Chapter 2, I think it's fairly easy to say that we have passed all of those goals, the quality of the passing, however, is a different story.

# Goal 1: Does it run well on different web browsers 
While the sound engine was a success and the practicality of it being utilised in a different situation like music visualisation or simply a way to source data in for any program. The preloading issue of the program is a problem and from some of the basic testing we did during development and now shows that the measuring of amplitude and frequency does take its toll on a modern PC, it's especially RAM hungry.

A way to fix this would be to downgrade how often the program is measuring the data because the sound engine uses the draw function for it's sketching, the draw function updates 60 times a second so an obvious solution would be just to cut it by half. This wouldn't affect the in-game framerate of the game since this will be a background task. However, this method of cutting down RAM usage may cause a perceived delay in objects reacting to music since the data will be updating as twice as less. A solution to this would to just cut the framerate in a game as well but 60 frames per second are much smoother and visually appealing to the eye. We will have to keep this in the program for now. 

Website for framerate : https://www.testufo.com/

# Goal 2 : Does the game showcase the sound?

# Testing
The testing machine for these tests was done on a laptop with an  
