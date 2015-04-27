Welcome to the Touchscreen_GUI wiki!

The purpose of the library is to enable the use of the Seeedstudio TouchShield v2.0 for HMI control applications. The library provides a subset of widgets that are useful to represent a system's status and interact with the system through several input widgets. 

The architecture of the library consists of one Canvas and several Widgets. The canvas provides the layout, orientation and positioning of widgets, and also monitors the Touchscreen for any touch events. The following figure shows an example of the capabilities of the library.

![Example 1](http://i1181.photobucket.com/albums/x437/jerullan/touchscreen_gui/example1_zpsx5rzp4px.png)

This is another example.

![Example 2](http://i1181.photobucket.com/albums/x437/jerullan/touchscreen_gui/example2_zpscdvnpjw4.png)

The widgets can be classified as input widgets and output widgets. An input widget allows the user to enter a value or activate a function in the Arduino. 

## Input Widgets
The library provides two input widgets: Button and Numkey. 

**Button**

The button widget activates a function in the Arduino sketch when a touch event is detected. 

**Numkey**

The Numkey widget creates a numerical entry pad to enter a value. When the = sign is pressed a function in your Arduino sketch is invoked to allow you to use the value for whatever purpose.

## Output Widgets
The library provides three output widgets: Display, Dial and Gauge. 

**Display** 

The Display widget is used to show a value or a text on the Canvas. 

**Dial**

The Dial widget is used to show a value in relation with a scale. It also provides configurable limits to determine whether the current value is above or below some threshold. These limits are Low limit, Setpoint, High limit. The Low and Hi limits are configured by providing a value and a desired color for the bezel of the Dial. 

**Gauge**

The Gauge is similar to the dial but draws a vertical bar instead. It also has configurable limits and a scale. The bar color changes depending on the relation of the current value with regards to the Low and Hi limits.