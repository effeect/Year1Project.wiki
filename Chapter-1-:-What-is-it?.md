**The song game** is a platformer powered by the music files you can input into the program. It’s a P5JS based program with the additional libraries, P5.dom, P5.play and P5.sound. With all these elements together, you can input any music file (MP3, WAV or FLAC) and play a level that reacts to the elements of the songs.

# Development
In terms of development, we split up the program into two separate files. One of them called soundDesign.js, which is the sound engine which processes the file and gives out an output. The second one is a sketch which contains our game code which is powered by the p5.play library. The beauty of this is that if someone only wanted to use the sound engine or the game code, it's possible.


