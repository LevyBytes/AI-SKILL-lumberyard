# Serialization Context: Nontemplate Types - // The following code defines the characteristics of the container that is serialized.



```
// The following code defines the characteristics of the container that is serialized.
// The editing facilities use this information to determine how to edit the elements within the container.

/// Return the number of elements in the container.
size_t  Size(void* instance) const override
{
    const T* arrayPtr = reinterpret_cast<const T*>(instance);
    return arrayPtr->size();
} 
/// Return the capacity of the container. Return 0 for objects without fixed capacity.
size_t Capacity(void* instance) const override
{
    (void)instance;
    return 0;
} 

/// Return true if the element pointers do not change when the element is added to or removed from the container. If false, you MUST enumerate all elements.
bool    IsStableElements() const override           { return IsStableIterators; } 

/// Return true if the container has a fixed size; otherwise false.
bool    IsFixedSize() const override                { return false; } 

/// Return true if the container has a fixed capacity; otherwise false.
bool    IsFixedCapacity() const override            { return false; } 

/// Return true if the container is a smart pointer.
bool    IsSmartPointer() const override             { return false; } 

/// Return true if the elements can be retrieved by index.
bool    CanAccessElementsByIndex() const override   { return false; }
```

**Notes**
+ With `IsFixedSize` and `IsFixedCapacity` both set to false, the property editor exposes plus (+) and minus (–) buttons that let you append or delete elements from the data container.
+ With `IsSmartPointer` set to false, adding an element to the data container does not spin up an instance of the `SmartPointer` type.
+ With `CanAccessElementsByIndex` set to false, the serialization system decides whether memory must be allocated for new elements. For fixed-size containers such as `AZStd::array`, `AZStd::pair`, and `AZStd::tuple`, `CanAccessElementsByIndex` is true because storage for their elements is already reserved.

So that an element can be loaded into the template class instance, override the `ReserveElement`, `StoreElement`, and `RemoveElements` functions, following the sample below.


Prerequisites: [owning section or bus context](fields.md), [complete section setup and conditions](nontemplate-types.md).
