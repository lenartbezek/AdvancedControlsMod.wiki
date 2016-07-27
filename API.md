This page documents the API exposed to Python script and other mods. Enables you to access connected controllers, their buttons and all defined input axes.

# Axes

* **_int_ GetNumAxes()**  
Returns the number of created input axes.

        AdvancedControls.GetNumAxes()

* **_[InputAxis](#inputaxis-class)_ GetAxis(_int_ i)**  
Returns reference to an axis at index `i` in an alphabetically ordered list. Returns None if out of range.

        axis = AdvancedControls.GetAxis(0)
        print axis.OutputValue

* **_[InputAxis](#inputaxis-class)_ GetAxis(_string_ name)**  
Returns reference to an axis with given name. Returns None if such axis is not found.

        axis = AdvancedControls.GetAxis("some axis")
        print axis.OutputValue
**Important note:**  
This is the preferred method of axis reference retrieval in [Custom Axis](https://github.com/lench4991/AdvancedControlsMod/wiki/Custom-Axis) code. By calling this function in initialization code, the mod recognizes which axes are linked and includes them in machine file for sharing.

### InputAxis class
Base axis class.

* **_string_ Name**  
Name of the axis.
* **_float_ InputValue**  
Raw axis input value.
* **_float_ OutputValue**  
Processed axis output value.
* **_bool_ Connected**  
Is associated controller connected. Always True if axis is not of controller type.
* **_bool_ Saveable**  
Is axis ready to be saved.
* **_AxisStatus_ Status**  
Current axis status. Only gives correct output if OK.  
AxisStatus enumerator:
    * OK = 0
    * NotFound = 1
    * Unavailable = 2
    * Disconnected = 3
    * NotRunning = 4
    * Error = 5
    * NoLink = 6

* **_AxisType_ Type**  
Type of the axis.  
AxisType enumerator:
    * Controller = 1
    * Custom = 4
    * Chain = 5
    * Mouse = 6
    * Key = 7

    ```python
    axis = AdvancedControls.GetAxis("example controller axis")
    if axis.Type == AxisType.Controller:
        print "This is a controller axis."
    ```

### ControllerAxis class
InputAxis derived class for controller based axes.

* **_float_ Sensitivity**   
* **_float_ Curvature**  
* **_float_ Deadzone**  
* **_float_ OffsetX**  
* **_float_ OffsetY**  
* **_bool_ Invert**  
* **_bool_ Smooth**  
* **_int_ Axis**  
Index of the controller axis.
* **_Guid_ GUID**  
GUID of the associated controller.
* **_float_ Process(float input)**  
Returns axis value for given input.

### KeyAxis class
Key axis class derived from the InputAxis.

* **_float_ Gravity**  
* **_float_ Sensitivity**  
* **_float_ Momentum**  
* **_bool_ Snap**  
* **_bool_ Raw**  
* **_[Button](#button-interface)_ PositiveBind**  
* **_[Button](#button-interface)_ NegativeBind**  

### MouseAxis class
* **_int_ Axis**
* **_float_ Center**  
* **_float_ Range** 

### CustomAxis class
Custom Python axis class. Inherits from InputAxis.

* **_string_ InitialisationCode**  
* **_string_ UpdateCode**  
* **_bool_ GlobalScope**  
* **_HashSet<string>_ LinkedAxes**  

### ChainAxis class
Chain axis class. Inherits from InputAxis.

* **_string_ SubAxis1**  
Name of the axis linked on the left.
* **_string_ SubAxis2**  
Name of the axis linked on the right.
* **_ChainMethod_ Method**  
Method of combining axes.  
ChainMethod enumerator:
    * Sum = 0
    * Subtract = 1
    * Average = 2
    * Multiply = 3
    * Maximum = 4
    * Minimum = 5

# Controllers

* **_int_ GetNumControllers()**  
Returns the number of currenctly connected joysticks or controllers.

        AdvancedControls.GetNumControllers()

* **_[Controller](#controller-class)_ GetController(_int_ i)**  
Returns reference to a controller at index `i` in a list, ordered by the order devices were connected. Returns None if index is out of range.

        controller = AdvancedControls.GetController(0)
        if controller:
            print controller.Name

* **_[Controller](#controller-class)_ GetController(_string_ guid)**  
Returns reference to a controller with given GUID. Returns None if no such controller is found.

        controller = AdvancedControls.GetController("3001047d-0000-0000-0000-504944564944")
        if controller:
            print controller.Name

### Controller class

* **_int_ Index**  
* **_string_ Name**  
* **_Guid_ GUID**  
* **_bool_ Connected**  
* **_bool_ IsGameController**  
* **_int_ NumAxes**  
* **_int_ NumBalls**  
* **_int_ NumHats**  
* **_int_ NumButtons**  
* **_List\<string\>_ AxisNames**  
* **_List\<string\>_ BallNames**  
* **_List\<string\>_ HatNames**  
* **_List\<string\>_ ButtonNames**  

* **_List\<[Button](#button-interface)\>_ Buttons**  
List of all buttons on this joystick. Includes all four states of each hat.
The count of these buttons is `NumButtons + 4 * NumHats`.

* **_float_ GetAxis(int i)**  
Returns the raw value of the `ith` axis in range from -1 to 1.

* **_float_ GetAxisSmooth(int i)**  
Returns the smoothed value of the `ith` axis in range from -1 to 1.

* **_void_ Dispose()**  
Disables this controller and clears up it's SDL handle. Called automatically on disconnect.

# Buttons

* **_[Button](#button-interface)_ CreateButtonFromKeycode(UnityEngine.KeyCode key)**  
Creates and returns a new button, mapped to a keyboard key.

    ```python
    axis = AdvancedControls.GetAxis("example standard axis")
    if axis.Type == AxisType.Standard or axis.Type == AxisType.Inertial:
        axis.PositiveBind = CreateButtonFromKeyCode(KeyCode.X)
    ```

### Button interface
Button interface that joystick buttons, hats and keyboard keys implement.

* **_string_ ID**  
Button identifier string used for saving and loading. Holds information about type, device, index and state.
* **_bool_ IsDown**  
Is button currently held down.
* **_bool_ Pressed**  
Has button been pressed on this frame.
* **_bool_ Released**  
Has button been released on this frame.
* **_float_ Value**  
Button value. Normally 1 or 0.
* **_string_ Name**  
Name of the button.
* **_bool_ Connected**  
Is the associated controller connected.