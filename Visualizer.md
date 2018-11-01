The visualizer offers many useful executing and debugging features.

The Arrow Keys control the cursor's location on the dashboard. The Spacebar will press the control.

## Controls
From left to right the controls are:  
**`√`**: edit mode (not implemented yet)  
**`⠆`**: half step. Run the program a half-step at a time by moving, executing, moving, etc.  
**`∙`**: full step. Execute and move.  
**`►`**: play: run the program automatically  
> this will bring up a speed-control to the left. By pressing Up or Down you can increase or decrease the delay between steps.  

**`■`**: stop: resets the program back to the start (mot implemented yet)  

----

![visualizer reference](https://raw.githubusercontent.com/torcado194/worm/master/images/visualizer.png)

## Visual features
In the reference image above, the following visual features can be seen:  
* **Output** at the top left  
* **Character and Cycle Count** at the top right  
* **Code** in the center  
* **Stack and Register** between the code and the dashboard. 
    * The Stack is in yellow and shows characters above its values where applicable. The register is in red below the stack.  
* **Dashboard** at the bottom  
    * **Pointer Position** at the far left of the dashboard
    * **Pointer Direction** next to that, with an arrow representation to the right