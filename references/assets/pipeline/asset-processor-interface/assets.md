# Asset Processor Interface: Assets, Source assets, Product assets, Logs, Shaders, Connections, Tools

<a id="source-assets"></a> <a id="source-source-assets"></a> <a id="source-product-assets"></a> <a id="source-logs"></a> <a id="source-shaders"></a> <a id="source-connections"></a> <a id="source-tools"></a>

The **Assets** tab spreads out information about the assets belonging to your active project, the asset's name, the files the resource compiler turns out, and dependencies among them. On top of source assets, you can browse the generated assets too and chase down any missing dependencies.

### Source assets

Open the **Source Assets** view of the **Assets** tab and it shows the assets gathered during processing, letting you explore their dependencies, products, and related jobs, and force a rebuild when you need one.

A – Search bar
Hunt for assets here. This search bar shows up in the Source Assets view as well as the Product Assets one. It matches partial file names and accepts regular expressions, behaving identically across the **Source Assets** and **Product Assets** views.

B – Source asset list
Every source asset matching the active search filter. With the search blank, it lists all the source assets the project draws on.

C – Asset information
The fine-grained detail for whichever asset is currently picked in the list, including its name, the folder holding it on disk, and the GUID the Lumberyard asset system assigns it.

D – Products
The compiled products built out of the source asset. Click the popout icon beside a product name to jump straight to that asset in the **Product Assets** view.

E – Outgoing source dependencies
Every source asset that needs an output from this one before it can process. See [Why define product dependencies?](../../bundling/what-is-the-amazon-lumberyard-asset-bundler/prerequisites-to-use-the-asset-bundler.md) for more information on product dependencies.

F – Incoming source dependencies
Every source asset whose jobs have to finish before this asset can be processed. See [Why define product dependencies?](../../bundling/what-is-the-amazon-lumberyard-asset-bundler/prerequisites-to-use-the-asset-bundler.md) for more information on product dependencies.

### Product assets

A – Product asset list
Every product asset matching the active search filter. With the search blank, it lists all the products on hand.

B – Asset information
The detail for the product asset, covering its GUID, when the product was last built, the job type behind it, the platform it was produced for, and the source asset that served as its main input.

C – Outgoing product dependencies
Every product asset that hinges on this one. For your project to run and ship correctly, all of them have to land in the final bundle. See [Why define product dependencies?](../../bundling/what-is-the-amazon-lumberyard-asset-bundler/prerequisites-to-use-the-asset-bundler.md) for more information on product dependencies.

D – Outgoing unmet path product dependencies
The product assets this one leans on that are hardcoded paths the Lumberyard runtime loads. Since the asset processor doesn't always generate these products, they get filed under their own dependency category. See [Hardcoded File Loads](../resolving-missing-assets/missing-product-dependencies.md) for information on resolving path product dependency issues.

E – Incoming product dependencies
The product assets that this product leans on. For your project to run and be distributed correctly, every one of them has to be in the final bundle. See [Why define product dependencies?](../../bundling/what-is-the-amazon-lumberyard-asset-bundler/prerequisites-to-use-the-asset-bundler.md) for more information on product dependencies.

F – Missing dependency scanner
Run the missing dependency scanner from inside the Asset Processor. See [Using the Missing Dependency Scanner](../using-the-missing-dependency-scanner/taking-action.md) for more information.

### Logs

The **Logs** tab reports events from the Asset Processor's own internal workings rather than logs for processing any individual asset. What's here comes in handy when you need to troubleshoot the Asset Processor itself.

Right-click to access the **Logs** context menu.

### Shaders

The **Shaders** tab shows a table of information about shader compiler proxies, and shader failures turn up here. For more information, see [Shader Compiler Proxy](../../../rendering/shaders/shader-compiler-proxy.md).

### Connections

The **Connections** tab lists the devices and programs the Asset Processor is connected to along with their platform. Approved connections go in the **White Listed Connections** box and rejected ones in **Rejected Connections**.

Under the **Enabled** column of the **Active Connections** table, automatic connections read **Auto**, meaning the Asset Processor set them up itself; Asset Builder connections are one example. Connections you create yourself instead show a check box. Tick it and the Asset Processor will keep trying to reconnect to them. These custom connections suit special cases, like reaching mobile devices outside a company's internal network.

A connection you made yourself can be edited or removed, and you can add new ones as well.

### Tools

The **Tools** tab is where you steer how your assets get scanned. Reach for **Faster Scanning Mode** when a full asset scan isn't needed. For more information, see [Enabling Asset Processor's Faster Scanning Mode](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-processor-faster-scanning.md).


Prerequisites: [owning Asset Processor Interface context](jobs.md).
