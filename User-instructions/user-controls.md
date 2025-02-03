# User controls
The user controls allow the user to control the Boccia ramp by using commands from the T2S app

| ![image](https://github.com/user-attachments/assets/1fa05cb8-2eb0-43e3-aa7a-caec90afcd35)|
| :---: |
| Fig. 1. Operator controls submenu |

## Setup
During setup, make sure that:

1. The [T2S app](https://github.com/kirtonBCIlab/Think2Switch_Releases/releases) is running in **administrator mode** and the mental commands have been mapped to keys `1`, `2`, and `3`.
2. A [serial connection](https://github.com/kirtonBCIlab/Boccia-T2S-controller/wiki/serial-connection) has been established
3. The ramp has been calibrated.

## Mental commands
Once the user setup is done:

1. Activate the mental command to be used:
    ```
    1: Elevation up
    2: Rotation right
    3: Drop
    ```
2. Click on the Boccia T2S controller app to make it the active window.
3. Activate the command to begin the ramp movement.

## Notes
- When the mental command threshold is passed on the T2S app, the elevation or rotation mechanism will begin the sweeping movement.
The sweeping will continue until a second mental command is sent.
Once the limit of movement is reached, the motor will change direction and continue sweeping.  
For example:
    ```
    If the user activate the mental command 2 to activate rotation ramp.
    The rotation motor will go right. 
    Once the limit is reached, the rotation will move left until the limit is reached or another rotation command is sent.
    ```
- The `operator` can mimic the T2S mental commands by pressing the corresponding key on the keyboard (i.e., `1`, `2`, or `3`) or by pressing the buttons on the right side of the panel.