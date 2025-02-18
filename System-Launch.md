## **Safety**

* **Never operate the cart alone.**
* **Do not operate the cart unless you have received training in its use and demonstrated competence to an instructor.**
* **When the cart is moving, one person must be in position and prepared to perform an emergency stop, either by pressing the E-Stop button or by turning the key switch.**
* **When operating the cart, be aware of your surroundings and make sure not to inconvenience or endanger others.**
* **If the cart ever stops for any reason at all, whether it's a temporary stop for an obstacle, or a permanent stop due to bad localization health, it should always be assumed the cart may start moving at any time unless the key is off or manual control is enabled.**
* **Everyone in the cart should be ready to point out obstacles or unsafe conditions, it should not be assumed a safety driver or operator is aware of everything at all times.**

## Pre-Launch
1. Ensure that the key is in the park or neutral position.
2. Ensure that the power steering system is OFF and the Auto/Manual switch is set to Manual.
3. Power on the main board.
4. Turn on the power inverter. Small button on side.  You should hear a high-pitched beep.
5. Ensure all devices are connected including:
   - USB Hub:
       - DAC for Microphone and Speaker (USB)
       - Bose Soundlink (USB)
       - Touch Screen (USB)
   - Front Zed Camera (USB)
   - Passenger Zed Camera (USB)  
   - 3D Lidar (Ethernet Cable) : Make sure power is plugged into the velodyne board, and the ethernet cable from the board to the laptop.
   - HDMI Cable: Touch Screen Monitor should come to life
   - Laptop Power
6. Log into the laptop.
7. Launch the cart software: `source docker_files/run.sh`.
8. Localize the cart in RViz using the "2d Pose Estimate" plugin.
9. Put the user-interface in full-screen mode.

## Launch
1. Make sure that the safety driver is holding the stop switch, and that it is turned to "Manual".
2. Turn the cart key to "F".
3. **After making sure that no one is in contact with the steering wheel**, flip the switch to enable power steering.
4. Safety driver flips the hand-held switch to "Auto".
5. Operate the cart using the user interface.

## Shutting down
1. Return all switches to manual position.
2. Power off the main board.
3. Record any bugs, mechanical issues, or other relevant observations, in the **OperatorNotebook**: link available through Teams.
4. If you notice any problems that may result in a safety issue, contact an instructor.