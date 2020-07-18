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
 * 


## URP Pipeline Issues

## Project Settings (Edit|Project Settings)
 * The default .Net compatibility level is now .NET 4.x (not 3.5)
     * The setting is found under Player|Other Settings|Configuration
     * The setting can be changed to .NET Standard 2.0 (which you should use on all new projects whenever possible/compatible with your imported packages) - it yields better performance and more platform compatibility, but costs access to certain libraries on certain platforms.

## Scene Management
 * If you double-click scenes to open them they become "the" scene.
 * If you want to see multi-scenes at once, you drag the scene from the Project|Scenes folder to the Heirarchy window.
 * Also, you must manage the "active" scene

## Random Tidbits
 * When you want to "disable" an asset in a scene (for instance the Example Assets in the URP template), select it then look in the Inspector for the check-box in the top-left corner (to the left of the object's name)
