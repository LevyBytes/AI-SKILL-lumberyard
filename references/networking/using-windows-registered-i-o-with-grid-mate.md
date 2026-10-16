# Using Windows Registered I/O with GridMate: Using Windows Registered I/O with GridMate, Prerequisites, Using the RIO Platform Socket Driver, Caveats

<a id="source-using-windows-registered-io-with-gridmate"></a> <a id="source-using-windows-registered-io-with-gridmate-1"></a> <a id="source-prerequisites"></a> <a id="source-using-the-rio-platform-socket-driver"></a> <a id="source-caveats"></a>

From Lumberyard version 1.16 on, the GridMate carrier works with Microsoft's [registered I/O (RIO) socket interface]. RIO is a network-traffic processing interface that delivers lower latency and higher throughput to the Windows operating system kernel. Lumberyard's RIO support lives in the `GridMate::RIOPlatformSocketDriver` class, which is fully wrapped inside the carrier `SocketDriver` class.

For the Lumberyard source, look at the `SocketDriver.*` and `SecureSocketDriver.*` files under the `lumberyard_version\dev\Code\Framework\GridMate\GridMate\Carrier\` directory.

### Prerequisites

The `SocketDriver` class slips over to the `RIOPlatformSocketDriver` class transparently once these three conditions hold:

1. The build computer supports RIO.

1. The computer that runs it supports RIO at runtime.

1. RIO has been turned on by passing `true` to the `isHighPerformance` parameter on the `SocketDriver` class or `SecureSocketDriver` class.

### Using the RIO Platform Socket Driver

To put the `RIOPlatformSocketDriver` class to work, set up a custom `SocketDriver` or `SecureSocketDriver` class and assign it to the `CarrierDesc::m_driver` field, as shown below.

**Example**

```
class MyClass : public GridMate::SessionEventBus::Handler
{  
public:
  void JoinSession();
  void OnSessionDelete(GridMate::GridSession* session) override;
 
private:
  GridMate::SocketDriver* m_driver = nullptr;
};
 
void MyClass::JoinSession() {
  // ...

  // Create an instance of SocketDriver that disables "full" (oversized) packets, enables cross-platform support, and 
  // enables high performance socket interfaces.
  m_driver = new GridMate::SocketDriver(false, true, true);

  // Before hosting or joining a GridMate session, set the CarrierDesc::m_driver 
  // property to the instance of SocketDriver.
  GridMate::CarrierDesc carrierDesc;
  carrierDesc.m_driver = m_driver;
 
  // ...
}

  // At the end of the GridMate session, delete the SocketDriver instance.
void MyClass::OnSessionDelete(GridMate::GridSession* session) {
  // ...
 
  delete m_driver;
  m_driver = nullptr;
 
  // ...
}
```

### Caveats

Keep the following in mind when you use the RIO platform socket driver:
+ **RIO bypasses conventional socket buffers** – Since your program can't lean on operating-system buffering here, turn on `m_threadInstantResponse` in your game whenever it runs RIO.
+ **RIO buffer sizes must be large enough to handle all buffering** – Code under RIO has to preallocate fixed-size buffers, and the `RIOPlatformSocketDriver` takes care of that preallocation. It turns the [carrier descriptor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-carrier.md#network-carrier-carrierdesc) send and receive buffer sizes into a count of full-packet buffers.
+ **The RIO platform driver is not compatible with the GridMate `m_driverIsFullPackets` setting** – A GridMate "full" packet is an oversized packet good only for certain LAN networking uses. Those packets neither route nor work with the RIO platform driver, so set `m_driverIsFullPackets` to `false` whenever you use that driver.
