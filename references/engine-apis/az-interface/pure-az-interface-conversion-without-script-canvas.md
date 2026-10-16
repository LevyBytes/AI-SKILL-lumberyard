# AZ::Interface: Pure AZ::Interface conversion without Script Canvas



**Example**
When interoperation with Script Canvas isn't a requirement for you, you can skip EBus entirely, as this example shows.

```
// Our pure-virtual interface only
class IRequests
{
public:
    virtual void Request(int value) = 0;
};
 
// Implementation
class RequestsImpl
    : public IRequests
{
public:
    AZ_RTTI(RequestsImpl, "{some guid}", IRequests); // AZ type info is required
 
    RequestsImpl()
    {
        AZ::Interface<IRequests>::Register(this);
    }
 
    ~RequestsImpl()
    {
        AZ::Interface<IRequests>::Unregister(this);
    }
 
    void Request(int value) override;
};
 
// Invoke a request
AZ::Interface<IRequests>::Get()->Request(1);
```


Prerequisites: [AZ::Interface lifetime, environment registration and thread-safety restrictions](registrar-lifetime-thread-safety-and-ebus-migration.md).
