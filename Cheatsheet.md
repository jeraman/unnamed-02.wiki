![](https://github.com/jeraman/unnamed-02/blob/master/assets/interface-components.png)

This cheatsheet is organized according to the following structure:
* [State](#state);
* [Task](#task);
* [Connections](#connections);
* [Blackboard](#blackboard);
    * [Visible](#visible);
    * [Hidden](#hidden);
* [Tempo Window](#tempo-window);
* [UI Buttons](#ui-buttons).

# State
Abstract entity that represents one particular configuration of the keyboard. Possible functionalities include:

| Action | Required interaction |
| ------------- | ------------- |
| Add new state | Move the mouse to an empty position on canvas and press the "+" key. |
| Edit state name | Click on a state, and retype its name. |
| Move state | Drag the state using the mouse.|
| Remove state | Move the mouse to a state and press the "-" key. |

# Task
Individual action that can happen inside a state (e.g. sound generators, augmenters, effects). Tasks are manipulated as follows:

| Action | Required interaction |
| ------------- | ------------- |
| Add new task | Move the mouse to a state name and right click on it |
| Edit task | Click on a task. Different high level properties are available depending on the task type. |
| Remove task | Move the mouse to a task and press the "-" key. |

# Connections
A logical condition that—if met—leads to the transition from one state to another.

| Action | Required interaction |
| ------------- | ------------- |
| Add new connection | Right click on the initial state and drag the connection towards the destination state. |
| Edit connection | Click on a connection label and retype the new condition (needs to be a logical expression). |
| Change priority | Click on the number on the side of the connection label and chose the new priority. |
| Remove connection | Move the mouse to a connection label and press the "-" key. |

# Blackboard
A repository of memory values (i.e. variables) that can be used anywhere inside KeyStates. These can be either _visible_ or _hidden_.

## Visible
The visible blackboard variables are (in alphabetical order):

| Name | Description |
| ------------- | ------------- |
| bar | Current bar as shown in the tempo window. |
| beat| Current beat as shown in the tempo window. |
| key | Last note played on the musical keyboard. |
| keyPressed | Shows if there is any key down on the musical keyboard. |
| mouseX | x-axis position of the mouse cursor. |
| mouseY | y-axis position of the mouse cursor. |
| noteCount | Current note count as shown in the tempo window. |
| playing | Shows in musical terms what is being currently played on the keyboard (eg. a note? a chord?). |
| time | Shows how much time has been passed since play button has been pressed. |

## Hidden
The hidden blackboard variables are (in alphabetical order):

| Name | Description |
| ------------- | ------------- |
| from 'cc1' to 'cc12' | Stores values of MIDI control changes (CC) messages. |
| chord | Stores the last chord played on the musical keyboard. |
| interval | Stores the last interval played on the musical keyboard. |
| minutes |Shows how many minutes have passed since execution started (from 0 to 60). |
| mousePressed | Shows if any mouse button is currently down. |
| note | Stores the last note played on the musical keyboard. |
| pcKey | Last key to be pressed on the computer keyboard (not the musical keyboard). |
| pcKeyPressed | Shows if any key down on the computer keyboard (not the musical keyboard). |
| seconds | Shows how many seconds have passed since execution started (from 0 to 60). |

# Tempo Window
Provides tempo control for the user. Possible controls are:

| Name | Description |
| ------------- | ------------- |
| Time | Shows how much time has been passed since play button has been pressed (as in Blackboard's time). |
| Bar | Shows current note count, beat, and bar. |
| Signature | Allows users to change the time signature of the current patch. |
| BPM | Allows users to change the Beats Per Minute (BPM) of the current patch. |
| Metronome | Enables/disables the sound of a metronome. |
| keyReleased | Shows if there is all keys are released on the musical keyboard. |
| numKeyPresses | Stores how many keys are currently down on the musicla keyboard. |

# UI Buttons
Meta actions related to the flow of the state machine:

| Button | Description |
| ------------- | ------------- |
| Play | Executes the current state machine. |
| Stops| Stops the execution of the state machine. |
| Save | Saves the current state machine to a file. |
| Load | Loads a state machine from file. |