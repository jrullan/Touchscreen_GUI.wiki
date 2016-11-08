#Canvas

The **Canvas** is the main class responsible for drawing the **widgets** and for detecting the touch events on the screen. The canvas has a ***widgets*** collection where it stores a pointer to each widget added to the canvas. When an event is detected during the `scan()` method it calls the `widget.checkTouch(point)` method on every widget of the collection passing as an argument the **Point** where the event was detected. When the widget's checkTouch is called, if the coordinates of the point coincides with the coordinates of any ***hot spot*** within the widget's coordinates, then the widget calls its **`eventHandler`** function. This function is defined in the sketch and set during configuration by calling the widget's **`setEventHandler()`** function.

#Screens

The **Screen** object represents a screen or page of the application. The scren is a group of widgets that must be presented together when set as the **`canvas.currentScreen`** attribute. As such, the screen also has a ***widgets*** collection and takes on the responsibility of drawing the widgets and passing down the events detected by the canvas.