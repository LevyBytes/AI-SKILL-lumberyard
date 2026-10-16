# Serialization Context: Nontemplate Types

<a id="source-nontemplate-types"></a>

The `IDataContainer` interface also serves to serialize nontemplate types such as `AZStd::any`. That is because the kind of element being serialized depends on whatever type the `AZStd::any` object happens to hold.

**Stable Elements**
Elements count as stable when their pointers stay put as other elements join or leave a container. Lumberyard's take on stable elements lines up with the [C++17] rules for iterator invalidation, documented in section 26 of the [ISO/IEC 14882:2017(E)] standard. The elements in types such as `AZStd::vector` are not stable, since they sit in a contiguous sequence. Remove an element that is not at the vector's end, and every element after it in memory has to shift left to keep the sequence contiguous. Stable elements, by contrast, can be pulled from a container without disturbing the rest of its elements. The `IsStableElements` function tells you the state of a container's elements. Where a container's elements are not stable, you have to enumerate them so they can be serialized.

The code example below shows how to wire up serialization for a container that holds a dynamic sequence of homogenous elements.

```
template<class T, bool IsStableIterators>
class AZStdBasicContainer
    : public SerializeContext::IDataContainer
{
public:
    typedef typename T::value_type ValueType;
    typedef typename AZStd::remove_pointer<typename T::value_type>::type ValueClass;
    ///... Functions implementing the IDataContainer interface
};
```

A `SerializeContext::ClassElement` is a struct that pins down one serialized element of a class uniquely. Among its fields are the following:
+ `TypeId` – an ID for looking up data in `ClassData` within the `SerializeContext.`
+ `Name`, `NameCrc` – The serialized element's name plus its matching CRC.
+ Serialization attributes that are specific to the element

To find the name of the `SerializeContext::ClassElement` the data container backs, override the `GetElement` function, as in the example below.

```
// Returns the class element by looking up the CRC value of the element.
// Returns null if the element with the specified name can't be found.
const SerializeContext::ClassElement* GetElement(u32 elementNameCrc) const override
{
    if (elementNameCrc == m_classElement.m_nameCrc)
    {
        return &m_classElement;
    }
    return nullptr;
} 
// The following GetElement method uses the supplied DataElement object to lookup the ClassElement with the supplied parameter. Returns true if it finds a ClassElement.
bool GetElement(SerializeContext::ClassElement& classElement, const SerializeContext::DataElement& dataElement) const override
{
    if (dataElement.m_nameCrc == m_classElement.m_nameCrc)
    {
        classElement = m_classElement;
        return true;
    }
    return false;
}
```

Here is an illustration of how you can override the `EnumElement` method so that the enumerated elements are declared. Once they are enumerated, saving them becomes possible.

```
/// Enumerate elements in the array.
/// The ElementCB callback enumerates the children of the elements in the array.
/// By invoking the callback on an element, the enumeration continues down the path for that element.
void EnumElements(void* instance, const ElementCB& cb) override
{
    T* arrayPtr = reinterpret_cast<T*>(instance); 
    typename T::iterator it = arrayPtr->begin();
    typename T::iterator end = arrayPtr->end();
    for (; it != end; ++it)
    {
        ValueType* valuePtr = &*it;
        if (!cb(valuePtr, m_classElement.m_typeId, m_classElement.m_genericClassInfo ? m_classElement.m_genericClassInfo->GetClassData() : nullptr, &m_classElement))
        {
            break;
        }
    }
}
```

So that a template can be edited within Lumberyard Editor along with the reflected property editor, override the constraint functions shown below:


Prerequisites: [owning section or bus context](fields.md).
