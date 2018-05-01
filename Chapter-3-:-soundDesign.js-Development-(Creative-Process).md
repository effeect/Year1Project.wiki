# Introduction
This chapter will detail the development and design choices we went with the soundDesign.js which is the sound engine that will power our game. There will be a lot of features and implementations that will be required and we also have to guarantee it will work with other javascript files since we are keeping the sound file and game file separate. 

# Reuse 
When it came to designing the sound element, we decided to reuse code that we already did in a graphics exercise, the example which can be found here is box waves that react to the songs amplitude as the song progresses.

![](https://i.gyazo.com/e419a9abcf3741edcbad761374d91fd1)

However the amplitude is only half of the story, we needed to add Frequency elements so stuff like drums would change elements in the game world like enemy speed. 