This project allows you to use analog joysticks connected to an Arduino board as a gaming controller, using Python.
The joystick values are read through the Arduino’s analog pins, and the corresponding keyboard keys (W, A, S, D) are simulated based on joystick movement.
The joystick gives two analog outputs:
VRX → Horizontal movement (X-axis)
VRY → Vertical movement (Y-axis)
These values are continuously read using Python and PyFirmata.
Depending on the analog readings:
Move up → press W
Move down → press S
Move left → press A
Move right → press D
When the joystick is at rest, the keys are released automatically.
