Now time to evaluate what we have so far, the project at this point is fully functional so this section we focus on the goals we are meant to achieve and some basic testing in order to **grab the bigger picture.**

There is no bibliography in this page.

# Have we achieved our goals?
If we were to look back at our main goals found in Chapter 2, I think it's fairly easy to say that we have passed all of those goals, the quality of the passing, however, is a different story.

# Goal 1: Does it run well on different web browsers 
While the sound engine was a success and the practicality of it being utilized in a different situation like music visualization or simply a way to source data in for any program. The preloading issue of the program is a problem and from some of the basic testing we did during development and now shows that the measuring of amplitude and frequency does take its toll on a modern PC, it's especially **RAM hungry.**

Even after some memory adjustments during the bug fixing phase, it's hard to fix it. We could give user's a way to choose framerate but do this mid-game does cause a frame skipping problem which affects the collision inside the game due to p5.plays collision system.

The game and the sound engine combine produce okay performance, after removing console.log functionality for debugging it seems that the program runs at 60fps just fine, even though the music is updating only 30 times a second to save performance. 

# Goal 2: Does the game showcase the sound?

Yes, the mix of the background color, generation of new items and other stuff makes it look like the game is reacting to the sound. However, the sound engine reacts differently to all songs so some levels can be much more varied and challenging than some other songs. Songs like _Enter Sandman_ by Metallica create a very structured and unique level whilst other songs like _Castle on the Hill_ by Ed Sheeran seems to generate a very flat level.

And whilst the game isn't perfect, we think the sound engine makes the level generation interesting enough that the user will continue to play and test out and they can modify any of the code if needed.

# How did the project go?
There were a lot of issues with making this program work, we both had limited experience with using p5.play and sound so we had to learn parts of the library and then utilize both into one program. The game we got, in the end, might not be the one we hoped it will be but p5.play is designed for games with minimal interaction, not massive platformers like we were planning to do. 

Development of the product was smooth though, both of us collaborating on Github was a great choice since we could keep up with what each other was doing. The GitHub page is public so you can check and contribute if you want (any suggestions are welcome).

Overall, we think we did pretty well but there are some improvements.

# What would you change the next time round?
Done more research into some of the libraries limitations. For insistence, we wanted to have the character speed be reactive to the song, however, p5play's camera system does not allow that which is a shame. 

We would also change the way we planned out the game since some of the additions to the game were quite last minute and more planning to the project would allow for a potentially better game. I think more planning, in general, could have made the project much easier to make and we would possibly have to deal with fewer bugs which took a long time to fix. 

I think we would have changed the proposal slightly so it was slightly more focused since we kind of took a different route on the game we originally envisioned due to p5.plays limitations as a game engine. 

Apart from that, that's all we would change. 

**Thanks for reading**
**Written by Oliver Dimes and Tamas Kiss** 

