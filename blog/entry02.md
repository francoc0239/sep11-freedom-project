# Entry 2: Code for Freedom project
##### 12/18/26
## What was I doing while I was gone?
Since the last blog, For about 6 weeks I was working on learning new code from [Phaser](https://phaser.io/). Phaser is harder then I thought, but challenges in problems that I have been through has made me a better coder and student. Some things i have learned during the 6 weeks is all connected to my project because I intent to use it in some way to make my project better. The [learning log](../tool/learning-log.md) is where I saved my progress.

One thing I have learned is how to add music. Music does not sound important, but if I want my game to be attracting, I also want it to sound appealing to the ears. In order to actually add the audio that you want to use, you need to put this line of code in your `preload()`. `this.load.audio("nameYouWantToCallIt", theLink)`. Now that you have that, you need to actually have to use it. In order to do that you have to create a variable in order to hold the music. Here is an example,`this.myMusic =  this.sound.add("mySound")`. What this code is doing is that its looking for the sound called "mySound" and you put that sound into `this.myMusic`. Now you can finally use it, here is code to play your music. `this.myMusic.play()`. If you want to stop the msuic you use `.stop()` instead of play. 

Another thing I learned is how to add particles to objects. Here is the code of a particle while it follows a object.
```js
//first part
this.emitter=this.add.particles(0,0,"theName",{
      speed:100, //(your verticle accerelation)
      gravityY:speedDown-200,
      scale:0.04,
      duration: 100,// how long until it stops
      emitting:false // in order to make it stop
  })
  //second part
this.emitter.startFollow(this.playerName, this.playerName.width/2, this.playerName.height/2,true); //now it follows and is half the height of the object
```
what the first part is doing is were creating a particle and giving it a name and we give the particle a speed, gravity to go down, the size, and how long it will last. We save all of this in `this.emitter`. Then in part 2, we make it so that `this.emitter`, starts to follow the object we want it to and we make it half the size of the object. In order to make it follow we use `.startFollow`. We also added true in the end because it makes it true until we tell it to stop or until the duration stops and it restarts. 

Another thing I learned while learing Phaser is how to create a timer. This is very important to my game because I plan to make levels and as you do harder, it decreases the amount of time you have. In order to start a timer, you need to make a actual timer. in order to do this you have to do `this.timedEvent= this.time.delayedCall(3000,this.gameOver,[],this)`. What thids code is doing is that its creating a delayed timer and when it runs out, it will call the gameOver function to run. We save all of this in `this.timedEvents`. Now we use `this.remainingTime` to see how much is left over to finish the game. Here is the new code, `this.remainingTime= this.timedEvent.getRemainingSeconds()`. The `getRemainingSeconds()` is used to find the remaining seconds needed. now we need it to actually show as text or else we wont see it. So we use `this.textTime.setText` and `toString`. Here is full code
```js
this.textTime.setText('Remaining Time:' $(Math.round(this.remainingTime).toString()))
```
Whats going on is that were setting the time to text using `this.textTime.setText` and we round `this.remainingTime` because thats the time we have left, and we turn that into a string in order for it to show. Here is how the full code should look
```js
this.timedEvent= this.time.delayedCall(3000,this.gameOver,[],this)// this is our actual time

this.remainingTime=this.timedEvent.getRemainingSeconds()  // this is our actual time but turn it into seconds and the remaining time left

this.textTime.setText('Remaining Time:' $(Math.round(this.remainingTime).toString())) // this is actually allowing the time to be shown at a rounded number. 
```
This is how we create the elements that are the most important part of my project. My Freedom project goal is to actually start to make the project as I feel like I have learned enough. I could learn more but I could do that while starting my project. I plan to make the sprites/ characters and actually start to make a background and code the characters. I want them to have a path and I will need to learn more about that later during winter break. 



## Engineering Design Process
Currently for my Engineering Design Process I am on part "Brainstorm possible solutions". This is because now that I have done my research, I can now use what I learned and start to make a prototype and create new characters and ideas for my game. I can now start a foundation to work on. I will need time for this becuse I still don't know how I want the background or anything to look like. So that is why I am planning to do this over winter break to give myself more time to learn more as I go on. I also need to spend time on the music because I am still not sure what to use. 


## Skills
One skill I have improved in is how to Google. [Google](https://www.google.com/) is a search engine where people can find things or resources to help them with a problem or question that they have. Google is really helpful because of that. The most important thing is actually knowing how to Google. If you dont know how to Google, then you won't be able to find the sources or solutions that you wanted. While trying to search for resources, I could not find any that connected to what I wanted or it was wrong. So In order to fix that, I used key words that would help Google get more specific. After that, I got the specific code examples I want to learn like how to use physics in Phaser. Another thing is looking at the end of your google search. This is because it could say ".edu" or ".com", or ".org". These really matter because these can tell you if they website is reliable or not. I used ".io" because I know that Phaser uses ".io" so I made sure it had ".io" or at least not ".com" because sometimes ".com" is not reliable. This is how I learned how to Google. 

Another skill that I have improved in is how to learn. This is because Phaser code is really different from what we have learned before. We learned about loops, conditionals, functions, arrays. But we ever never taught things like `.getRemainingSeconds()`. The things we learned about was the basics of JS which is really helpful when you want to make a webstie or game because they use all of these elements. The one problem is that we have to learn our tools our own way. So in order to do that I had to learn how to learn on my own. This is what the Freedom Project is all about, learning on your own. A few ways I leanred how to learn is by using videos, vidoes are really helpful when it comes to coding with code you dont know because it shows you what actually happens when the person uses the code. Another way is by tinkering, while learning how to use Phaser, I had to use JsBin in order to test out or try things on my own to see how I can use it for my project. If I did not understand what was going on I also used JsBin in order to help better understand why this piece of code is needed. This is how I learned how to learn. 


[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)