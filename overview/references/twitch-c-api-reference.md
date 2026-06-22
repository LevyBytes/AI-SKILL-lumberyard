# Twitch C Api Reference, Twitchapinotifybus, Twitchapirequestbus, Engaging Broadcasters And Viewers On Twitch ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Twitch C\+\+ API Reference; TwitchApiNotifyBus; TwitchApiRequestBus; Engaging Broadcasters and Viewers on Twitch; Changing the Canvas Size; Loading Canvases in Lua; Navigating the Viewport; Adding Texture Atlases to a UI Canvas; Creating a Texture Atlas; Toolbar; Uninstalling Amazon Lumberyard; Adding Vegetation Bending Effects; Adding Grass; Painting to Add Grass.

## Twitch C\+\+ API Reference

### Twitch C++ API Reference

Two EBus's in Lumberyard stand in for the Twitch API and its RESTful functions:
+ **TwitchApiRequestBus**
+ **TwitchApiNotifyBus**

**Note**
On the legacy Twitch v5 Gem, those EBus's are instead the **TwitchRequestBus** and the **TwitchNotifyBus**.

The EBus is the interface through which RESTful requests reach the Twitch API. Every function in the [Twitch API Reference] has a matching call on the `TwitchApiRequestBus` that queues up an HTTP request. Beyond those, the Twitch API Gem adds further EBus functions, detailed in the sections that follow.

For background on working with event buses in Lumberyard, see [Working with the Event Bus (EBus) system](ebus-intro.md).

Every call you make on the `TwitchApiRequestBus` produces a response that you can subscribe and listen to over the `TwitchApiNotifyBus`. Since the calls run asynchronously, there is no guarantee the responses come back in the order you sent them. A typical response carries this data:
+ a unique `TwitchApi::ReceiptId`
+ a `TwitchApi::ResultCode`
+ data from the JSON response

Matching a response to its request is a matter of comparing the `ReceiptId` on your requests against the `ReceiptId` on the responses.

Whether the call succeeded comes down to whether `result.m_result` equals `ResultCode::Success`.

You will find the requested data in `result.m_value.m_data`. Parsing the JSON that the Twitch API returns into these data structs is handled by the TwitchApi Gem. Lumberyard's BehaviorContext also reflects these structs, making them fully usable from Lua and ScriptCanvas. Keep in mind the structs do not always mirror the JSON response format Twitch returns; some have been compacted to cut down on layers.

Example handler for **GetExtensionAnalytics**.

```
void OnGetExtensionAnalytics(const ExtensionAnalyticsResult& result) override
{
    // Check to see if this is the response we're looking for.
    if( result.GetId() == sentRequest.GetID() )
    {
        // Display Extension Analytics info. Note this call can return multiple results.
        cout << "Request Twitch Extension Analytics Info" << endl;
        if(result.m_result == TwitchApi::ResultCode::Success)
        {
            // Iterate through all results
            for (const TwitchApi::ExtensionAnalyticsDatum& datum : result.m_value.m_data)
            {
                cout << " Extension Id   : " << datum.extension_id << endl;
                cout << " Type           : " << datum.type << endl;
                cout << " URL            : " << datum.url << endl;
                cout << " Started-At Time: " << datum.started_at << endl;
                cout << " Ended-At Time  : " << datum.ended_at << endl;
            }
        }
        else
        {
            cout << "Failed Result: " << result.m_result << endl;
        }
    }
}
```

The JSON response delivered by the Twitch API is what fills out `ExtensionAnalyticsResult`. That JSON response would have looked like this:

```
{
   "data": [
      {
         "extension_id": "abcdefg",
         "URL": "https://my.twitch.test/123",
         "type": "overview_v1",
         "date_range": {
            "started_at": "2018-04-30T00:00:00Z",
            "ended_at": "2018-05-01T00:00:00Z"
         }
      }
   ]
}
```

Notice the JSON nests `started_at` and `ended_at` inside the `date_range` object. For this call the TwitchApi Gem flattens the response struct by dropping `date_range` and sitting `started_at` and `ended_at` alongside the remaining data. By design, the TwitchApi Gem aims to keep structs as slim as it can, so any given response struct can be a trimmed-down take on the JSON response.

**Topics**
+ [TwitchApiRequestBus](twitch-api-ebus-request-bus.md)
+ [TwitchApiNotifyBus](twitch-api-ebus-notify-bus.md)

## TwitchApiNotifyBus

### TwitchApiNotifyBus

For every request function on the `TwitchApiRequestBus`, the `TwitchApiNotifyBus` carries a matching handler function, among them the callbacks below that pair with the request functions the TwitchApi Gem defines.

### AppAccessTokenNotify

Notification raised the moment the Twitch app access OAuth token gets set.

**Usage Example**

```
// Event gets broadcast.
TwitchApiNotifyBus::QueueBroadcast(&TwitchApiNotifyBus::Events::AppAccessTokenNotify, rAppAccessToken);

// Event handled in override of TwitchApi::TwitchApiNotifications::AppAccessTokenNotify.
void AppAccessTokenNotify(const AZStd::string& appAccessToken)
{
    // Do something with the app access OAuth token.
}
```Parameters

*token (AZStd::string)*
The Twitch app access OAuth bearer token.

**Return**
No return value.

### UserAccessTokenNotify

Notification raised the moment the Twitch user access OAuth token gets set.

**Usage Example**

```
// Event gets broadcast.
TwitchApiNotifyBus::QueueBroadcast(&TwitchApiNotifyBus::Events::UserAccessTokenNotify, rUserAccessToken);

// Event handled in override of TwitchApi::TwitchApiNotifications::UserAccessTokenNotify.
void UserAccessTokenNotify(const AZStd::string& userAccessToken)
{
    // Do something with the user access OAuth token.
}
```Parameters

*token (AZStd::string)*
The Twitch user access OAuth bearer token.

**Return**
No return value.

### UserIdNotify

Notification raised the moment the Twitch user ID gets set.

**Usage Example**

```
// Event gets broadcast.
TwitchApiNotifyBus::QueueBroadcast(&TwitchApiNotifyBus::Events::UserIdNotify, rUserId);

// Event handled in override of TwitchApi::TwitchApiNotifications::UserIdNotify.
void UserIdNotify(const AZStd::string& userId)
{
    // Do something with the user ID.
}
```Parameters

*userId (AZStd::string)*
The Twitch User ID.

**Return**
No return value.

## TwitchApiRequestBus

### TwitchApiRequestBus

The `TwitchApiRequestBus` carries functions matching their counterparts from the [Twitch API Reference], along with the extra functions below.

### SetApplicationID

Assigns the Twitch application ID. Call it before any other API operation, and only once. This call sends back no notification.

**Usage Example**

```
/*
** Set a string to hold our Twitch Application ID.
*/

AZStd::string applicationId = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetApplicationId, applicationId);
```Parameters

*applicationID (AZStd::string)*
The Twitch application ID that you obtain from Twitch when you create an application.

**Return**
No return value.

### SetAppAccessToken

Assigns the Twitch app access OAuth token. Setting it raises a fresh `AppAccessTokenNotify` event on the `TwitchApiNotifyBus` EBus and invokes `TwitchApi::TwitchApiNotifications::AppAccessTokenNotify()`.

**Usage Example**

```
/*
** Set a string to hold our Twitch app access OAuth bearer token.
*/

AZStd::string appToken = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetAppAccessToken, appToken);
```Parameters

*token (AZStd::string)*
The Twitch app access OAuth bearer token.

**Return**
No return value.AppAccessTokenNotify Callback

*token (`AZStd::string`)*
The Twitch app access OAuth token that was set.

### SetUserAccessToken

Assigns the Twitch user access OAuth token. Setting it raises a fresh `UserAccessTokenNotify` event on the `TwitchApiNotifyBus` EBus and invokes `TwitchApi::TwitchApiNotifications::UserAccessTokenNotify()`.

**Usage Example**

```
/*
** Set a string to hold our Twitch user access OAuth bearer token.
*/

AZStd::string userToken = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetUserAccessToken, userToken);
```Parameters

*token (AZStd::string)*
The Twitch user access OAuth bearer token.

**Return**
No return value.UserAccessTokenNotify Callback

*token (`AZStd::string`)*
The Twitch user access OAuth token that was set.

### SetUserId

Assigns the Twitch user ID. Setting it raises a fresh `UserIdNotify` event on the `TwitchApiNotifyBus` EBus and invokes `TwitchApi::TwitchApiNotifications::UserIdNotify()`.

**Usage Example**

```
/*
** Set a string to hold our Twitch user ID.
*/

AZStd::string userId = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetUserId, userId);
```Parameters

*userId (AZStd::string)*
The Twitch User ID. This can be obtained from Twitch by querying a user name.

**Return**
No return value.UserIdNotify Callback

*userID (`AZStd::string`)*
The user ID that was set.

### GetApplicationId

Retrieves the cached Twitch application Id. No notification comes from this call.

**Usage Example**

```
/*
** Get our Twitch Application ID.
*/

AZStd:string applicationId;

TwitchApi::TwitchApiRequestBus::BroadcastResult(applicationId, &TwitchApiRequests::GetApplicationId);
```

**Parameters**
No parameters.Return

*applicationId (AZStd::string)*
The Twitch application ID. This is obtained from Twitch when you create the application.

### GetAppAccessToken

Retrieves the cached Twitch app access OAuth token. No notification comes from this call.

**Usage Example**

```
/*
** Get the Twitch app access OAuth bearer token.
*/

AZStd:string oAuthToken;

TwitchApi::TwitchApiRequestBus::BroadcastResult(oAuthToken, &TwitchApiRequests::GetAppAccessToken);
```

**Parameters**
No parameters.Return

*oAuthToken (AZStd::string)*
The Twitch app access OAuth bearer token.

### GetUserAccessToken

Retrieves the cached Twitch user access OAuth token. No notification comes from this call.

**Usage Example**

```
/*
** Get the Twitch user access OAuth bearer token.
*/

AZStd:string oAuthToken;

TwitchApi::TwitchApiRequestBus::BroadcastResult(oAuthToken, &TwitchApiRequests::GetUserAccessToken);
```

**Parameters**
No parameters.Return

*oAuthToken (AZStd::string)*
The Twitch user access OAuth bearer token.

### GetUserId

Retrieves the cached Twitch user ID. No notification comes from this call.

**Usage Example**

```
/*
** Get the Twitch user ID.
*/

AZStd:string userId;

TwitchApi::TwitchApiRequestBus::BroadcastResult(userId, &TwitchApiRequests::GetUserId);
```

**Parameters**
No parameters.Return

*userId (AZStd::string)*
The Twitch user ID.

## Engaging Broadcasters and Viewers on Twitch

### Engaging Broadcasters and Viewers on Twitch

Thanks to Lumberyard's Twitch integration, you can create games that connect with both broadcasters and viewers on Twitch.

**Twitch ChatPlay**
Lumberyard's Twitch ChatPlay feature lets you craft gameplay that responds to Twitch viewers in real time. As examples, you might build a game where viewers vote on what happens, hand power-ups to the players they favor, or shift the level according to how many viewers are watching the player.

**Twitch JoinIn**
Lumberyard's Twitch JoinIn feature lets you create multiplayer games in which Twitch broadcasters can invite fans to play right alongside them. After an invite, a fan drops into the broadcaster's game with one click in the Twitch chat channel while everyone else keeps watching.

**Twitch API**
The Twitch API in Lumberyard draws on the publicly available RESTful functions laid out in the [Twitch API reference]. Each such function maps to a call on Lumberyard's **TwitchApiRequestBus** that queues an HTTP request, and you watch for the reply over the **TwitchApiNotifyBus**.

### Prerequisites

Adding Twitch support to your Lumberyard project through the Twitch gem requires that you:
+ Be authorized as a Twitch development partner. To register, visit the Twitch Developer Portal at .

**Topics**
+ [Prerequisites](#gems-system-gem-twitch-prerequisites)
+ [Twitch ChatPlay System](chatplay-intro.md)
+ [Twitch C++ API Reference](twitch-api-ebus.md)

## Changing the Canvas Size

### Changing the Canvas Size

Adjust your game UI canvas size to get a sense of how it might appear on other displays and devices at different resolutions. Whatever size you save the canvas at becomes the reference size for the **Scale to Device** action.

**To change the canvas size**

1. Click the arrow next to the resolution on the toolbar to bring up a list of canvas sizes commonly used across various platforms.
![Image not found]

1. Pick the size you want, or click **Other** to type in a custom canvas size.
![Image not found]

**Tip**
You can tailor which canvas sizes show up in the list by editing a `JSON` file kept locally on your machine. On Windows, that canvas size presets file lives here:
`C:\Users\<UserName>\AppData\Local\Amazon\Lumberyard\size_presets.json`

## Loading Canvases in Lua

### Loading Canvases in Lua

The Lua scripting language can load and unload UI canvases for you. For more, see [Loading Canvases in Lua] in the *Amazon Lumberyard Legacy Reference*.

## Navigating the Viewport

### Navigating the Viewport

A checkerboard rectangle sitting on a dark gray backdrop is what the **UI Editor** presents to you.

The checkerboard squares stand for the empty area inside the UI canvas, while the dark gray surrounds it as the region beyond the canvas. Whatever you place inside the canvas area shows up once the canvas is loaded at runtime.

**To zoom in or out on a UI canvas**

Pick any one of these:
+ Mouse – Roll the mouse wheel.
+ Keyboard – Hit **Ctrl +** or **Ctrl -**.
+ Menu – Open **View**, then pick **Zoom In** or **Zoom Out**.
+ Toolbar – Type a percentage into the **Zoom** box, or nudge the up and down arrows.

**To pan the view on a UI canvas while dragging the canvas with the left mouse button**
+ Hover over the canvas and drag with the middle mouse button.
+ Hold the space bar down as you drag the canvas.

**To toggle common zoom settings**

Pick any one of these:
+ Fit canvas to current view (default) – Hit **Ctrl+0**, or go **View**, **Fit Canvas**.
+ View canvas at actual size – Hit **Ctrl+1**, or go **View**, **Actual Size**.

## Adding Texture Atlases to a UI Canvas

### Adding Texture Atlases to a UI Canvas

The **UI Editor** is where you attach texture atlases to a UI canvas.

**To add texture atlas references to a UI canvas**

1. Make sure nothing is selected in the UI Editor so the **Properties** pane is showing the properties for **UI Canvas**.

1. Under **Editor settings**, find the **Texture atlases** property, which holds the atlases the UI canvas loads.

1. Beside **Texture atlases**, click the plus (**+**) sign to add one or more texture atlas child elements—each atlas you attach to the canvas needs its own child element.

1. For an element you added, click the **Browse** (**...**) button.

1. Pick the texture atlas for that element and click **OK**.

The atlas you attached then shows up in the list.

1. Click an element's (**X**) icon to drop it.

1. Click the **Remove all elements** (**☐**) icon to clear every element from the **Texture atlases** property.

## Creating a Texture Atlas

### Creating a Texture Atlas

Making a texture atlas means authoring a texture atlas (`.texatlas`) file. That file is plain text listing which image files belong in the atlas, and the Asset Processor builds any file carrying the `.texatlas` extension automatically.

### Texture Atlas File Format

Within the `.texatlas` file each line is a command run one after another in order. Blank lines get skipped.

**Comments**
A line beginning with `//` is treated as a comment.

**Example**

```
// This is a comment that is ignored.
```

**Properties**
A line containing an equals (`=`) sign counts as a property assignment. Any property you leave unset keeps its default.

The table below lists the properties you can configure.

| Property | Default Value | Purpose |
| --- | --- | --- |
| maxdimension | 4096 | The maximum width and height of the output texture atlas. |
| padding | 1 | The minimum number of extra pixels around each texture in the texture atlas. For compression purposes, the edge pixels of each texture are duplicated. The amount of duplication is determined by the calculation image_size + padding rounded up to the nearest compression unit of four. |
| poweroftwo | false | Whether the width and height of the output texture atlas is a power of two. If [PVRTC] compression is used for iOS, the output texture is a power of two regardless of this setting. |
| square | false | Whether the width and height of the output texture atlas is the same. If PVRTC compression is used for iOS, the output texture is a square regardless of this setting. |
| unusedcolor | #3CB371FF | The color for the unused space in the output texture atlas. |
| whitetexture | true | Whether to include a white texture with a path name of WhiteTexture in the output texture atlas. |
| presetname | TextureAtlas | The preset to use for image processing. If TextureAtlas is used as the `presetname`, either explicitly or by default, images will be compressed. This compression can lead to loss of image quality. |

Keep these points in mind as you assign property values:
+ Whitespace is permitted.
+ Property names and their values ignore case.
+ When the same property is assigned twice, only the final assignment counts.
+ Each of the following triggers an error to the Asset Processor and fails the asset processing job:
  + Unrecognized properties
  + Properties with incorrect values
  + Lines with more than one equal (=) symbol

**File Paths**
A line giving a path to an image file pulls that image into the atlas. Such paths may be relative to any watch folder the Asset Processor scans for assets. A line pointing at a file that won't load reports an error to the Asset Processor and fails the job. Any line that's neither a comment nor a property is taken to be an image file path.

**Example**

```
UI/Textures/LyShineExamples/button.tif
```

### Updating a Texture Atlas

Whenever a texture within the atlas changes, or an existing source `.texatlas` file changes, the Asset Processor rebuilds the atlas on its own.

### Texture Atlas Output Files

Two files come out of the Asset Processor to represent an atlas: a `.dds` file and a `.texatlasidx` file. The `.dds` holds a texture containing all the images named in the `.texatlas` file, while the `.texatlasidx` keeps coordinate and other image data.

## Toolbar

### Toolbar

### Interaction Modes

The **UI Editor** toolbar carries interaction modes. Whichever mode is active dictates how you can work with the UI elements on your canvas.

**Select**
Pick elements on your canvas. Here, selecting is the only thing you can do to UI elements.

**Move**
Pick and reposition UI elements. Moving an element changes its offset. While in **Move** mode the anchor widget is visible but disabled, so you can't interact with it.
The ways to move UI elements are:
+ Pick an element and drag it to a new spot.
+ Grab a single axis (X, Y, or Z) on the axis gizmo and drag along just that axis.
+ Nudge the chosen element with the keyboard arrows.
+ Select several elements and line them up via the [Alignment Tool](#ui-editor-toolbar-alignment-tool).

**Rotate**
Pick and rotate UI elements.

**Resize**
Pick and resize UI elements. Resizing alters the element's offsets.

**Anchor**
Pick and move UI elements by their anchors. With one element selected, the anchor widget turns blue and you can work directly with that element; with several selected, the anchor widget is disabled.
While in **Anchor** mode you manipulate UI elements the same way as in **Move** mode.

### Alignment Tool

The alignment tool is a cluster of buttons on the **UI Editor**'s toolbar.

These tools switch on once your interaction mode is **Move** or **Anchor** and you've selected two or more movable elements.

**Note**
One kind of element you can't move is one governed by a parent layout element.

These tools let you align elements by matching up their:
+ Top edges
+ Elements' horizontal centers
+ Bottom edges
+ Left edges
+ Elements' vertical centers
+ Right edges

**To align objects**

1. Choose one of these interaction modes:
   + **Move**
   + **Anchor**

1. On your canvas, pick two or more movable elements.

The toolbar's alignment tools switch on.

1. Click an alignment button.

How the alignment tool repositions elements hinges on your active interaction mode. Under **Move**, elements shift by their offsets; under **Anchor**, they shift by their anchors.

Picturing a bounding rectangle helps clarify how the alignment tool decides where elements land.

Imagine a gray bounding rectangle wrapping around the elements inside it.

Align vertically by the elements' centers and they all center on the bounding rectangle's center, which keeps its original spot.

Align vertically by the elements' right edges and each element's right edge lines up with the bounding rectangle's right edge.

## Uninstalling Amazon Lumberyard

### Uninstalling Amazon Lumberyard

To remove Lumberyard, uninstall it through the Windows Control Panel. Uninstalling clears out the Lumberyard Setup Assistant, Project Configurator, and Lumberyard Editor.

**To uninstall Lumberyard**

1. Head to the **Control Panel** and open the list of programs installed on your computer.

1. Click **Lumberyard_*your_version*** and then choose **Uninstall**.

1. At the Lumberyard Setup prompt, choose **Uninstall**.

Once it finishes, the **Uninstall Successfully Completed** message shows up.

## Adding Vegetation Bending Effects

### Adding Vegetation Bending Effects

Three techniques are available in Lumberyard for giving vegetation believable bending motion:
+ **Touch (Collision) Bending** – sway on bigger plants triggered when players bump or push through the branches
+ **Detail (Wind) Bending** – true-to-life wind motion on bigger plants, driven by painted vertex colors together with the environment's wind settings
+ **Automerged (Wind) Bending** – true-to-life wind motion on grass, driven by the vegetation's own properties plus the environment's wind settings

Touch and detail bending effects can be combined; a player might, for instance, push past a branch that's also swaying in the breeze. For objects such as grass, use automerged bending on its own.

In terms of cost, detail bending is the cheapest, touch bending costs more, and automerged bending is the most expensive of the three.

**Topics**
+ [Adding Touch (Collision) Bending Effects](vegetation-bending-touch-intro.md)
+ [Adding Detail Bending Effects](vegetation-bending-detail-intro.md)
+ [Using AutoMerged Wind Bending Effects](vegetation-bending-automerged-intro.md)

## Adding Grass

### Adding Grass

Realistic grass can be added to the terrain throughout your environment level. Drag to place and rapidly paint the whole terrain, or click clump-by-clump for the tightest control and the best-looking results.

**Topics**
+ [Adding Grass Manually](vegetation-grass-manual.md)
+ [Painting to Add Grass](vegetation-grass-procedural.md)

## Painting to Add Grass

### Painting to Add Grass

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Dragging the mouse lets you quickly cover every bit of your level's terrain with grass. The texture layer tied to the vegetation object governs where this placement method works, so painted vegetation appears anywhere that texture layer shows. It's a fast way to blanket a large area in grass automatically.

**Note**
Painting a level with grass uses up 8 MB of memory cache.

**To add grass by painting**

1. On the **Terrain** tab of the **Rollup Bar**, click **Vegetation**.

1. Beneath **Vegetation**, click **Add Vegetation Object**.

1. From **Preview**, choose a fitting asset.

1. Click to drop the grass onto your terrain.

1. Beneath the **Use on Terrain Layers** parameter, tick the check box for your asset. Grass should now blanket the terrain.
