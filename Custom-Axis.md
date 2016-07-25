With Custom Axis, you can program your own axes with Python.

This axis requires full installation of [Lench Scripter Mod](http://forum.spiderlinggames.co.uk/index.php?threads/lench-scripter-mod-v2-0-3-besiege-v0-3.3003/) as it uses it's Python engine. Read it's documentation [here](https://github.com/lench4991/LenchScripterMod/wiki). All of the mod's functionality is also supported through ACM custom axes.

* **Initalisation code** gets run once when the axis code starts. In here, you should import modules, define variables and get references to other axes, controllers or blocks.

* **Update code** is run on every frame while the axis code is running. It must return a numeric value. In here, you should implement the axis logic.

* **Global scope** toggle determines whether the axis code will be run in global or local scope. In local scope, every axis has it's own variables, but you can still access other axes through the [AdvancedControls API](https://github.com/lench4991/AdvancedControlsMod/wiki/API). In global scope, all defined variables are shared with other global axes and the Python script, if you happen to be running one with Lench Scripter Mod.

The default example uses Sine function of time to calculate and return the axis value.

![Default example](http://i.imgur.com/54dzLrf.jpg)

Another example that takes the value of an existing axis and returns it's absolute value. Read more in [AdvancedControls API](https://github.com/lench4991/AdvancedControlsMod/wiki/API).

![API example](http://i.imgur.com/jtn2dil.jpg)

If you intend to share a machine with custom axis that uses the ACM API to read input from other axes, make sure to retrieve axis reference in initialization code like shown above. That way the mod can recognize the referenced axis and include it in machine file.

**Tips:**  
* You can access blocks with [`Besiege.GetBlock(...)`](https://github.com/lench4991/LenchScripterMod/wiki/Functions#blocks) and use them to automate your tasks, for example to automatically extend or retract landing gear when at a certain altitude.
* Use [`UnityEngine.Input`](https://docs.unity3d.com/ScriptReference/Input.html) to listen for key presses. For example:  

    ```python
    if Input.GetKey(KeyCode.LeftArrow):
        # do something if left arrow is down
    else:
        # do something else otherwise
    ```
* You can change axis tuning through [AdvancedControls API](https://github.com/lench4991/AdvancedControlsMod/wiki/API) if you need to. Use this with caution.