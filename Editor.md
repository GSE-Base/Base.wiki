This is the main page for showing you how to use the built-in "video editor" in Base! ヾ(≧▽≦\*)o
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
them is through extracting the game files, which I won't provide here (not yet) so you basically have to export it yourself.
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