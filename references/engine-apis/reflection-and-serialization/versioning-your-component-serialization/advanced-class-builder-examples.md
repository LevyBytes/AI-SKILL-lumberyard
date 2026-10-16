# Versioning your Component Serialization: Advanced Class Builder Examples

<a id="source-advanced-class-builder-examples"></a>

The examples that follow show off heavier use of class builders.

**Example : Multiple Upgrades in One Version**
Type changes outrank name changes. You may apply both within a single version upgrade, but the type change runs first. For that reason, when you alter both a type and a name together, always supply the *old* field name inside the `TypeChange`.
In the example below, a `TypeChange` swaps the type from `float` to `int`. Right after it, a `NameChange` renames the serialized name from `"FloatData"` to `"IntData"`.

```
// Serialization Context for Version 4:
class ExampleClass
{
    ...
    float m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(4)
            ->Field("FloatData", &ExampleClass::m_data);
    }
};
 
// Serialization Context for Version 5:
class ExampleClass
{
    ...
    int m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(5)
            ->Field("IntData", &ExampleClass::m_data)
            ->TypeChange<float, int>("FloatData", 4, 5, [](float in)->int { return (int)in; })
            ->NameChange(4, 5, "FloatData", "IntData");
    }
};
```

**Example : Version Skipping**
A single `TypeChange` is able to jump over several versions. Reserve version skipping for cases where the in-between type changes carry conversions that risk losing data.
In the example below, working with `ExampleClass`, the member variable `m_data` goes from a `float` at version 1 to an `int` at version 2. Then at version 3, `m_data` reverts to a `float`. Several `TypeChange` class builders come into play to keep floating point precision intact while older overrides are upgraded to version 3, all while still allowing data patches authored with version 2 of `ExampleClass` to be repaired.

```
// Version 1 of ExampleClass:
class ExampleClass
{
    ...
    float m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(1)
            ->Field("Data", &ExampleClass::m_data);
    }
};
 
// Version 2 of ExampleClass:
class ExampleClass
{
    ...
    int m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(2)
            ->Field("Data", &ExampleClass::m_data)
            ->TypeChange<float, int>("Data", 1, 2, [](float in)->int { return (int)in; });
    }
};
 
// Version 3 of ExampleClass:
class ExampleClass
{
    ...
    float m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(3)
            ->Field("Data", &ExampleClass::m_data)
            ->TypeChange<float, int>("Data", 1, 2, [](float in)->int { return (int)in; })
            ->TypeChange<int, float>("Data", 2, 3, [](int in)->float { return (float)in; })
            ->TypeChange<float, float>("Data", 1, 3, [](float in)->float { return in; });
    }
};
```
Pairing this version skipping approach with the `NameChange` builder is something we strongly advise against. It will trip up any `TypeChange` builders applied to that same field across the skipped versions, since they attempt to match the serialized field name.


Prerequisites: [owning section or bus context](overview.md).
