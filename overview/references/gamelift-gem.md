# Gamelift Gem, Gamestate Gem, Gamestate Samples Gem, Hmd Framework Gem ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: GameLift Gem; GameState Gem; GameState Samples Gem; HMD Framework Gem; Image Processing; In\-App Purchases Gem; Enabling the Lightning Gem; LyShine.

## GameLift Gem

### GameLift Gem

Amazon GameLift is the AWS offering for hosting, running, and scaling session-based multiplayer titles. It lets you spin high-performance game servers up or down on demand to track player counts, with no extra engineering work or money committed in advance.

By extending Lumberyard's networking layer (GridMate) over GameLift's server and client APIs, the GameLift Gem gives you a framework for using GameLift resources.

### Getting Started

Tapping the Amazon GameLift service from a Lumberyard project is as easy as switching on the GameLift Gem in Project Configurator.

It pays to get comfortable with the GameLift concepts laid out in the [Amazon GameLift Developer Guide]. Before your game can run on GameLift, resources such as a fleet, queue, matchmaking rule, and config have to be stood up first. The [GameLift CLI] covers the specifics.

### Implementation

Both server and client code ship with the GameLift Gem. The server portion talks to the GameLift server SDK; the client portion talks to the GameLift client out of the AWS native SDK.

On the server, the gem's job is to bring the server process online — it spins up the GameLift server SDK and then runs game sessions that clients can connect into. Under a custom matchmaking backfill setup, the server additionally takes charge of opening and cancelling backfill requests.

The gem's client side lets you build, look up, join, and matchmake into GameLift game sessions. GameLift's FlexMatch system drives the matchmaking. Clients may create, search, and join sessions straight on GameLift fleets, or go through preconfigured GameLift queues. When matchmaking, a client can lean on a preconfigured matchmaking configuration to make or join a session.

The gem exposes `GameLiftServerService` on the server and `GameLiftClientService` on the client. Dropping the GameLift Gem into your game project produces the following chain of events:
+ The `GameLiftServerService` is launched by the server, which then waits on events handed to it by the GameLift Server SDK.
+ The `GameLiftClientService` is launched by the client, which fires a `GameLiftSessionRequest` or `GameLiftGameSessionPlacementRequest` and then looks up and joins sessions by fleet ID or queue name. That client service can likewise create or join sessions via FlexMatch matchmaking.

The workflow diagrams below trace these events.

**GameLift client-server communication workflow using fleet or queues to create a game session.**

![[GameLift client-server communication workflow using fleet or queues to create a game session.]]

**GameLift client-server communication workflow using FlexMatch, with automatic or custom backfill.**

![[GameLift client-server communication workflow using FlexMatch, with automatic or custom backfill.]]

### Sample Code

Mirroring the workflow drawn above, the GameLift code here splits into a server-side half and a client-side half. None of it compiles unless both `BUILD_GAMELIFT_SERVER` and `BUILD_GAMELIFT_CLIENT` are defined.

### Server-side Code

When you start up and host a GameLift server session, treat the sample below as your reference.

Start GameLiftServerService

```
GridMate::GameLiftServerServiceDesc serviceDesc;
serviceDesc.m_port = settings.m_serverPort;
if (settings.m_logPath)
{
    serviceDesc.m_logPaths.push_back(settings.m_logPath);
}

m_service = GridMate::StartGridMateService<GridMate::GameLiftServerService>(m_gridMate, serviceDesc);
```

Host a Session

```
GridMate::CarrierDesc carrierDesc;
carrierDesc.m_port = s_gameLiftSettings.m_serverPort;
carrierDesc.m_driverIsFullPackets = false;
carrierDesc.m_driverIsCrossPlatform = true;

GridMate::GameLiftSessionParams sp;
sp.m_topology = GridMate::ST_CLIENT_SERVER;
sp.m_gameSession = &gameSession;

EBUS_EVENT_ID_RESULT(session, m_gridMate, GridMate::GameLiftServerServiceBus, HostSession, sp, carrierDesc);
```

Start/Stop Matchmaking Backfill

```
EBUS_EVENT_ID(m_gridMate, GridMate::GameLiftServerServiceBus, StartMatchmakingBackfill, m_updateGameSession, m_session, checkForAutoBackfill=true);
EBUS_EVENT_ID(gEnv->pNetwork->GetGridMate(), GridMate::GameLiftServerServiceBus, StopMatchmakingBackfill, m_session, m_ticketId);
```

### Client-side Code

When you work with the GameLift client service, treat the sample below as your reference.

Start GameLiftClientService

```
GridMate::GameLiftClientServiceDesc serviceDesc;
serviceDesc.m_accessKey = settings.m_accessKey;
serviceDesc.m_secretKey = settings.m_secretKey;
serviceDesc.m_endpoint = settings.m_endpoint;
serviceDesc.m_region = settings.m_region;

m_service = GridMate::StartGridMateService<GridMate::GameLiftClientService>(m_gridMate, serviceDesc);
```

Send GameLiftSessionRequest / GameLiftGameSessionPlacementRequest

```
GridMate::GameLiftSessionRequestParams reqParams;
reqParams.m_instanceName = "TestSession";
reqParams.m_numPublicSlots = 16;
reqParams.m_params[0].m_id = "param1";
reqParams.m_params[0].m_value = "value12";
reqParams.m_numParams = 1;

// Only need ONE of the below. Queue gets the highest preference, followed by alias and fleet id.
reqParams.m_fleetId = "fleet_id";
reqParams.m_aliasId = "alias_id";
reqParams.m_queueName = "queue_name";

m_sessionRequest = m_service->RequestSession(reqParams);
EBUS_EVENT_ID_RESULT(m_session, m_gridMate, GridMate::GameLiftClientServiceBus, RequestSession, reqParams);
```

Search Active Sessions

```
GridMate::GameLiftSearchParams searchParams;
// Only need ONE of the below. Queue gets the highest preference, followed by alias and fleet id.
searchParams.m_fleetId = "fleet_id";
searchParams.m_aliasId = "alias_id";
searchParams.m_queueName = "queue_name";

EBUS_EVENT_ID_RESULT(m_search, m_gridMate, GridMate::GameLiftClientServiceBus, StartSearch, GridMate::GameLiftSearchParams());
```

Join a Session

```
GridMate::CarrierDesc carrierDesc;
carrierDesc.m_port = 33435;
carrierDesc.m_enableDisconnectDetection = true;
carrierDesc.m_connectionTimeoutMS = 10000;
carrierDesc.m_threadUpdateTimeMS = 30;

const GridMate::GameLiftSearchInfo& gameLiftSearchInfo = static_cast<const GridMate::GameLiftSearchInfo&>(*gridSearch->GetResult(0));
EBUS_EVENT_ID_RESULT(m_session, m_gridMate, GridMate::GameLiftClientServiceBus, JoinSessionBySearchInfo, gameLiftSearchInfo, carrierDesc);
```

Join using FlexMatch Matchmaking

```
m_matchmakingConfigName = "MatchmakingConfig";
EBUS_EVENT_ID_RESULT(m_search, m_gridMate, GridMate::GameLiftClientServiceBus, StartMatchmaking, m_matchmakingConfigName);
```

## GameState Gem

### GameState Gem

At a broad level, the GameState gem lets you track and steer whichever state your game currently occupies. Since it keeps those states on a stack, hopping back to an earlier state is painless.

![[The GameState gem in Project Configurator.]]

For information about sample game states and enabling the GameState Samples gem, see [Enabling Gems](gems-system-using-project-configurator.md).

**Note**
Want a worked example of game states? Look at the [GameState Samples Gem](gems-system-gem-game-state-samples.md), which itself depends on the GameState gem. The game states it ships can be reshaped to suit your title and talk to your own game code.

### Examining the Code

What the GameState gem maintains is a stack — a [pushdown automaton] — of abstract game states. These are the code members it exposes:
+ `IGameState` – Abstract interface that all concrete game state classes must be derived from.
+ `GameStateRequests` – [EBus](ebus-intro.md) interface that other systems use to submit requests related to the game state.
+ `GameStateNotifications` – EBus interface that other systems use to listen for events related to the game state.
+ `GameStateSystemComponent` – Implements the `GameStateRequestBus` interface and sends events over the `GameStateNotificationBus`.

### IGameState

Every concrete game state class has to derive from the `IGameState` abstract interface. As the excerpt of source below shows, the interface lays out methods for following shifts in game state.

`lumberyard_version\dev\Gems\GameState\Code\Include\GameState\GameState.h`.

```
//! Called when this game state is pushed onto the stack.
virtual void OnPushed() {};

//! Called when this game state is popped from the stack
virtual void OnPopped() {};

//! Called when this game state is set as the active game state.
virtual void OnEnter() {};

//! Called when this game state is replaced as the active game state.
virtual void OnExit() {};

//! Called each frame while this game state is the active game state.
virtual void OnUpdate() {};
```

### GameStateRequests

Core work — building, pushing, and popping a game state, plus fetching the active game state or its type — is what the `GameStateRequests` EBus methods cover. Full source lives in the `lumberyard_version\dev\Gems\GameState\Code\Include\GameState\GameStateRequestBus.h` file.

```
 //! Create a new game state.
 //! \tparam GameStateType - The game state type to create.
 //! \param[in] checkForOverrides - True to should check for an override, false otherwise.
 //! \return - A shared pointer to the new game state that was created.
template<class GameStateType>
static AZStd::shared_ptr<IGameState> CreateNewOverridableGameStateOfType(bool checkForOverride = true);

//! Create a new game state and push it onto the stack to make it the active game state.
 //! New game states are created and stored in the stack using a shared_ptr, so they are
 //! destroyed automatically after they are popped off the stack (assuming that nothing
 //! else retains a reference - for example, through GameStateNotifications::OnActiveGameStateChanged).
 //! \tparam GameStateType - The game state type to create and activate.
 //! \param[in] checkForOverrides - True to check for an override, false otherwise.
template<class GameStateType>
static void CreateAndPushNewOverridableGameStateOfType(bool checkForOverride = true);

//! Pop  game states from the stack until the active game state is of the specified type.
//! \tparam GameStateType - The game state type in the stack that you want to be active.
//! \return True if the active game state is now of the specified type, false otherwise.
template<class GameStateType>
static bool PopActiveGameStateUntilOfType();

//! Query whether the active game state is of the specified type.
//! \tparam GameStateType - The game state type to check whether it is active.
//! \return - True if the active game state is of the specified type, false otherwise.
template<class GameStateType>
static bool IsActiveGameStateOfType();

//! Query whether the game state stack contains a game state of the specified type.
//! \tparam GameStateType - The game state type to check whether it is in the stack.
//! \return - True if the stack contains a game state of the specified type, false otherwise.
template<class GameStateType>
static bool DoesStackContainGameStateOfType();

//! Update the active game state. Called during the AZ::ComponentTickBus::TICK_GAME
//! priority update of the AZ::TickBus, but can be called independently any time if needed.
virtual void UpdateActiveGameState() = 0;

//! Request the active game state (if any)
//! \return - A shared pointer to the active game state (empty if there is none).
virtual AZStd::shared_ptr<IGameState> GetActiveGameState() = 0;

//! Push a game state onto the stack, making it become the active game state.
//! If newGameState is already found in the stack, the call fails and returns false. However,
//! it is possible for multiple instances of the same game state type to occupy the stack.
//! \param[in] newGameState - The new game state to push onto the stack.
//! \return - True if the game state was successfully pushed onto the stack, false otherwise.
virtual bool PushGameState(AZStd::shared_ptr<IGameState> newGameState) = 0;

//! Pop the active game state from the stack. This deactivates the active game state and
//! makes the game state below it in the stack (if any) the active game state again.
//! \return - True if the active game state was successfully popped, false otherwise.
virtual bool PopActiveGameState() = 0;

//! Pop all game states from the stack, leaving it empty.
virtual void PopAllGameStates() = 0;

//! Replace the active game state with another game state that becomes the active state.
//! If the stack is currently empty, newGameState is pushed to become the active state.
//! If newGameState is already found in the stack, the call fails and returns false. However,
//! it is possible for multiple instances of the same game state type to occupy the stack.
//! This differs from calling PopActiveGameState followed by PushGameState(newGameState),
//! which would result in the state below the currently active state being activated then
//! immediately deactivated when newGameState is pushed onto the stack; calling this will
//! leave the state below the currently active state unchanged.
//! \param[in] newGameState - The new game state with which to replace the active game state.
//! \return - True if the active game state was successfully replaced, false otherwise.
virtual bool ReplaceActiveGameState(AZStd::shared_ptr<IGameState> newGameState) = 0;

//! Query whether the game state stack contains a game state of the specified type.
//! \param[in] gameStateTypeId - The game state type to check whether it is in the stack.
virtual bool DoesStackContainGameStateOfTypeId(const AZ::TypeId& gameStateTypeId) = 0;
```

### GameStateNotifications

Whenever the game moves from one state to the next, the `GameStateNotificationBus` fires its `OnActiveGameStateChanged` method. The source is in the `lumberyard_version\dev\Gems\GameState\Code\Include\GameState\GameStateNotificationBus.h` file.

```
//! Called when a game state transition occurs.
//! \param[in] oldGameState - The old game state being transitioned from (can be null).
//! \param[in] newGameState - The new game state being transitioned into (can be null).
virtual void OnActiveGameStateChanged(AZStd::shared_ptr<IGameState> oldGameState,
                                      AZStd::shared_ptr<IGameState> newGameState) {}
```

## GameState Samples Gem

### GameState Samples Gem

Riding on top of the [GameState Gem](gems-system-gem-game-state.md), the GameState Samples gem hands you a ready-made batch of game states that drive a game's overall progression.

![[The GameState Samples gem in Project Configurator.]]

For information about enabling the GameState Samples gem, see [Enabling Gems](gems-system-using-project-configurator.md).

### Game States Included

Below are the game states bundled with the GameState Samples gem — the kind that typically show up at the start, the middle, and the close of a game.
+ **Main menu state** – Lets any level in the project load when a button is clicked.
+ **Level loading state** – Puts a stand-in loading screen on display.
+ **Level running state** – Stays active for the duration of play.
+ **Level paused state** – Offers a way to resume, or to head back to the main menu and pick a different level.
+ **Other states** – States that respond to the player signing in or out and to controllers connecting or disconnecting.

### Flow of Game States

How the gem's default game states move from one to another is laid out in the diagram that follows.

![[Flow of game states in the GameState Samples gem.]]

### Possible Uses

Here are a few directions you might take the GameState Samples gem:
+ **Copy** – Bring the gem into your game project and treat it as a launch pad you customize from there. This route gives you the widest latitude. Don't, however, enable the GameState Samples gem in Project Configurator; instead, copy each `IGameState`-derived class from the gem into your project. (Source lives in the `lumberyard_version\dev\Gems\GameStateSamples\Code\Include\GameStateSamples\` directory.) Unlike the other two options below, this one lets you reshape the samples freely to match exactly what your game needs.
+ **Derive** – Subclass the code to author your own game states. Reach for this when you mostly want the sample states' behaviour with only small tweaks. A custom main menu class, for instance, might read:

```
  MyCustomMainMenu : public GameStateMainMenu
  ```

From there, inheritance lets you swap in a different main menu UI Canvas. The downside of this "derivation" route is that part of your logic ends up in the gem and part in your game code, which can make the result tricky to trace or debug.
+ **Modify** – Edit the GameState Samples gem itself. This isn't advised, since a gem can't depend on the game and so has no real way to talk to anything game-specific.

## HMD Framework Gem

### HMD Framework Gem

The HMD Framework Gem supplies the developer-facing framework Lumberyard uses to manage VR devices. Any time you switch on another [VR Gem](gems-system-gem-virtualreality.md) — such as [NullVR](gems-system-gem-nullvr.md), Oculus, or OpenVR — this gem must be enabled as well.

## Image Processing

### Image Processing

Switching on the Image Processing gem brings up the Texture Settings Editor, the tool you reach for to tailor and process image files and textures.

![[Enable the Image Processing gem to use the Texture Settings Editor.]]

For more information, see [Texture Settings Editor](texture-settings-editor.md).

## In\-App Purchases Gem

### In-App Purchases Gem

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

### Handling Responses to Queries and Purchases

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

## Enabling the Lightning Gem

### Enabling the Lightning Gem

The **Project Configurator** is where you switch the Lightning gem on. Since the Lightning Gem needs it, the Game Effect Gem has to be enabled too. The **Project Configurator** shows you each gem's dependencies. For more information, see [Creating Lumberyard projects](configurator-intro.md).

To enable the Lightning gem, see [Enabling Gems](gems-system-using-project-configurator.md).

## LyShine

### LyShine

Lumberyard's in-game UI system comes alive through the LyShine gem. That UI system is what lets you author responsive interfaces for your games.

![[The LyShine gem enables Lumberyard to use the in-game UI system.]]

**Note**
Every new Lumberyard project needs the LyShine gem, and it ships enabled.

For more information, see [Creating and Customizing Project User Interfaces](ui-editor-intro.md).
