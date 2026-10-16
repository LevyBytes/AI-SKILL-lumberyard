# Behavior Context: Methods, Properties, Constants

<a id="source-methods"></a> <a id="source-properties"></a> <a id="source-constants"></a>

Methods can be reflected as free functions or as parts of classes, as the examples below show:

```
// This method is reflected as a free function:
behaviorContext->Method("AZTestAssert", &AZTestAssert);

// This method is reflected as a part of a class:
behaviorContext->Class<MyMath>("MyMath")
    ->Method("Cos", &cosf)
;
```

As in the earlier example, class methods reflected for scripting are reached through the reflected class:

```
-- Method from a class
local math = MyMath()
local result = math:Cos(3.14) 

-- Free method
AZTestAssert(ScriptClass ~= nil)
```

A method can declare parameters along with default values for them, as shown below:

```
int globalMethod(int a)
{
    return a + 3;
} 
behaviorContext->Method("globalMethod", &globalMethod, BehaviorMakeDefaultValues(555))
```

When you bind a method to the behavior context, you can pass an array of strings holding the method's name and descriptions of its arguments. That comes in handy for supplying friendly names or aiding documentation.

In the example below, a method's arguments carry descriptive strings.

```
// Given this method:
bool BoundsCheckMethodWithDefaultValue(float value, float epsilon, float minBounds, float maxBounds)
{
    (void)epsilon;
    return value >= minBounds && value < maxBounds;
} 
// Bind the given method to the behavior context with friendly argument names. 
Method("MemberWithDefaultValues", &BehaviorTestClass::BoundsCheckMethodWithDefaultValue,
                                  { {{"value", "Value which will be checked to be within the two bounds arguments"},
                                     {"delta", "The epsilon value", BehaviorMakeDefaultValue(0.1f)},
                                     {"minBound", "The minimum bounds value,", BehaviorMakeDefaultValue(0.0f)},
                                     {"maxBound", "The maximum bounds value", BehaviorMakeDefaultValue(1.0f)}} }
                       );
```

This pays off especially in Lumberyard's Script Canvas, where it helps users grasp what the arguments they need to supply actually mean.

### Properties

A property may be reflected either inside a class or at global scope. Its access mode can be read/write, read only, or write only, and which one you get depends on whether you supply a setter alone, a getter alone, or both together for that property.

The table below lists helper macros that ease the job of declaring a property's getter, setter, or both.

****

| Operation | Helper | Macro Code |
| --- | --- | --- |
| Setter | BehaviorValueSetter | ->Property("boolean", nullptr, BehaviorValueSetter(&TestBehaviorContextProperties::m_booleanProp)) |
| Getter | BehaviorValueGetter | ->Property("boolean", BehaviorValueGetter(&TestBehaviorContextProperties::m_booleanProp), nullptr) |
| Both | BehaviorValueProperty | ->Property("isStatic", BehaviorValueProperty(&AZ::TransformConfig::m_isStatic)) |

### Constants

Constants can be reflected into the behavior context. By their very nature constants are read-only. In the examples below, two constants are reflected into the behavior context:

```
behaviorContext->Constant("SystemEntityId", BehaviorConstant(SystemEntityId)); 
behaviorContext->Constant("PI", BehaviorConstant(3.14f));
```


Prerequisites: [owning section or bus context](classes.md).
