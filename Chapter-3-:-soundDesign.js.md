# Introduction
This chapter will detail the development and design choices we went with the soundDesign.js which is the sound engine that will power our game. There will be a lot of features and implementations that will be required and we also have to guarantee it will work with other javascript files since we are keeping the sound file and game file separate. 

A bibliography of contents used with this can be found at the bottom.

# Reuse 
When it came to designing the sound element, we decided to reuse code that we already did in a graphics exercise, the example is box waves that react to the song amplitude as the song progresses. The graphics code can be found [here](http://igor.gold.ac.uk/~odime001/CreativeProjectYear1/GraphicsExcercise/). Be warned that it's extremely buggy and we are borrowing code from this example to create our sound engine.

To be more extact, we are borrowing these lines of code : 

This one line from **preload function** : 
`sound = loadSound("sound.mp3")`

These lines from the **setup function** : 
`   amplitude = new p5.Amplitude();
    amplitude.setInput(sound);
    sound.play();
`

These lines frow the **draw function** : 
`level = amplitude.getLevel();`

When inputting these lines of code into a code editor, you will get the very basis of the program, all you need to do is reference the variable `level` in your code and your piece of art will react to the music. The value is between 0 and 1 so it might be a good idea to multiply the number or use the `map()` function to get the work done. All of these functions can be found in p5.sound

# Start of something new 
The lines of code might be enough to get the amplitude however the amplitude is only half of the story, we need to add frequency elements so stuff like drums would change elements in the game world like enemy speed, colour and much more.

In order to achieve this, we had to create an FFT which puts the frequency of the songs into bins, this is an array and the array contains the amplitude of the bins. This means we could isolate certain noises such as drums and see how the song reacts.

The problem we found with this method of getting frequencies like this is that because all songs have different frequency arrangements. The good news is that P5 sound supports a function called [getEnergy](https://p5js.org/reference/#/p5.FFT/getEnergy) which allows for string values such as bass, mid and treble. We mapped these values from 0 to 100 in the soundDesign.js file but they can be remapped if needed.

We then used code made available on the P5 sound reference and created a waveform example so we could see if the program was working. You can find a working version [here](http://igor.gold.ac.uk/~odime001/CreativeProjectYear1/PrototypeWithCrashing/).

![](https://i.imgur.com/GEL9WOM.png)

# Uploading Functionality
The hardest part of developing this program was the uploading functionality since it had to communicate with the HTML and the sketch.js file which will hold the game.

The good news is that P5js has a built-in function specifically for file uploading called [createFileInput](https://p5js.org/reference/#/p5/createFileInput) which allows for any file type to be inserted into JavaScript. This function is often used to display images in web browsers however what we wanted to do was to make it a home for music playback.

However, there is minimal if not none documentation on this method, the example found on the reference is for only images so it was difficult to figure out what the function would recognize. The good news is that through trial and error, we figured out that making the function recognize the term `audio`.

![Picture of Function](https://i.imgur.com/f2ww7MY.png)

The good news about this trial and error mishap is that the function supports a wide range of files. We did testing with MP3, WAV and FLAC files. This was a limited test but we were impressed, to say the least. There is only one problem with this sound engine.

# The preloading curse
Because of the way P5 sound processes sound, it has to go through the `preload` function or the sound will simply not play or be received by other functions and elements of the program. What made this more irritating is that the library has to load in the whole file, which takes a couple of seconds on our computers. 

This might not sound terrible but it might be a much bigger problem if the user is processing a FLAC file which can be very high in file size or the user's computer doesn't have enough performance it could be a wait. We will cover this more in testing later on.

Another issue we came across was the actual playback of the file. In the prototype which can be found [here](http://igor.gold.ac.uk/~odime001/CreativeProjectYear1/PrototypeWithCrashing/), initially made it so the user would click generally and the song would start. This had two flaws : 
1. There is no way to get a loading bar for the file in JavaScript to work which means the user will have no indication on how long the file will take.
2. The one that is extremely buggy and we couldn't fix was the fact that you could just spam the button that would play the song multiple times, creating a really really strange echo bug. And fun fact, if you click it more than 20 times, you can crash your entire web browser (not recommended).

We changed it so the file will just play as soon as the file as loaded. We did this by creating a boolean variable and when the song actually starts playing the condition is set to true and the song will only play once. The best part about this method is that the user can just change the song if they want to and the song will pause and play the new file which is loaded.

For test purposes, we decided to create a stripped down version of a program. This version of the program will serve as the canvas for the game we will be working on. This example is the latest version of SoundDesign.js, this can be utilized in many different ways but for our Creative Project, we will be creating a game!

![Final Prototype in Action](https://i.imgur.com/YpzdrLm.png)

Here is the [latest version](http://igor.gold.ac.uk/~odime001/CreativeProjectYear1/SoundDesignJsFinal/)

# Bibliography 
The references here are for websites we used to find functions and other features for our program : 
- p5.js.sound | reference. [online] Available at: https://p5js.org/reference/#/libraries/p5.sound [Accessed 8 May 2018].
- Shiffman, D. (2018). 17.1: Loading and Playing - p5.js Sound Tutorial. [online] YouTube. Available at: https://www.youtube.com/watch?v=Pn1g1wjxl_0 [Accessed 1 May 2018].


