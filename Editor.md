This is the main page for showing you how to use the built-in "video editor" in Base! ヾ(≧▽≦\*)o
# Getting started
The editor will be accessible through clicking the edit option when viewing scenario list!
![preview](editor/img.png)
And then upon opening up you'll be greeted by a UI like this! Let's look at each one first!
![img.png](editor/main-ui.png)

## Organize tabs
Of course the setup you have is not hardcoded, you can actually customize it how you want!<br>
![gif](editor/organize.gif)
<br> To reset to the default view, just delete `base.imgui` file that will be saved in the same location you launch Base.

## Assets
Each scenario have different assets that can be imported and use so scenarios can be easily share later.<br>
![img.png](editor/assets.png)<br>
Initially when first created a scenario you will see an empty list, from here you can import files to use in your scenario.
<br> Which you can choose to upload a folder or file, depends on you!
<br> ![img_1.png](editor/img_1.png)<br>
Take for example here is me importing a bunch of images and a font, so I can use later!
<br>When you're choosing a file for a custom font or image, the same ui will show up so you can choose!
![img.png](editor/img2.png)<br> For example here is me choosing a file for drawing an image on the screen.
<br><br>
With that, I think we're all set with assets.

## Objects and Actions
You might notice the objects/actions tab on the top right of the screen when first opening up the editor.
This will help you to add actions and objects to the scene.
![img](editor/img_2.png)![img](editor/img_3.png)
<br> You can hover over them to show what they do, to add them to the scene just click on them,
and it will add it to the scene at where your timeline cursor currently at!<br>
<br>*A more in depth of what these objects do and how to use them will be at another sections*

## Timeline
This is the main timeline, where you can control it like a normal editor so not much to say here...
<br>![img](editor/img_4.png)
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
<br>![img](editor/img_5.png)<br>
- You can also hold left-click on the last right sections of the timeline to move it forward rapidly.
- By having your mouse cursor at the time sections (NOT THE TRACK SECTIONS) and scrolling your mouse you can easily navigate back and forth.

## Scenario View
This is the part where you can see the preview of the scenario you're editing at the time specify by the timeline cursor.
<br> Not much to say here, it just does what it has to do...
<br>![gif](editor/scenario-preview.gif)

## Inspector 
This is where you can actually edit the values, like size or what image or the values of an action or object when you add them.
<br>![img](editor/img_6.png)<br>
Like for example here you see some values meant for the `Preview` object, including position, title/subtitle and image (extra: render layer)
<br> Not much to say here, we will go more into depth in another section!