![image](https://github.com/tbvns/GD3D/assets/69420062/fc587ec4-54dc-46af-89f5-bd3d836af486)


# What is this page ?
This page will explain what each button/field in the interface does.

# File
- Use animation :
    Uncheck if you want a single frame, a static image without animation
- Select OBJ (folder) :
    Select the OBJ folder/file
- Select MTL file :
    Select the MTL folder/file
# Settings
- Follow player : If the animation should follow the player on the X axis
- Use color : If color triggers should be placed
- Keyframe : If keyframe should be used instead of move trigger (move triggers are broken anyway)

# Status
Show various information about the status of the app
- Has obj (folder) : If the OBJ file/folder is selected
- Has mtl (folder) : If the MTL file/folder is selected
- Is gd open : if GD is open in the editor with the WSLiveEditor mod enabled

# Action
- Proceed : Proceed with the objects placement

# Camera
- Screen center : Place the center of the screen (for a screen of 1920/1080, it would be 980 and 540)
- Model scale : The scale of the model
- Screen position : The placement of the camera on the 3d environment (I think, I found the code and copy pasted it, even I have absolutely no idea what it does LMAO)
- View angle : Represent the angle of the camera (I think)

# Misc
## Frames
- Skip frame : Which frame should be skipped, if set to two, a frame will be placed every two frame
- FPS : The frame rate of the BLENDER animation, not the GD animation. Default to 24 on blender.

## Game
- Game Speed : The speed of the game. This one should be self-explanatory if you played the game.
- Starting group : The start point of group IDs, if set to two, every keyframe will use an ID superior to two.

## Optimization
- Optimize color : Reduce the amount of color trigger, may cause bugs
- Optimize gradient : Reduce the amount of gradient trigger, may cause bugs

## Other
- Place Delay : The amount of time to wait between two object placement. May prevent crashes or error