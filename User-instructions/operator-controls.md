# Operator controls
The operator controls allow the operator to control the Boccia ramp by using keyboard presses. 

| ![image](https://github.com/user-attachments/assets/096beb1e-0e0c-4125-9817-9301b421d1d7) |
| :---: |
| Fig. 1. Operator controls submenu |

1. Make sure that:
    1. A [serial connection](https://github.com/kirtonBCIlab/Boccia-T2S-controller/wiki/serial-connection) has been established
    2. The ramp has been calibrated.
2. The ramp can be moved by clicking on the arrows located to the left side of the panel, or by using they keyboard keys:
    ```
    W: Move elevation up
    S: Move elevation down
    A: Move rotation left
    D: Move rotation right
    ```
3. The elevation and rotation speed can be modified by moving the sliders on the right side of the panel.

## Notes
- That ramp will sweep the elevation and rotation movements for as long as they button or key is pressed. 
Once the limit of movement is reached, the motor will change direction and continue sweeping. 
For example:
    ```
    If the operator presses down, the elevation motor will go down. 
    Once the limit is reached, the elevation will move upwards until the limit is reached or the button is released.
    ```