# Summary

This composable Kotlin function creates a simulated whiteboard, and all the details needed for the implementation of this project, including: 
## The ability for the user to:
 - draw on a canvas
 - change the colors of the pencil
 - erase lines they have already drawn
 - change the thickness of the lines that the pencil draws
 - save their drawing to their phone storage
 - reset the canvas from scratch

## Function-wide Variables:
 - currentColor (stores the color value that the user is currently drawing in)
 - lines (the list of lines that the user has drawn on the canvas)
 - brushsize (a float value that defines what size the pencil is)
 - isEraser (boolean value that describes whether the pencil is currently in 'erase' mode)
 - canDraw (boolean value that describes if the player can draw: if they can, the canvas will accept any lines made)
 - remainingTime (float value storing how much time the player has left to draw on the canvas)
 - countdown (displays the current time to the player)
 - userHasStarted (boolean value that determines whether the "start" button has been pressed already)
 - prompt (stores the prompt for later use)



## Buttons
 - Home: Uses the passed-in NavController to navigate back to the skeleton home screen of the app
 - Ready: Upon being clicked, starts the drawing timer. This sets both userHasStarted and canDraw to true, so the time starts and the canvas unlocks for the user.
- Reset: Completely clears the lines off the user's screen, meaning they can restart their drawing. 
- Save: Saves the drawing to the user's device
- Erase: Marks isEraser as true, allowing the player to erase their lines.


## Canvas
The canvas is a 400 by 400 space of screen that takes in the input of a player, and converts it into a line which is stored in the list of lines. Various pieces of information critical to the existence of a line are stored, such as the start, end, color, and brush size. 

