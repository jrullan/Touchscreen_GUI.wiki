Welcome to the Touchscreen_GUI wiki!

The purpose of the library is to enable the use of the Seeedstudio TouchShield v2.0 for HMI control applications. The library provides a subset of widgets that are useful to represent a system's status and interact with the system through several input widgets. 

The architecture of the library consists of one Canvas and several Widgets. The canvas provides the layout, orientation and positioning of widgets, and also monitors the Touchscreen for any touch events. The widgets can be classified as input widgets and output widgets. An input widget allows the user to enter a value or activate a function in the Arduino. The library provides two input widgets: Button and Numkey. The button widget activates a function in the Arduino sketch when a touch event is detected. The Numkey widget creates a numerical entry pad to enter a value. When the = sign is pressed a function in your Arduino sketch is invoked to allow you to use the value for whatever purpose.


