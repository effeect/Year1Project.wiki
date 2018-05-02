# Introduction
This chapter will detail the development and design choices we went with the soundDesign.js which is the sound engine that will power our game. There will be a lot of features and implementations that will be required and we also have to guarantee it will work with other javascript files since we are keeping the sound file and game file separate. 

A bilbiography of contents used with this can be found at the bottom.

# Reuse 
When it came to designing the sound element, we decided to reuse code that we already did in a graphics exercise, the example is box waves that react to the a song amplitude as the song progresses. The graphics code can be found [here](http://igor.gold.ac.uk/~odime001/CreativeProjectYear1/GraphicsExcercise/). Be warned that it's extremely buggy and we are borrowing code from this example to create our sound engine.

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
The lines of code might be enough to get the amplitude however the amplitude is only half of the story, we need to add frequency elements so stuff like drums would change elements in the game world like enemy speed, color and much more.

In order to achieve this, we had to create an FFT which puts the frequency of the songs into bins, this is an array and the array contains the amplitude of the bins. This means we could isolate certain noises such as drums and see how the song reacts.




The problem we found with this method of getting frequencies like this is that because all songs have different frequency arrangements. The good news is that P5 sound supports a function called [getEnergy](https://p5js.org/reference/#/p5.FFT/getEnergy) which allows for string values such as bass, mid and treble. We mapped these values from 0 to 100 in the soundDesign.js file but they can be remapped if needed.


