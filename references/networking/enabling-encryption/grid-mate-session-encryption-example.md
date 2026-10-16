# Enabling Encryption: GridMate Session Encryption Example, How To Generate a Private Key and Public Certificate

<a id="source-gridmate-session-encryption-example"></a> <a id="source-how-to-generate-a-private-key-and-public-certificate"></a>

The code snippet below switches on encryption in a GridMate session.

```
class MyClass : public GridMate::SessionEventBus::Handler
{  
public:
  void JoinSession();
  void OnSessionDelete(GridMate::GridSession* session) override;
 
private:
  GridMate::SecureSocketDriver* m_secureDriver = nullptr;
};
 
void MyClass::JoinSession() {
  // ...
 
  // Create an instance of SecureSocketDesc and set its encryption parameters.
  GridMate::SecureSocketDesc secureDesc;
  secureDesc.m_privateKeyPEM = "...";
  secureDesc.m_certificatePEM = "...";
  secureDesc.m_certificateAuthorityPEM = "...";

  // Create an instance of SecureSocketDriver that passes in the instance of 
  // SecureSocketDesc.
  m_secureDriver = new GridMate::SecureSocketDriver(secureDesc);

  // Before hosting or joining a GridMate session, set the CarrierDesc::m_driver 
  // property to the instance of SecureSocketDriver.
  GridMate::CarrierDesc carrierDesc;
  carrierDesc.m_driver = m_secureDriver;
 
  // ...
}

  // At the end of the GridMate session, delete the SecureSocketDriver instance in
  // the OnSessionDelete event. 
void MyClass::OnSessionDelete(GridMate::GridSession* session) {
  // ...
 
  delete m_secureDriver;
  m_secureDriver = nullptr;
 
  // ...
}
```

### How To Generate a Private Key and Public Certificate

The `openssl req` command can produce a self-signed certificate from OpenSSL, as the example below shows.

```
dev/Code/SDKs/OpenSSL/bin/openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes
```

The arguments break down as follows.
+ `-x509` – Selects the certificate format.
+ `-newkey` – Picks the key type; here an RSA key of 2048 bits gets created.
+ `-keyout` – Names the key PEM file to be produced.
+ `-out` – Names the cert PEM file to be produced.

Once run, the command asks for the extra user input it needs to build the certificate.


Prerequisites: [owning command, object or section context](secure-socket-desc.md).
