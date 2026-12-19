# Tool Learning Log

## Tool: **Phaser**

## Project: **Shrilie party**

---

### 10/24/26:

- Before starting actually coding I was curious what It could actually do [Babylon](https://www.babylonjs.com/)
    - Babylon allows your idea of a video game or scene come to life using 3d and lighing
    - Babylon also allows you to have drawings and change them into 3d
    - Babylon also has a lot of texture and allows you to change whatever you want with an editor
- One challenge I had was actually setting everything up because I never used it
    - But in order to fix this I used google to helpe me
- In order to understand, I started with the basics. I used this webstie to help me [First Steps](https://doc.babylonjs.com/journey/theFirstStep)
    - the first thing i wanted to learn was how to use cameras
      here is the code I got

    ```js
    camera = new BABYLON.FreeCamera(
        'camera1',
        new BABYLON.Vector3(0, 5, -10),
        scene,
    )
    ```

    - What this is saying is that the cameca is a Free camera where you can move it. the numbers are where you first want to start.
    - `<canvas id="renderCanvas"></canvas>` This renders a starting canvas for your objects.
    - `const canvas = document.getElementById('renderCanvas')` this renders a canvas and allows it to be read in js

    ```js
    function createScene() {
        //scene
        const scene = new BABYLON.Scene(engine)
        //cam (there are different types)
        const camerca = new BABYLON.FreeCamera(
            'apple',
            new BABYLON.Vector3(0, 1, 0),
            scene,
        )
    }
    ```

    - What this code is saying is that it makes a scene work and the camera is created so its free to move but the camera starts from the top.
    - `'apple'` is the name of the camera were using

    ```js
    const light = new BABYLON.HemisphericLight(
        'light',
        new BABYLON.Vecotr3(0, 1, 0),
        scene,
    )
    ```

    - what this code is saying is that the light is called 'light' and it starts from the top view.

    ```js
    engine.runRenderLoop(() => {
    scene.render();}
    ```

    - This actually renders the code so you can see eveything.

    - this is the full code

```js
// canvas
const canvas = document.getElementById('renderCanvas')

// crate a babyLon js engine
const engine = new BABYLON.Engine(canvas, true)

function createScene() {
    //scene
    const scene = new BABYLON.Scene(engine)
    //cam (there are different types)
    const camerca = new BABYLON.FreeCamera(
        'apple',
        new BABYLON.Vector3(0, 0, 0),
        scene,
    )

    //light
    const light = new BABYLON.HemisphericLight(
        'light',
        new BABYLON.Vecotr3(0, 1, 0),
        scene,
    )

    return scene
}

// create our scene
const scene = createScene()

engine.runRenderLoop(() => {
    scene.render()
})
```

- In order to learn all of this I used [this video](https://youtu.be/eQH4273wy7w?is=jNAuGI6tOlqUNR9E). The video was really helpful when starting

### 11/8/26:

- in this learning log, im going to test out phaser. I heard it would be good for my project. maybe i'll like it.
- in order to start a new game in js you need to type

```js
const game = new Phaser.Game()
```

- this allows phaser to set up a background thats ready to launch your game. its the heart of our game. now we can add things.
- you can change ther color of the size of it
- in order to do that you have to assign any name to the background

```js
const apples67{
    scale:{
        width:#,
        height:#,
    },
    backgroundColor:any color you want,
}
const game = new Phaser.Game(apples67)

```

- what this code did is that we gave the const a name called apples67
    - then we can give it new properties like the height, color, ect.
- something else we can add is a scaler where it scales down or up the game and your things in the background

```js
const apples67{
   scale:{
   width:#,
   height:#,
    mode: Phaser.Scale.FIT,
 },
   backgroundColor:any color you want,
  }
const game = new Phaser.Game(apples67)
```

- this keeps our ratio the same as the screen \* I tried to make the box very small and i uses width 100 and height 53 this is how it looked
  ![eju](../images/tinker67.png)

- we can change the type or render we use by changing the type `type: Phaser.CANVAS` or `type: Phaser.WEBGL`
    - `type: Phaser.AUTO` just picks the best render your laptop can use.
- `scene,` is used in order to seperate things like a loading screen, a specific scene to connect everything together.
- you have to make a new file of your scene name and you can put things inside that file.
    - then you have to apply it back to your game background
    - ex

    ```js
    import{loading} from './scenes/loading.js';// this is where were getting our scene from

    const apple67 = { //name of our background
    type: Phaser.AUTO, // the type of render you want to use
    scene: loading,//the name of the scene your using
    scale: { // the propities of your background and scene
        width: 100,
        height:63,
        mode: Phaser.Scale.FIT, // this allows your scene to fit no matter the size of background
    },
    background.Color:'028af8'  // this is just a blue background
    }

    ```

    - this is an example of a full gamr scene
        - you can now add your sprites
        - your background you want to use

- How to render images? (important)
    - this is our scene that we assigned `loading`

    ```js
    export class loading extends Phaser.Scene {
        // this allows the other file to find this scene
        constructor() {
            super({
                key: `loading`, // this is now called loading
            })
        }
    }
    ```

    - there are 4 different methods of adding accets
        - `init()`
        - `preload()`
        - `create()`
        - `update()`
    - there are different ways to load different things
        - `this.load.image('background, (url)')`
            - background is the key
        - example by using my own words

    ```js
    preload(){
        this.load.image('loading','assets/loading.png')// the loading is the key and the assets/loading.png is out actual image/url
    }

    ```

    - this allows us to import new things like characters into the scene you want.

- a lot of these concepts are new but understanding them is easier then babylon.
- one question i still havr is can i make things 3d in this world and how can i make my own sprites?

- all of this can be found in [this video](https://youtu.be/PeQn9CmVIgM?is=IBaJ6hRbsTtz92tq)

### 11/20/26

- how do I actually add the images to my project?
    - you can use `create()` to actually load your images into your project.
    - heres an example

    ```js
    create(){
        this.add.image(0,0 'yourNameforImage')
    }

    ```

    - whats going on is that its adding your image to the cords and you gave a name to your image so you put the name back inside so the code can call it
    - 0,0 is the origin of your image so it might not fill it but there is a solution
    - if you want to know what numbers you should use for your position you can do

    ```js
    const gWidth = this.scale.width
    const gHeight = this.scale.height
    console.log(gWidth, gHeight)
    ```

    - This should tell you in the console the numbers. now you divide both by 2
    - In order to position the image with those numbers you do

    ```js
    bg.setPosition(gWidth / 2, gHeight / 2)
    ```

    - how it take the full screen of your scene
    - in order to set new position after putting full scene you can do `bg.setOrigin(0,0)`
    - you can do with any any image you want

- one problem that we have in 2d is that when a character or something overlaps something you dont. how do you fix that?
- Another problem is that the background covers your character. How do you fix that?
    - we can use scaling and depth
        - we can use `yourimagename.setDepth(2)`
            - what this is saying is that phaser will collect all the images with render 1 and then it will pick the images with render 2
            - then the images with render 2 will come out
        - scaling is when you reduce the width or height or increase it
            - we can use `yourimagename.setScale(2,2)`
                - whats going on is that your doubling both your given X and Y value of your image
                - you can use any numbers you want
- How do I flip the image the other way?
    - you can do this by using `imageName.flipX = true`
        - phaser flip the image across the x axis
    - you can use `imageName.flipY = true`
        - phaser flip image on the Y axis
- Here is everything I know right now

```js
const backGround={
    scale:{
        width:fill, // scene takes up full screen
        height:fill,
        mode: Phaser.Scale.FIT, //make sure it fits 
    }, 
backgroundColor: black // its black
}
const game = new Phaser.Game(backGround) // name of our background is backGround

// new file since i dont have any images made, I will make it up.
    preload(){
        this.load.image('image1','where you got it from')// its pre loading our image for us you can have multiple
        this.load.image('image2', ' where you got it from')
    }

    // now you actually want to put the images 
    create(){
        //first image
       const image1 = this.add.image(300, 200 'imageName')// this acually sets your image onto the scene (can have more then one image)
       image1.setScale(0.5,0.5)// this is 2x our orgional size
       yourimagename.setDepth(1) // this is more behind than image2 
       imageName.flipX = true // so it faces the other way from image2

        //second image
       const image2 = this.add.image(100,200 'imageName')
       image2.setScale(2,2)// this is doubling out orgional size
       yourimagename.setDepth(2) // this makes it so that this is on top
    }


```
* this is how its looking like right now 
* one question I still have is that how can we make it so that when we click up, down, left, or right, the character will be able to move? 
* Another question is how can we be able to move objects at random or a specific time when needed?
* Next thing im going to try it trying to learn how to make the images or characters move when i want to move it

[Here](https://youtu.be/PeQn9CmVIgM?is=IBaJ6hRbsTtz92tq) is the video I used to learn today. 


### LL3 11/24/26
*  How do i add keys?
    * you can use. 

```js
create{
this.keyW = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.W);
}
```
* what its doing is that its creating a input where someone clicked A. Then it assignes it to `this.keyA`
    * the we can use it with an if statement 
        * example 
    ```js
    update(){
        if(this.keyW.isDown){
            this.yourSpriteName.y -= 15
        }
    }
    ```
    * what this is doing is that its saying, "if the W key is down, then the sprite moves 15" 
* you can add more thne one key at a time by using a string 
    * here an example 
    ```js
    this.keys = this.input.keyboard.addKeys('P,H,A,S,E,R');
    ```
    * this allows you to add the keys P,H,A,S,E,R
    *  now you can do the same `if()` statements and give the keys different outputs
        * one way i could use it is to make the character move here is example code I made 

        ```js
        create(){
            this.keys = this.input.keyboard.addKeys('W,A,S,D')
        }
        update(){
            if(this.keys.W.isDown){
                this.yourSpriteName.y += -15
            }
            if(this.keys.A.isDown){
                this.yourSpriteName.x +=-15
            }
            if(this.keys.S.isDown){
                this.yourSpriteName.y += 15
            }
            if(this.keys.D.isDown){
                this.yourSpriteName.x += 15
            }
        }

        ```
        * this will allow your sprite to move because now you have keys that move it around. When you press W, it will go closer to 0 which is going up. the same logic can apply to the other keys. 
        * this will be very important when it comes to making the game


* you can rotate an object based on radians and angles and around the sprites origin point
    * you want to refence your spirte name and do `yourSpriteName.angle = 45` 
        * now its going to be 45 degrees 
    * you can you radians by refencing sprite again.
        * `yourSpriteName.rotation = Math.PI /4`
            * because a circle is 360 degrees, we divide it by 4 to get 90  degrees
    * you can also get a origin 
        * `yourSpriteName.setOrigin(0)`
    * you can also make it so that your character spins more then once by using `update()`
        * `update(){this.yourSpriteName.angle += 1}`
            * what this code is doing is that its adding one to the angle which always changes because you always have + 1 to the angle
        * `this.yourSpriteName.angle -= 1` 
            * this allows it to go counter clockwise
    * all of this will be important when I want animation 

* One question I have is how can I use a camera?
    * this is the next thing im going to try 


[Here is the website I used](https://phaser.io/oss/examples/v4.1.0/input/keyboard/view/add-key)

[Here is the video I used](https://youtu.be/PeQn9CmVIgM?is=IBaJ6hRbsTtz92tq)

## 12/05/26
* I want my project or background to follow my sprite where it goes. 
    * first you make a camera that is adjected to your image or how big your game will look. 
        * here is exampe code. 
        ```js
        this.cameras.main.setBounds(0, 0, 1920 * 2, 1080 * 2);
        ```
        * this allows your camera to on the size of your image 
        * now you need a sprite or character you want your camera to follow.
            * in order to actually make the camera follow the sprite you need to declare that your camera is actually following the sprite by using `startFollow` here is an example 
            ```js
            this.cameras.main.startFollow(this.player, true);
            ```
            * what this code is saying is that the camera name is `this.camera.main` and were telling it to start to follow `this.player` and made it always true. 
* Another thing i wanted to add is maybe effects to the camera to make it harder if the person wants hard. 
    * in order to add effects you need to name them first. 
      ```js 
      this.fadeCamera = this.cameras.add(405, 5, 390, 290);
      ``
    * this code is telling that `this.cameras.add(x,y,x,y,)`  is now called `this.fadeCamera`
    * now we actually need to give it the affect now. there are different effects you can add 
        * here are the code for the effects 
          ```js 
          this.fadeCamera.fade(2000);
          ```
            * fades for 2000 ms (2 seconds)
          ```js
          this.flashCamera.flash(1000);
          ```
            * this falshs the camera for 1 second duration
          ```js
          this.shakeCamera.shake(1000, 0.025);
          ```
            * this shakes the camera for 1000ms and it skaes once every 0.025ms
        * you can use if and loops if you want it to contuine for a specific amount of time
*  How do i make my sprite transparent? 
    * you need to make your sprite into an alpha in order to make it transparent 
        * what i mean by that is to assign it as alpha
        * here is an example 
          ```js
          const player = this.add.sprite(400, 300, 'bunny');

          player.alpha = 0.5;

          ```
          *  this makes it so that the player is half the transparency it was before. 
* you can add physics in your scene
    * you have to add this to your actual game. In the beginning where I learned how to make a background
    * you can add gravity which i will need in my project. 
        * example
           ```js
           var speedDown = 300;
           physics:{
            default:"arcade",
           arcade:{
            gravity:{y:speedDown}
            debug:true
            }
           },
           ```
           * what this code is saying is that were using the arcade physics that they have and we make the garvity 300. We use y because y is up and down so we use Y. Then we made it true and allows it to actually show
           
        * this is how you use physics but instead of gravity, you can use any physics phaser has
* how do i make a timer? 
    * we put all of this code in the constructor function of our scene
        * `this.timedEvent`
            * `this.timedEvent= this.time.delayedCall(3000,this.gameOver,[],this`
                * this allowes a delay in the timer and we coded it to call gameOver function 
        * `this.remainingTime`
            * allows us to use the block to see how much time is left in order to finsih the game
    * we put this code in the update
        * `this.remainingTime=this.timedEvent.getRemainingSeconds()`
            * this will give us the time remaining in seconfs until it rns out and then the gameOver function is used. 
        * `this.textTime.setText('Remaining Time: $(Math.round(this.remainingTime).toString()))`
    * this is what is triggured when our timer is over 
        * `gameOver(){console.log("Game over")//or whatever you want}`
            * this is because we said that when the time is over, it triggired gameOver. we can use this if the person doesnt finish the game in time
* one question i have is how can i add music to make it good on the ear?


[Here is webstie I used](https://phaser.io/oss/examples/v4.1.0/)

[Here is the video I used](https://youtu.be/0qtg-9M3peI?is=KTb4PH6glC36fwyK)

## 12/13/26
* How can I add music?
    * Its very simple. you can add your music by just loading it in like your images.
        * `this.load.audio("mySound", yourlink)`
            * you put this in your `preload()`
              * in order to actually use it you have to create a new name for the music and connect it to the music
                  * Example: `this.myMusic =  this.sound.add("mySound")`
                  * now in order to actually make it sound you have to do `.play`
                      * example: `this.myMusic.play()`
                  * if you want to pause it you have to use `.stop`
                      * example: `this.myMusic.stop()`
* How do I add particles to my element when something happens?
  * first you have to load the image of the particle you want to use just like any other image
    * now you have to make an emitter
      * you add it to your `create()` and you put this
        * Example:
  ```js
  this.emitter=this.add.particles(0,0,"theName",{
      speed:100, //(your verticle accerelation)
      gravityY:speedDown-200,
      scale:0.04,
      duration: 100,// how long until it stops
      emitting:false // in order to make it stop
  })

  ```
  * in order to make the effect follow the image or thing while its moving you have to use `.startFollow()` here is the full code
  ```js
  this.emitter.startFollow(this.playerName, this.playerName.width/2, this.playerName.height/2,true); //now it follows and is half the height of the object

  ```
* in order to make a ending screen game you have to make a function and make it so that if the person dies or they win, it pauses the game and it destroys the game. Here is example code
```js
gameOver(){
this.sys.game.destory(true)
if(this.point >=10){console.log("WINN")}else if{console.log("LOSE")}
}

```
* you need something to set off the game over which we did before. 
* one question I still have is how can I actually make characters?
* I plan to make characters or a background next time
* I also want to know how do I make a path for the monster to follow?

[Here is the video I used](https://youtu.be/0qtg-9M3peI?is=KTb4PH6glC36fwyK)

<!--
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
