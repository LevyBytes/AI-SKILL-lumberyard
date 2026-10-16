# In\-App Purchases Gem: In\-App Purchases Gem, In-App Purchases Gem, Handling Requests for Queries and Purchases

<a id="source-in-app-purchases-gem"></a> <a id="source-in-app-purchases-gem-1"></a> <a id="source-handling-requests-for-queries-and-purchases"></a>

With the In-App Purchases Gem you can wire in-app purchasing into your Android and iOS titles. The shipped API absorbs the platform-specific bits, so one implementation of the gem serves both Android and iOS.

**Note**
On Android, the Google Play billing library has to be installed from the Android SDK Manager. Look for it beneath the extras section.

### Handling Requests for Queries and Purchases

From code, you reach the API by hooking up to the EBus:

```
EBUS_EVENT(InAppPurchases::InAppPurchasesRequestBus, Initialize);
```

To use the API, include the `InAppPurchasesBus.h` header file.

Script Canvas is another route into the API.

**Initialize**
On every platform, this is the first call you make. It takes care of all the groundwork the API needs before it can run.
Parameters: None

**QueryProductInfo**
Reach for this when the product IDs ship inside the game. It hunts for a product-ID file (`product_ids.json` on Android, `product_ids.plist` on iOS) and pulls product details using whatever IDs that file lists.
Parameters: None

**QueryProductInfoByIds**
Use this one when the product IDs only become known at runtime — pulled from a server during play, for example — to fetch their details.
Parameters: `AZStd::vector<AZStd::string>& productIds`

**QueryProductInfoById**
Like the previous call, this fetches product details for IDs supplied at runtime (perhaps fetched from a server), but it covers only a single product.
Parameters: `AZStd::string& productId`

**QueryPurchasedProducts**
This asks the Google Play Store which products the signed-in user has already bought. On iOS it instead parses the on-device receipt and enumerates that user's purchases.
Parameters: None

**RestorePurchasedProducts**
This brings back purchases a user already made — handy when those purchases happened on another device and no receipts are stored locally on the current one. It works on iOS only.
Parameters: None

**ConsumePurchase**
Invoke this for every consumable purchase — virtual currency, health, ammo, and the like. It needs the purchase token that the Google Play Store hands back at purchase time. Required, and available on Android only.
Parameters: `AZStd::string& purchaseToken`

**FinishTransaction**
Call this to close out a transaction. It wants the transaction ID the iOS App Store issued when the product was bought, plus a boolean saying whether to pull content hosted on Apple's servers. Skip the call and the transaction gets re-reported on every game restart. Required, and available on iOS only.
Parameters: `AZStd::string& transactionId` | `bool downloadHostedContent`

**PurchaseProduct**
This kicks off a purchase request against the Google Play Store or the iOS App Store, and needs the product ID of whatever's being bought.
Parameters: `AZStd::string& productId`

**PurchaseProductWithDeveloperPayload**
Like PurchaseProduct, this requests a buy from the Google Play Store or iOS App Store using the product's ID, but it takes an extra developer-payload argument. Android uses that payload to tie a purchase to a user account, so when you later query purchased products you can tell whether the signed-in user was the buyer. On iOS the user account feeds fraud detection instead.
Parameters: `AZStd::string& productId` | `AZStd::string& developerPayload`

**GetCachedProductInfo**
This hands back the product details kept in a cache that's refreshed on every information query. Only the details from the most recent `QueryProductInfo`/`QueryProductInfoByIds`/`QueryProductInfoById` call are held there.
Parameters: None

**GetCachedPurchasedProductInfo**
This returns cached details for purchased products. The cache retains only what the last `QueryPurchasedProducts` call brought back.
Parameters: None

**ClearCachedProductDetails**
This wipes the product details left in the cache by the previous product-details query.
Parameters: None

**ClearCachedPurchasedProductDetails**
This wipes the cached purchased-product details left by the previous query for purchased-product details.
Parameters: None
