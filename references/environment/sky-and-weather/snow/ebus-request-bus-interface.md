# Snow: EBus Request Bus Interface, Example Snow Component Request Bus

<a id="source-ebus-request-bus-interface"></a> <a id="source-example-snow-component-request-bus"></a>

The request functions below pair with the EBus interface so your game's other components can communicate. This EBus is how you talk to an entity that has a **Snow** component attached. It is reachable during both game time and editing, and you can get at it from C++, Lua, and the **Script Canvas** editor.

When you use them, each individual setter on this bus refreshes the snow simulation right away, which can carry a performance cost if you mean to change several parameters. To sidestep that, set many parameters together with GetSnowOptions and SetSnowOptions.

For further detail, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Enable | Turns snow effects on. | None | None | Yes |
| Disable | Turns snow effects off. | None | None | Yes |
| Toggle | Flips whether snow effects are on. | None | None | Yes |
| IsEnabled | Gives back `true` when snow effects are on. | None | Type: Boolean | Yes |
| SetRadius | Sets how far the snow surface reaches. | Type: Float | None | Yes |
| GetRadius | Gives back how far the snow surface reaches. | None | Type: Float | Yes |
| SetSnowAmount | Sets how much snow covers the surface. | Type: Float | None | Yes |
| GetSnowAmount | Gives back how much snow covers the surface. | None | Type: Float | Yes |
| SetFrostAmount | Sets how much frost covers the surface. | Type: Float | None | Yes |
| GetFrostAmount | Gives back how much frost covers the surface. | None | Type: Float | Yes |
| SetSurfaceFreezing | Sets how strong the surface freezing effect is. | Type: Float | None | Yes |
| GetSurfaceFreezing | Gives back how strong the surface freezing effect is. | None | Type: Float | Yes |
| SetSnowFlakeCount | Sets how many snowflakes get created. | Type: `AZ::u32` | None | Yes |
| GetSnowFlakeCount | Gives back how many snowflakes get created. | None | Type: `AZ::u32` | Yes |
| SetSnowFlakeSize | Sets the size of created snowflakes. | Type: Float | None | Yes |
| GetSnowFlakeSize | Gives back the size of created snowflakes. | None | Type: Float | Yes |
| SetSnowFlakeBrightness | Sets how bright the snowflakes are. | Type: Float | None | Yes |
| GetSnowFlakeBrightness | Gives back how bright the snowflakes are. | None | Type: Float | Yes |
| SetSnowFlakeGravityScale | Sets the scale put on the gravity acting on the snowflakes. | Type: Float | None | Yes |
| GetSnowFlakeGravityScale | Gives back the scale put on the gravity acting on the snowflakes. | None | Type: Float | Yes |
| SetSnowFallWindScale | Sets the scale put on the wind acting on the snowflakes. | Type: Float | None | Yes |
| GetSnowFallWindScale | Gives back the scale put on the wind acting on the snowflakes. | None | Type: Float | Yes |
| SetSnowFallTurbulence | Sets the turbulence applied to the snowflakes. | Type: Float | None | Yes |
| GetSnowFallTurbulence | Gives back the turbulence applied to the snowflakes. | None | Type: Float | Yes |
| SetSnowFallTurbulenceFreq | Sets the turbulence frequency applied to the snowflakes. | Type: Float | None | Yes |
| GetSnowFallTurbulenceFreq | Gives back the turbulence frequency applied to the snowflakes. | None | Type: Float | Yes |
| SetSnowOptions | Sets every option for the **Snow** component at once. | SnowOptions | None | Yes |
| GetSnowOptions | Gives back a data structure holding every option for the **Snow** component. | None | SnowOptions | Yes |
| UpdateSnow | Tells Lumberyard to treat this **Snow** component as the basis for snow effects. Whichever **Snow** component is called last takes priority, and Lumberyard uses that one. | None | None | Yes |

### Example Snow Component Request Bus

```
function example:OnActivate()
    SnowComponentRequestBus.Event.SetFrostAmount(self.entityId, 10)
    SnowComponentRequestBus.Event.Toggle(self.entityId) 
end
```

Prerequisites: [owning Snow context](turning-snow-on-or-off.md).
