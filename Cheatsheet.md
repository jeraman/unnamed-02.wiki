This cheatsheet is organized according to the following structure:
* [State](#State);
* [Task](#Task);
* [Connections](#Connections);
* [Blackboard](#Blackboard);
* [Tempo Window](#Tempo-Window);
* [UI Buttons](#UI-Buttons).

These elements are represented in KeyState's interface as follows:

![](https://github.com/jeraman/unnamed-02/blob/master/assets/interface-components.png)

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

# UI Buttons
Meta actions related to the flow of the state machine:

| Button | Description |
| ------------- | ------------- |
| Play | Executes the current state machine. |
| Stops| Stops the execution of the state machine. |
| Save | Saves the current state machine to a file. |
| Load | Loads a state machine from file. |

# Blackboard
A repository of memory values (i.e. variables) that can be used anywhere inside KeyStates. 

The visible blackboard variables are (in alphabetical order):

| Name | Description |
| ------------- | ------------- |
| bar | Current bar as shown in the tempo window. |
| beat| Current beat as shown in the tempo window. |
| key | Last note played on the musical keyboard. |
| keyPressed | Shows if any key of the musical keyboard is currently down. |
| mouseX | x-axis position of the mouse cursor. |
| mouseY | y-axis position of the mouse cursor. |
| noteCount | Current note count as shown in the tempo window. |
| playing | Shows in musical terms what is being currently played on the keyboard (eg. a note? a chord?). |
| time | Shows how much time has been passed since play button has been pressed. |

The hidden blackboard variables are:

| Name | Description |
| ------------- | ------------- |
| bar | Current bar as shown in the tempo window. |
| beat| Current beat as shown in the tempo window. |
| key | Last note played on the musical keyboard. |
| keyPressed | Shows if any key of the musical keyboard is currently down. |
| mouseX | x-axis position of the mouse cursor. |
| mouseY | y-axis position of the mouse cursor. |
| noteCount | Current note count as shown in the tempo window. |
| playing | Shows in musical terms what is being currently played on the keyboard (eg. a note? a chord?). |
| time | Shows how much time has been passed since play button has been pressed. |

# Tempo Window
Provides tempo control for the user. Possible controls are:

| Name | Description |
| ------------- | ------------- |
| Time | Shows how much time has been passed since play button has been pressed (as in Blackboard's time). |
| Bar | Shows current note count, beat, and bar. |
| Signature | Allows users to change the time signature of the current patch. |
| BPM | Allows users to change the Beats Per Minute (BPM) of the current patch. |
| Metronome | Enables/disables the sound of a metronome. |