# Getting Started With Game Development On The Cloud Gem Portal

<a id="source-using-the-task-runner-explorer-optional"></a> <a id="source-troubleshooting"></a> <a id="source-creating-cloud-gems"></a> <a id="source-adding-base-files"></a> <a id="source-creating-typescript-files"></a> <a id="source-basic-cloud-gem"></a>

For running the gulp task, you can reach for [Task Runner Explorer], a Visual Studio UI extension that runs any grunt or gulp task or target.

**To use Task Runner Explorer**

1. In Visual Studio, right-click **gulpfile.js**.

1. Pick **Task Runner Explorer**. The tool then lists every current gulp task.

1. Double-click a task to start it.

1. To bring up a server, run **default** or **gulp serve** from the list of gulp **Tasks**.
Illustration: Run the default gulp task to start a server ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).

#### Troubleshooting

Should Visual Studio crash when you open a `.ts` file, check that no other Visual Studio plugins capable of opening `.ts` files are installed (QT Visual Studio and QT Linguist being two such examples).

### Creating Cloud Gems

You're now set to build cloud gems, which you can readily tweak and pass along to other game developers. Creating a cloud gem means adding base files and setting up your TypeScript, `.html`, and `.css` files.

### Adding Base Files

At a command prompt window, make a symbolic link pointing at your cloud gem source directory. That link should target the `cgp-resource-code` directory inside your cloud gem.

On Windows, the syntax is as follows.

```
mklink /J <Workspace Path>\dev\Gems\CloudGemFramework\v<N>\Website\CloudGemPortal\external\<gem-name> <Workspace Path>\dev\Gems\<gem-name>\AWS\cgp-resource-code
```

The example syntax below makes a symbolic link to the `cgp-resource-code` directory for the Message of the Day Cloud Gem.

```
mklink /J <Workspace Path>\dev\Gems\CloudGemFramework\v<N>\Website\CloudGemPortal\external\CloudGemMessageOfTheDay <Workspace Path>\dev\Gems\CloudGemMessageOfTheDay\AWS\cgp-resource-code
```

With that done, your file system is in place. You're ready to drop skeleton code into the TypeScript, `.html`, and `.css` files.

### Creating TypeScript Files

The Angular 2 version of [AngularJS] is what the Cloud Gem Portal is built on. [TypeScript] is the default language for Angular 2. TypeScript is a typed superset of JavaScript, and TypeScript files carry a `.ts` extension. Building your cloud gem calls for creating a handful of .ts files.

#### Basic Cloud Gem

The diagram below lays out the recommended directory structure for a basic cloud gem along with the `.ts` and other files it holds.

```
<gem name>
      <gem name>.ts
      <gem name>.module.ts
      api-handler.class.ts
      index.component.html
      index.component.scss
      index.component.ts
      index.ts
      model.class.ts
      thumbnail.component.html
      thumbnail.component.ts
```

**Basic Cloud Gem File Descriptions**

| File | Description |
| --- | --- |
| &lt;gem name&gt;.module.ts | The main cloud gem module. |
| `<gem name>.ts` | Required. The factory entry point for the gem. |
| api-handler.class.ts | A custom service API handler class. |
| index.component.html | HTML for the index component. |
| index.component.scss | Style sheet definition for the index component. |
| index.component.ts | The index component (the main component for the gem). |
| index.ts | The export barrel. |
| model.class.ts | Contains component model classes. |
| thumbnail.component.html | HTML markup for the thumbnail component that appears on the Cloud Gems page. |
| thumbnail.component.ts | The thumbnail component that appears on the Cloud Gems page. |


Prerequisites: [owning Getting Started With Game Development On The Cloud Gem Portal context](setting-up-your-environment.md).
