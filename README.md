# Arduino + Unity Physical-to-Virtual Interface
Real-time physical-to-virtual control loop where Arduino sensors drive a virtual vessel and mechanism in Unity.

![Arduino Unity Sensor Control Demo](images/arduino-unity-demo.gif)

- **Physical-to-virtual loop:** Mapped physical Arduino inputs (steering wheel and harpoon/trigger) to real-time movement and actions in a Unity 3D scene.
- **Calibration & signal mapping:** Normalized raw sensor ranges, scaled axes, and translated hardware values into virtual steering and launch parameters.
- **Deadzone filtering:** Suppressed neutral-position sensor jitter to prevent unintended drift in the virtual model.
- **Hardware/software integration:** Parsed serial input in C# and closed a low-latency real-time loop between microcontroller hardware and Unity.
