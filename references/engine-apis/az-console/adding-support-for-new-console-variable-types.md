# AZ::Console: Adding support for new console variable types

<a id="source-adding-support-for-new-console-variable-types"></a>

Bringing in a new cvar type comes down to overriding a pair of template methods: one turns your custom type into a space-delimited string, the other rebuilds it from a vector of such space-delimited string inputs.

By way of example, an override round-tripping `AZ::Vector3` between a string and a value is declared like this:

```
namespace AZ
{
    // CVar compatibility
    namespace ConsoleTypeHelpers
    {
        template <>
        AZStd::string ValueToString<AZ::Vector3>(const AZ::Vector3& a_Value);
 
        template <>
        bool StringSetToValue<AZ::Vector3>(AZ::Vector3& a_OutValue, const StringSet& a_Arguments);
    }
}
```


Prerequisites: [owning command, object or section context](overview.md).
