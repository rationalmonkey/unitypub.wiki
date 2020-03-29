# Keith's Course Notes

Just capturing a mostly short set of notes from the Course.  My goal is to capture the kinda stuff I might like to remember, but don't want to rewatch the videos.  I'm not trying to completely replace the videos, but these notes might serve as help if you don't have or are skipping videos as well.

Even though these are my notes, feel free to clean them up or add your own.  Just please don't delete whole sections without covering the content somewhere ...

----

## Section 1

 * Mentioned Unity Collab feature (source control for projects via Unity)
 * Using 3D project type for 2.5d game

----

## Section 3

### Editor, Scene View and Gameobjects (Video 9-11)

Editor Panels
 * Scene View and Game View (middle tabs)
 * Heirarchy View (left)
 * Inspector View (right)
 * Project View (bottom)

Scene View Basics
 * f - focus on selected object
 * right click - pan and rotate
 * FPS Mode (right click and hold)
     * use WASD to move
     * can use mouse wheel to increase and decrease speed of movement

every game object has a Transform:
 * position
 * rotation
 * scale

selected object - default tool shows "anchor points" but is "move tool" / "translate tool"

move/translate tool -> position
rotate tool -> rotation
scale/stretch tool -> scale

Shortcuts (QWERTY)
	Q - hand
	W - move
	E - rotate
	R - scale
	T - rect
	Y - combo
	
hand tool
	when something is selected you can pan around it ...

anchor in top right
	change perspective using anchor tool
	enter/exit orthographic view by clicking center object

----

### Game Objects and Materials (Video 12)

Created an object (3d Cube)

Object Has
 * Transform (like all objects)
 * Mesh Filter (Cube)
 * Mesh Render
     * when turned off, object is invisible, not drawn, but still operating in the environment
 * Box Collider (didn't talk about)

Created a new "Materials" folder in the project view, top-level under "Assets" (sibling to "Scenes"

Created a "Material" child ... named "Cube_mat" (..._mat naming convention)

Set "Albedo" and used color wheel to set color

Applied material to object 
	using left click and drag from Materials folder into scene view
	or of course, using selection from game object properties
	
Created more objects and mats .

Set position of Main Camera to 0, 0, -10.
Set position of created objects to 0, 0, 0.

----

### Professional Layout (Video 13)

 * You can move and adjust behaviors of Unity UI panels
 * Don't forget you can reset by going back to the "Default" view (using the top-right drop-down)

 * Our layout (called "Professional Layout" in the video)
     * We changed to "Tall" view
     * then drug "Game" view below "Scene" view to show both at once (real time preview)
     * resized game view to align with project view (for clean look)
     * Changed project view from "2 column view" to "1 column view" (using "..." in top-right corner of panel
          * This allows seeing materials and scenes all at once
          * Doesn't have preview display in this mode ...
     * Saved (using top-right "layouts" drop-down) and named it "Professional Layout"
 * If building a vertical mobile app, would put game view side-by-side with scene instead ...

----

... Section 4+ ...
