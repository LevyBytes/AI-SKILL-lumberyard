# Working with the Input Component: Using a Lua Script for Input, Testing Your Input Events

<a id="source-using-a-lua-script-for-input"></a> <a id="source-testing-your-input-events"></a>

A Lua script can likewise be written to map onto your input events. For more about Lua, see [Writing Lua Scripts](../../scripting/lua/writing-lua-scripts.md).

**To add a Lua script for input**

1. In the **Perspective** viewport, select the entity.

1. In the **Entity Inspector**, click **Add Component**, and add the **[Lua Script](../../scripting/lua/lua-script.md)** component.

1. In the **Lua Script** component, specify a Lua script file like the following.
**Example Lua Script**

The Lua script below ties the **Event Name** `Action` to the `.inputbindings` file.

```
   local tutorial_input =
   {
   	Properties =
   	{
   	},
   }
   function tutorial_input:OnActivate()
   	self.Inputs = {}
   	
   	self.Inputs.OnPressed = function(_, value) 
   		TransformBus.Event.SetLocalScaleZ(self.entityId, 2.0)
   	end
   
   	self.Inputs.OnHeld = function (_, value) 
   		TransformBus.Event.RotateAroundLocalZ(self.entityId, 0.01)
   	end
   
   	self.Inputs.OnReleased = function (_, value) 
   		TransformBus.Event.SetLocalScaleZ(self.entityId, 1.0)
   	end
   	
   	self.InputNotificationBus = InputEventNotificationBus.Connect(
   		self.Inputs, InputEventNotificationId("Action")
   	)	
   	
   end
   
   function
   tutorial_input:OnDeactivate()
   	self.InputNotificationBus:Disconnect()
   end
   
   return tutorial_input
```

### Testing Your Input Events

With the Script Canvas graph or Lua script in place, you can test your input events.

**To test your input events**

1. In the **Perspective** viewport, select your entity.

1. In the **Entity Inspector**, click **Add Component**, and add the **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)** component.

1. For **Mesh asset**, specify a mesh asset file. This gives your entity a shape. For example, you can specify the `lumberyard_version\dev\SamplesProject\Objects\Primitives\cube_001.cgf` file.

1. Press **Ctrl+G** to enter game mode.

1. Press the keyboard spacebar so that your entity rotates on the local z-axis.
**Example**

1. To exit gameplay mode, press **Esc**

Prerequisites: [owning section or bus context](creating-an-input-to-event-binding-asset.md).
