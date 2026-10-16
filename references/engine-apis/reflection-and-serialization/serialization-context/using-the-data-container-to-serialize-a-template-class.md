# Serialization Context: Using the DataContainer to Serialize a Template Class

<a id="source-using-the-datacontainer-to-serialize-a-template-class"></a>

Once a data container is in place, it becomes the mechanism for serializing a particular type. As an illustration, serializing the templated `AZStd::vector<T>,` requires that you serialize `SerializeGenericTypeInfo<T>` for `AZStd::vector`. Building the class data structure relies on the following `Create<ContainerType>` function:

```
SerializeContext::ClassData::Create<ContainerType>("AZStd::vector", GetSpecializedTypeId(), Internal::NullFactory::GetInstance(), nullptr, &m_containerStorage);
```

The table that follows walks through each parameter of the `Create<ContainerType>` function.

| Parameter | Description |
| --- | --- |
| "AZStd::vector" | Provides the human-readable class name as it appears within a JSON or XML stream. |
| GetSpecializedTypeId() | Produces an ID so that distinct types can each be serialized. As an example, an AZStd::vector of integers is treated as a separate serializable type from an AZStd::vector of floats. That unique ID comes from combining the AZStd::vector template type with its contained type T. |
| Internal::NullFactory::GetInstance() | NullFactory keeps heap memory from being consumed when creating an AZStd::vector. When you need to load an AZStd::vector element of a pointer type, swap this for Serialize::InstanceFactory<AZStd::vector<T,A>>. |
| nullptr | This represents the Serializer parameter. Since serialization runs through a data container here, you leave this as nullptr. |
| &m_containerStorage | An AZStdBasicContainer named m_containerStorage that ClassData relies on to serialize the AZStd::vector element array. |

The code sample below applies the `Create<ContainerType>` function to wire up serialization for the templated `AZStd::vector<T>`.

```
/// Generic serialization example for AZStd::vector.
template<class T, class A>
struct SerializeGenericTypeInfo< AZStd::vector<T, A> >
{
    typedef typename AZStd::vector<T, A> ContainerType; 
    class GenericClassInfoVector
        : public GenericClassInfo
    {
    public:
        AZ_TYPE_INFO(GenericClassInfoVector, "{2BADE35A-6F1B-4698-B2BC-3373D010020C}");
        GenericClassInfoVector()
        {
            // The following code creates the ClassData structure that specifies how an element is serialized.
            m_classData = SerializeContext::ClassData::Create<ContainerType>("AZStd::vector", GetSpecializedTypeId(), Internal::NullFactory::GetInstance(), nullptr, &m_containerStorage);
        } 
        SerializeContext::ClassData* GetClassData() override
        {
            return &m_classData;
        } 
        size_t GetNumTemplatedArguments() override
        {
            return 1;
        } 
        const Uuid& GetTemplatedTypeId(size_t element) override
        {
            (void)element;
            return SerializeGenericTypeInfo<T>::GetClassTypeId();
        } 
        const Uuid& GetSpecializedTypeId() const override
        {
            return azrtti_typeid<ContainerType>();
        } 
        const Uuid& GetGenericTypeId() const override
        {
            return TYPEINFO_Uuid();
        } 
        void Reflect(SerializeContext* serializeContext)
        {
            if (serializeContext)
            {
                serializeContext->RegisterGenericClassInfo(GetSpecializedTypeId(), this, &AnyTypeInfoConcept<ContainerType>::CreateAny);
                if (GenericClassInfo* containerGenericClassInfo = m_containerStorage.m_classElement.m_genericClassInfo)
                {
                    containerGenericClassInfo->Reflect(serializeContext);
                }
            }
        } 
        static GenericClassInfoVector* Instance()
        {
            static GenericClassInfoVector s_instance;
            return &s_instance;
        } 
        Internal::AZStdBasicContainer<ContainerType, false> m_containerStorage;
        SerializeContext::ClassData m_classData;
    }; 
    static GenericClassInfo* GetGenericInfo()
    {
        return GenericClassInfoVector::Instance();
    } 
    static const Uuid& GetClassTypeId()
    {
        return GenericClassInfoVector::Instance()->m_classData.m_typeId;
    }
};
```


Prerequisites: [owning section or bus context](fields.md).
