# In\-App Purchases Gem: Handling Responses to Queries and Purchases

<a id="source-handling-responses-to-queries-and-purchases"></a>

Each time a user runs a query or a purchase, the API relays the request to Apple's or Google's servers. The reply, once it arrives, is broadcast by the API over the `InAppPurchasesResponse` bus.

To deal with those query or purchase replies, override the functions declared in the class inside the `InAppPurchasesResponseBus.h` file.

**ProductInfoRetrieved**
Fires once information has come back for every requested product — covering product ID, name, description, price, and more. Cast the supplied pointers to the right type for the platform (`ProductDetailsAndroid` or `ProductDetailsApple`).
Parameters: `const AZStd::vector<AZStd::unique_ptr<ProductDetails const> >& productDetails`

**PurchasedProductsRetrieved**
Fires once details have come back for every purchased product — things like product ID, transaction ID, transaction time, and more. Cast the supplied pointers to the platform-appropriate type (`PurchasedProductDetailsAndroid` or `PurchasedProductDetailsApple`).
Parameters: `const AZStd::vector<AZStd::unique_ptr<PurchasedProductDetails const> >& purchasedProductDetails`

**NewProductPurchased**
Fires the moment a fresh product purchase goes through.
Parameters: `const PurchasedProductDetails* purchasedProductDetails`

**PurchaseCancelled**
Fires when a purchase gets cancelled.
Parameters: `const PurchasedProductDetails* purchasedProductDetails`

**PurchaseRefunded**
Fires when a purchase is refunded.
Parameters: `const PurchasedProductDetails* purchasedProductDetails`

**PurchaseFailed**
Fires when a purchase doesn't go through.
Parameters: `const PurchasedProductDetails* purchasedProductDetails`

**HostedContentDownloadComplete**
Fires once content hosted on Apple's servers finishes downloading; the transaction ID and download path come along with it.
Parameters: `const AZStd::string& transactionId` | `AZStd::string& downloadedFileLocation`

**HostedContentDownloadFailed**
Fires when content hosted on Apple's servers can't be downloaded; you get the transaction ID and the content ID of the download that failed.
Parameters: `const AZStd::string& transactionId` | `const AZStd::string& contentId`


Prerequisites: [owning command, object or section context](handling-requests-for-queries-and-purchases.md).
