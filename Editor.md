This is the main page for showing you how to use the built-in "video editor" in Base! ヾ(≧▽≦\*)/
<br> Well alternatively you can watch the [video](https://www.youtube.com/watch?v=eyiE2MwoJxM) showing me using the editor.
# Getting started
The editor will be accessible through clicking the edit option when viewing scenario list!
![preview](editor/getting-started/img.png)
And then upon opening up you'll be greeted by a UI like this! Let's look at each one first!
![img.png](editor/getting-started/main-ui.png)

## Organize tabs
Of course the setup you have is not hardcoded, you can actually customize it how you want!<br>
![gif](editor/getting-started/organize.gif)
<br> To reset to the default view, just delete `base.imgui` file that will be saved in the same location you launch Base.

## Assets
Each scenario have different assets that can be imported and use so scenarios can be easily share later.<br>
![img.png](editor/getting-started/assets.png)<br>
Initially when first created a scenario you will see an empty list, from here you can import files to use in your scenario.
<br> Which you can choose to upload a folder or file, depends on you!
<br> ![img_1.png](editor/getting-started/img_1.png)<br>
Take for example here is me importing a bunch of images and a font, so I can use later!
<br>When you're choosing a file for a custom font or image, the same ui will show up so you can choose!
![img.png](editor/getting-started/img2.png)<br> For example here is me choosing a file for drawing an image on the screen.
<br><br>
With that, I think we're all set with assets.

## Objects and Actions
You might notice the objects/actions tab on the top right of the screen when first opening up the editor.
This will help you to add actions and objects to the scene.<br>
![img](editor/getting-started/img_2.png)![img](editor/getting-started/img_3.png)
<br> You can hover over them to show what they do, to add them to the scene just click on them,
and it will add it to the scene at where your timeline cursor currently at!<br>
<br>*A more in depth of what these objects do and how to use them will be at another sections*

## Timeline
This is the main timeline, where you can control it like a normal editor so not much to say here...
<br>![img](editor/getting-started/img_4.png)
There will be different tracks, where for example track 0 will be render last, which means it will
render on top of everything else. However, this track order will only matter to objects, if you are adding an actions
then you don't have to care what the track it put at since it won't be used anywhere...
- Note: The track id (0, 1, 2, 3, ....) will also be used when for example moving an object so the action know what object to target
when moving it.
- You can scroll up and down to show more tracks when your mouse cursor is at the track sections

You can press Ctrl + Scroll Up/Down to customize the time distance, here by default is 30 second<br>
However by scrolling you can customize the max/min distance, this could be used so objects/actions with
small time duration can be more visible.

### Navigating the timeline
You can press anywhere then the timeline cursor will move there, alternatively there are 4 more ways to move inside the timeline. <br>
- Using the time input, which you can see on the top left of the timeline tab, where you can input the time you want to move to.
- Holding left mouse button in the tracks sections, you can move the time backwards, the more you move to the left to hold, the faster
the time cursor will move backwards
<br>![img](editor/getting-started/img_5.png)<br>
- You can also hold left-click on the last right sections of the timeline to move it forward rapidly.
- By having your mouse cursor at the time sections (NOT THE TRACK SECTIONS) and scrolling your mouse you can easily navigate back and forth.

## Scenario View
This is the part where you can see the preview of the scenario you're editing at the time specify by the timeline cursor.
<br> Not much to say here, it just does what it has to do...
<br>![gif](editor/getting-started/scenario-preview.gif)

## Inspector 
This is where you can actually edit the values, like size or what image or the values of an action or object when you add them.
<br>![img](editor/getting-started/img_6.png)<br>
Like for example here you see some values meant for the `Preview` object, including position, title/subtitle and image (extra: render layer)
<br> Not much to say here, we will go more into depth in another section!

# Saving
<br>![img](editor/save/img.png)<br>
There is two type of save mode to choose;
- Json: This will save the scenario as a json file that you can somewhat read and easily edit values, but can be a bit large in size.
- Binary: Unreadable, basically just a bunch of 1 and 0 xD, however is lighter in size.

# Objects
Let's first go in depth of how the objects works!
<br>![img](editor/objects/img_7.png)

## Understanding the render system
So basically keep in mind that all objects that is render (so basically everything except `Sound` object) 
will have 2 thing to keep in mind:
- The position and size on the screen is **HARDCODED** to 16:9 ratio or to be more specific is **HARDCODED** to screen size 1920x1080
and then scale up and down accordingly, this means that you will have to treat the screen as such when
moving the object or scaling it.
- There will be render layer type, which is 3 type `Top`, `Above Dialogue`, `Behind Dialogue`, this will get priority over the track index
which means if the object on track 0 is `Behind Dialogue` and the one on track 1 is `Top` then the object on track 1 will still render on top of the
object on track 0 regardless of the order. Also do note that `Top` will in fact render on top of everything.

## Preview
This is basically the preview, which shows the scenario title, optional subtitle and optional background when the story first started you see in game.
There is nothing to say much here, so I'll just show you how it looks.
<br>![img](editor/objects/preview/img.png)<br>
<br>![img](editor/objects/preview/img_1.png)<br>
<br>![img](editor/objects/preview/img_2.png)<br>

## Emoticon
This is what the emoji and stuff that shows in game that express emotions in game. There are currently
a few missing that will be work on later, but you can play around with what currently here to see how it works.
<br>![img](editor/objects/img.png)<br>

## Sprite
This is a format that the game use to render characters (and animate them, it's not PNG xD), the only way to get
them is through extracting the game files, I have another repo that host them [here](https://github.com/oryxel1/Blue-Archive-Assets) if you don't want to download them yourself.
- Note: this will only support the spine version that whatever the game supports, which is normally the latest
stable version of spine. You can also download the skeleton viewer app to view the sprites and animation beforehand: https://en.esotericsoftware.com/spine-skeleton-viewer

This part is **important**, don't just import skeleton and atlas and that it, you will have to create a folder
that contains all the materials, (.skel, .atlas and the images that the sprite need) and THEN
import through `Upload folder` in `Assets` tab. And only AFTER THAT can you import the skeleton and atlas normally
through the `Inspector` tab.

## Image & Gif
It's just Image and Gif, just import it and go bruhhhhhh

## Text
This is an element that display well.... a Text! You can customize the font size using the slider inspector,
but you might notice something called a `Text Segment`, this is basically segment of text,
with each segment containing a text to display, unique font, colors, style....
You can use already existing segments or create a new one.
<br>![img](editor/objects/text/img.png)<br>
As you can see here there are multiple values, and it also allowing you to upload custom font!
You just have to mess around and find out, here is an example of how this could look.<br>
<br>![img](editor/objects/text/img_1.png)<br> 
Which you can see is very cool and customizable.

## Location Info
This is a simple popup like in game that shows the current "location".
<br>![img](editor/objects/img_1.png)

## Circle & Rectangle
This will just render a circle and rectangle, nothing to say here.

## Sound
This will play a sound.
<br>![img](editor/objects/img_2.png)<br>
There will be values like how long will it take to fade in/out. The max volume to play at
and also start position which is where to play the audio, at the middle of the audio or at the start?
<br> Also there will be `Sound Id` which is important if you want to forcefully stop the audio later using that id
or change the volume.

# Actions
## Animations
### Play Animation
This will play a pre-defined animations, currently doesn't support creating custom animation *yet* but soon will be.
<br>![img](editor/actions/animations/img.png)<br>
- Target Track: Choose element on that track to play animation.
- Animation Name: The name for the animation xD.
- Loop: Should this animation loop.

### Stop Animation
This will forcefully stop an animation even if it's looping, do note that this won't affect `Play Sprite Animation`
- Target Track: Choose element on that track to stop animation.
- Animation Name: What animation to stop.

### Play Sprite Animation
This will play an animation pre-defined by the [skeleton/spine](#sprite) you imported from before.
You can also stack multiple animations on top of each other using *layer*.
- Target Track: Choose element on that track to play animation.
- Layer: The layer to play the animation on
  - For example, most sprite in Blue Archive have an animation called `Idle_01` that make their Halo float and them hovering
  which you can put on layer 0, and then you can put another animation that makes for example their face smile in track 1.
  So that they can keep both animation instead of them cancelling each other out.
- Animation Name: The name for the animation xD.
- Mix Time (seconds): How long it take to lerp from the last animation.
- Loop: Should this animation loop, ideally yes.

## Dialogues
Dialogue related stuff, running actions like `Start/Add Dialogue` and also `Show Options` will stop the time running until it finishes playing
and the user choose a dialogue/click on it.

### Dialogue Index (IMPORTANT)
This is not an action but put here so you can understand what this is.
<br>
This will determine if the dialogue should play or not, this is used so different dialogues could show depending on for example which option you choose!
<br>For example if you're currently on dialogue index 1 and this dialogue index is 0 then the dialogue won't play since the index doesn't match.

### Start Dialogue
This will start playing a dialogue or multiples dialogue, which each dialogue is basically like [Text](#text) object,
but it also has a `Play Speed` values determining how fast the dialogue should play.
<br>![img](editor/actions/dialogues/img.png)<br>
Now onto other parts we got.
- Font Type: What kind of font should we use for the **Name** and **Association** part.
- Dialogue index: refer to [this section](#dialogue-index-important).
- Name: What name should this show.
- Association: What association should this show.
- Background: Should the gradient background render or not?
<br>![img](editor/actions/dialogues/img_4.png)<br>
<br>![img](editor/actions/dialogues/img_1_new.png)<br>
<br>![img](editor/actions/dialogues/img_5_new.png)<br>
<br>![img](editor/actions/dialogues/img_6_new.png)<br>
Note that the dialogue won't close unless you run [Close Dialogue](#close-dialogue).

### Add Dialogue
This is similar to start dialogue, but instead of starting a new one, it adds a dialogue onto an already playing
dialogue that got played using `Start Dialogue`, this can be used so that you can add another dialogue line
after the last one with a delay and not right after another like in L2D cutscene.

- New line: Should this dialogue start as a new line or add to currently existing one.

### Redirect Dialogue
Change [dialogue index](#dialogue-index-important) to a value you choose.

### Close Dialogue
Close any currently open dialogue.

### Show Options
This will show options so the user can choose. You can add like however you want.
<br>![img](editor/actions/dialogues/img_2.png)<br>
<br>![img](editor/actions/dialogues/img_3.png)<br>
You can also *redirect* the [dialogue index](#dialogue-index-important) depending on the options the player choose so that
different dialogue can be shown depending on the option like mentioned in [Start Dialogue](#start-dialogue).

### Close Options
Close any currently opening options, currently useless since it won't run until an option is chosen anyway.

## Objects
Some actions related to objects.
### Move Object
This move an object on the `Target Track` to a position you choose.
  <br>![img](editor/actions/objects/img.png)<br>
- Target Track: Choose object on that track to move.
- Duration: How long should this take to move the object to the target position.
- X/Y: The position to move to.
- Easing Mode: How the lerping should look, you just gotta play around with this to find out.

### Offset Object
Similar to [Move Object](#move-object) but always offset the object by specify value regardless of where the
position is, for example if the object is at (5, 5) and the offset is (5, 5), then it will render at (10, 10)

### Scale Object
This scale an object on the `Target Track` to a scaling you choose with customizable easing mode.
<br>![img](editor/actions/objects/img_1.png)<br>

### Pivot Object
The point where the object should rotate around if it's rotating, you can search google `Pivot Point Rotation` to see what this is.
- Note this is useless for `Sprite` object, it will always rotate around the center, will be fixed in the feature.
<br>![img](editor/actions/objects/img_2.png)<br>

### Rotate Object
This basically rotate an object around pre-defined pivot point, nothing to say here.
<br>![img](editor/actions/objects/img_3.png)<br>
- Target Track: Choose object on that track to rotate.
- Duration: How long should this take to rotate the object to the target rotation.
- X/Y/Z: The rotation to rotate to.
- Easing Mode: How the lerping should look, you just gotta play around with this to find out.

### Apply Effect
Applied an effect onto an object onto the target track.

#### Hologram
This will apply a hologram effect on top of an object
- Axis: X/Y determine the hologram effect strip render on the X axis or Y axis.
<br>![img](editor/actions/objects/effects/img.png)<br>
<br>![img](editor/actions/objects/effects/img_1.png)<br>

#### Rainbow
This will apply a rainbow effect on top of object
- Axis: X/Y determine the rainbow effect direction render on the X axis or Y axis.
- Distance: For eg: with a distance of 7.5F the color will be the same with x pos of 0 and 7500.
  The higher the distance the slower and smoother the color will change.
<br>![img](editor/actions/objects/effects/img_2.png)<br>

#### Blur
This will apply a blur effect on top of object
- Radius: The strength of the blur effect
  <br>![img](editor/actions/objects/effects/img_3.png)<br>

#### Outline
Render the object as outline instead of normally
- Radius: How big is the outline
<br>![img](editor/actions/objects/effects/img_4.png)<br>

### Remove Effect
Remove an effect that is being applied onto an object
- Target Track: Choose object on that track to remove an effect from.
- Effect Type: What type of effect to remove.

### Overlay Color
This will apply a color on top of an element, can be used for fading and allat.
- Target Track: Choose object on that track to apply overlay color.
- Fade Duration: How long it should take to fade to that color.
- Color: It's the color lol.
<br>![img](editor/actions/objects/img_4.png)<br>
<br>![img](editor/actions/objects/img_5.png)<br>

### Set Color
Very similar to `Overlay Color` but actually change the color of the object itself instead of just apply color overlay.
This could be used to make the object transparent and all that using the `Alpha` value.
<br>![img](editor/actions/objects/img_6.png)<br>

## Background
### Set Background
This set the background to a... background, with a fade duration if you want to xD.

### Clear Background
This clear any current background and can make it fade if you want to lol.

## Sounds
### Sound Volume
This change the sound volume
<br>![img](editor/actions/img.png)<br>

## Others
### Screen Color
This will render a color onto the entire screen on the render layer you choose, will always render behind objects on the same render layer.
<br>![img](editor/actions/others/img.png)<br>
This can be used for cool flashing scenes.
<br>![img](editor/actions/others/color.gif)<br>

### Lock Click
Ignore this for now.

### Show Buttons
This show/hide the `Auto` and `Menu` buttons that you see in scenario.
<br>![img](editor/actions/others/img_1.png)

