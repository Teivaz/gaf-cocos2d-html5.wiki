# GAF for cocos2d-js Tutorial
## Playing your animation

Now as we have animation converted we can play it using gaf.

The first thing you need to do is to include gaf:
- Navigate to your project folder and open file src/resource.js
- Locate `var res = {...` declaration and add names of your converted animation files:
```javascript
    ...
    love_gaf : "res/love_gaf.gaf",
    love_gaf_png : "res/love_gaf.png"
};
```
 Make sure all your resorce items are separated with comma, and the last one does not have a comma before the closing brace.

Now we need to write some code that will play this animation.
- Navigate to your project folder and open file src/app.js
- Find a line wich says `// 3. add your codes below...`
- Write the following code right after that line:
```javascript
    var myAsset = gaf.GAFAsset.create(res.love_gaf);
    var myAnimation = myAsset.createObjectAndRun();
    this.addChild(myAnimation, 100);
    myAnimation.setPosition(size.width / 2, size.height / 2);
```

We are all set up. Just run the application and enjoy the the animation created in Flash playing in the web page without using flash player.

## Tutorial explained
When the cocos2d-js application is started it will automatically preload all resources specified in the global array `g_resources`. In order to place our resources there we need to create a new field in variable `res` located in the file `src/resource.js` as all its values are automatically stored to the `g_resources` in the last last lines of the file `src/resource.js`. And this will give us one more advantage. When we need to refer to any resource's file name we can write `res.love_gaf` instead of `"res/love_gaf.gaf"`, this will remove all typos in the file names, and will not give us any headache if we want to rename it.
Now, when we have our resources preloaded by cocos2d we need create some sprites and stuff that will be drawn by cocos2d. 
```javasript
var myAsset = gaf.GAFAsset.create(res.love_gaf);
```
This creates so called `asset` that can produce any number of animations without duplicating unnecessary resources.
```javasript
var myAnimation = myAsset.createObjectAndRun();
```
This is how an animation is created. Function `createObjectAndRun()` will create new object inherited from `cc.Node` and will turn it on, so animation is automatically updated with specified framerate. Created animation has a set of child nodes which represent parts of the animation.
```javascript
this.addChild(myAnimation, 100);
```
This function will add the animation ass child so it will be drawn on the scene.
```javascript
myAnimation.setPosition(size.width / 2, size.height / 2);
```
Locate animation in the center of the screen.

## Possible issues
Animation is not displayed. Check the developers console for any error messages or warnings.