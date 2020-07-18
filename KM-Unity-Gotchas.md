A simple page to put little things that tripped me up, and how to solve them.

First a note on environment.  Unless otherwise stated all of these issues occurred on:
 * Unity 2019.4.x
 * Universal Render Pipeline (URP).
I am also using DOTS and Terrain Tools preview packages, but I will mention issues that seem related to those directly.

## Package Problems
 * The first time I imported Terrain Tools into a project, it didn't add the menu entry Window|Terrain.
     * When I started a new project and tried again everything worked as expected.
     * Note:  When I created a "Terrain" object in the original failed case ... it didn't have the brush stroke settings in the inspector either.

## Editor Changes
 * I had noticed some differences in my 2019.4 UI compared to some videos made using Unity 2018 and 2017, but I cannot remember them at the moment ... I'll try to add them if they come up again.
 * The Terrain Tool editor has changes since early versions (see Texture Tool|Painting Textures below)

## URP Pipeline Issues
 * When I imported Space Robot Kyle from the asset store, and dragged him into the scene, he was completely purple with no textures or shading.
     * Turns out you have to "upgrade" his materials to URP (see next item).
 * Many non-URP assets need to have their material "upgraded" to be URP materials.
     * It is located in the menu under Edit|Pipeline|Universal Render Pipeline
     * This is a built-in feature and works very simply.

## Lighting
 * I see many many many mentions of turning off automatic light generation, to do this:
     * Open the Lighting widget using the menu Window|Rendering|Lighting Settings
     * At the bottom of the panel is a check-box "Auto Generate" next to a drop-down set to "Generate Lighting".
     * Uncheck the "Auto Generate" check-box

## Project Settings (Edit|Project Settings)
 * The default .Net compatibility level is now .NET 4.x (not 3.5)
     * The setting is found under Player|Other Settings|Configuration
     * The setting can be changed to .NET Standard 2.0 (which you should use on all new projects whenever possible/compatible with your imported packages) - it yields better performance and more platform compatibility, but costs access to certain libraries on certain platforms.

## Scene Management
 * If you double-click scenes to open them they become "the" scene.
 * If you want to see multi-scenes at once, you drag the scene from the Project|Scenes folder to the Heirarchy window.
 * Also, you must manage the "active" scene

## Cameras
 * If you want to align your scene camera to match what you have in your view you can (from internet answer):
     * Select your game camera object in the hierarchy, and use GameObject > Align View To Selected from the Unity Editor Menu (Control + Shift + F)
     * However that only takes care of alignment, your scene view might still look different due to Projection Size, clipping planes, etc.
 * Creating multiple cameras is cool ... and can be swapped between programmatically ...
     * However I haven't figured out how to change the "default" camera using the Unity editor (if you know this let me know)

## Terrain Tool
 * I'd write some details I learned about using the terrain brush, once I can figure out how to get back into terrain editing and have access to it again ... Found it:
     * When you select the terrain (expand the Terrain Group and select the actual Terrain item)
     * Under the "Terrain" section is a toolbar with 5 icons ... Create Neighbor Terrains | Paint Terrain | Paint Trees | Paint Details | Terrain Settings

### Painting Terrain
 * I've used "Raise or Lower Terrain" (in the first drop-down)
     * Under the Brush Stroke, a high strength makes it make huge mountains too fast ... I changed to about 0.2
     * Brush size 25 worked well by itself, 50 worked well with Spacing and Scatter (see below)
     * Without Brush Spacing, as you move your cursor the land gets higher because it is next to (starting from) higher land ...
     * Without Brush Scatter, it creates lines as you move ...
     * With a setting of "Soft Brush" (builtin_brush_2), Brush Size 50, Brush Spacing 20, Brush Scatter 15 - I was able to make a simple hilly terrain base easily.  With the Size and Spacing but no scatter I am able to make more specific hills and mounds easily.  With 0 spacing and 0 scatter I found the tool useless except when moving or clicking very fast.

### Painting Textures (using Layers)
The Terrain Tool editor has changes since early versions, notably there isn't an "Edit Texture" button, but instead you have to manage "Layers" which have that information (and more) in them.  I'm sure I don't understand most of it yet, but here's the first thing I've learned to get my metalic ground working (using "Yughues Free PBR Metal Plates"):
 * Select your terrain in the inspector, select "Paint Terrain" and then "Paint Texture"
 * Expand the "Layers" section below "Stroke" and "Material"
 * You will need to Add Layer to the Layer Palette.  Add Layer lets you pick from known Terrain Tool layers, while Create New Layer lets you build terrain tool layers out of parts (like texture and normal maps...)
 * The top-most layer in the Layer Palette seems to be what is used by the terrain surface ...
 * Once you select a layer you can expand the "Layer Properties" section to edit the Diffuse, Normal Map and Mask Map (and some other settings)
 * I found that I don't actual know what "should" go in each of these because I achieved many very interesting effects by changes what when where.  For instance putting a diffuse map texture in the mask map lead to a neat non-metallic look.  While putting some "shinyness" textures in the diffuse map lead to very very specular metallic surfaces.  
 * I achieved a metallic and not too specular look by placing the diffuse texture as diffuse, the normal map as the normal map, but then placing the normal map again as the mask map.
 * Increasing the normal scale make the height/shadow effects much more pronounced which can be cool for certain goals.

## Random Tidbits
 * Disable Game Objets - When you want to "disable" an asset in a scene (for instance the Example Assets in the URP template), select it then look in the Inspector for the check-box in the top-left corner (to the left of the object's name)
 * Copy Component Values - When using the inspector you can use "Copy Component" from  the "..." menu and then on another component in the "..." menu you will find "Past Component Values" ... very useful to move things to the same places, or whatever.
 * Don't forget that changes you make in Play mode will be lost when you stop the game.  So use this to make your play mode color more noticeable so you don't loose your work:  https://whitepotstudios.com/blog/unity-tip-play-mode-tint/