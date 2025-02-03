# Serial connection
The first step in the Boccia T2S controller is to establish the serial connection to the physical ramp.

| ![image](https://github.com/user-attachments/assets/13e28d08-2572-4a20-8c25-bd3002f98918) |
| :---: |
| Fig. 1. Serial section submenu. |

1. Ensure that the black box controller is connected via USB to the PC.
2. Identify the COM port of the Boccia ramp:
    1. Open device manager (`Win + S` then search for "device manager").
    2. Expand the ports submenu
    3. Disconnect and connect the black box from the USB to identify the COM port ID.
3. Click on the COM port dropdown (Fig. 1.) and select the COM port identified in step 2.
4. Calibrate the ramp by selecting the `calibrate` dropdown for a `full` calibration, and clicking the `calibrate` button.
5. Wait for the ramp `release`, `rotation`, and `elevation` mechanisms to finish calibrating.


## Notes
- If the serial connection is lost, you **MUST** do a `full` ramp calibration.
- If one of the motors is not responding correctly, select the `calibrate` dropdown, 
change to the motor in question, and click the `calibrate` button again
