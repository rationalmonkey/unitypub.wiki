See the KM Unity Gotchas for more camera notes ...

## Switching Between First Person and Third Person Cameras (example)

Assuming you already have a setup camera and input system for 1 of the methods (ie you have Third Person working already with camera and input).

 1. Duplicate the camera, rename the duplicate, attach it to the player object, and move it to be in front of the player at roughly eye level.
 2. In the input manager define a new button (perhaps "Change Camera" or whatever) and bind it to a key.
 3. Create the camera change C# script
     * Add GameObject properties for the 2 cameras (or more)
     * Add a variable to hold the currently selected camera mode (a simple in is fine)
     * Add code to detect when the "Change Camera" button has been pressed
         * change the camera mode value (when they are at the highest value, go to 0, else increment)
         * (important) start the coroutine method that will actually change the camera
     * The coroutine method should:
         * yield return new WaitForSeconds(SOME_VALUE_HERE); // example: 0.01f (1/100th of a second) is a good value to start with
         * then after time expires use SetActive(true) to turn on the new camera and SetActive(false) to turn off the old camera
 4. Create the camera change game object in the scene
     * create a new empty game object
     * add the C# script to it
     * attach the first and third person cameras to the object properties
 5. Test!
