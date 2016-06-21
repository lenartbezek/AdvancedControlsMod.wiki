This page documents the API exposed to Python script and other mods.

## Axes

* **_int_ GetNumAxes()**  
Returns the number of created input axes.

        AdvancedControls.GetNumAxes()

* **_InputAxis_ GetAxis(int i)**  
Returns reference to an axis at index `i` in a alphabetically ordered list. Returns None if out of range.

        axis = AdvancedControls.GetAxis(0)
        print axis.OutputValue

* **_InputAxis_ GetAxis(string name)**  
Returns reference to an axis with given name. Returns None if such axis is not found.

        axis = AdvancedControls.GetAxis(0)
        print axis.OutputValue

## Controllers

* **_int_ GetNumControllers()**  
Returns the number of currenctly connected joysticks or controllers.

        AdvancedControls.GetNumControllers()

* **_Controller_ GetController(int i)**  
Returns reference to a controller at index `i` in a list, ordered by the order devices were connected. Returns None if index is out of range.

* **_Controller_ GetController(string guid)**  
Returns reference to a controller with given GUID. Returns None if no such controller is found.