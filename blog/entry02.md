# Entry 2: Code for Freedom project
##### 12/18/26
## What was I doing while I was gone?
Since the last blog, For about 6 weeks I was working on learning new code from [Phaser](https://phaser.io/). Phaser is harder then I thought, but challenges in problems that I have been through has made me a better coder and student. Some things i have learned during the 6 weeks is all connected to my project because I intent to use it in some way to make my project better. The [learning log](../tool/learning-log.md) is where I saved my progress.

One thing I have learned is how to add music. Music does not sound important, but if I want my game to be attracting, I also want it to sound appealing to the ears. In order to actually add the audio that you want to use, you need to put this line of code in your `preload()`. `this.load.audio("nameYouWantToCallIt", theLink)`. Now that you have that, you need to actually have to use it. In order to do that you have to create a variable in order to hold the music. Here is an example,`this.myMusic =  this.sound.add("mySound")`. What this code is doing is that its looking for the sound called "mySound" and you put that sound into `this.myMusic`. Now you can finally use it, here is code to play your music. `this.myMusic.play()`. If you want to stop the msuic you use `.stop()` instead of play. 
Another thing I learned is how to add particles to objects. Here is the code of a particle while it follows a object.
```js
this.emitter=this.add.particles(0,0,"theName",{
      speed:100, //(your verticle accerelation)
      gravityY:speedDown-200,
      scale:0.04,
      duration: 100,// how long until it stops
      emitting:false // in order to make it stop
  })
this.emitter.startFollow(this.playerName, this.playerName.width/2, this.playerName.height/2,true); //now it follows and is half the height of the object
```



## Engineering Design Process



## Skills



[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)