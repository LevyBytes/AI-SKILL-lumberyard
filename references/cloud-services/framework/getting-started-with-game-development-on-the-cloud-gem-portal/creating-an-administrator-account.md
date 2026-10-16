# Getting Started With Game Development On The Cloud Gem Portal

<a id="source-creating-an-administrator-account"></a> <a id="source-microsoft-visual-studio-setup"></a> <a id="source-configuring-visual-studio-to-work-with-nodejs"></a> <a id="source-tools-and-extensions-setup"></a>

At this point you can set up an administrator account so you're able to sign in on the page you just opened.

**To create an administrator account**

1. At a command prompt window, enter:

```
   cd Lumberyard_directory\dev
```

```
   lmbr_aws cloud-gem-framework cloud-gem-portal --show-configuration --show-url
```

Running these commands sets up an administrator account so you can sign in. It also produces a project settings JSON string plus an HTTPS URL. The project settings string is the text sitting between the `{}` braces, as the example below shows.
Illustration: Sample project settings string ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).

Before signing in with your administrator credentials, you have to copy that project settings string into a file in your Cloud Gem Portal code.

1. Open `\dev\Gems\CloudGemFramework\v<N>\Website\CloudGemPortal\cgp_bootstrap.js` in a text editor for editing.

1. Assign the `cgpBootstrap` variable the project settings JSON string you generated, as the example below shows.
Illustration: Set cgpBootstrap to your project settings string ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).
**Note**
The HTTPS URL that got generated isn't needed. Take care not to paste it into the `cgp_bootstrap.js` file.

1. Save your changes.

1. With your browser pointed at ` sign in using the temporary administrator credentials that were generated.
Illustration: Sign in to the Cloud Gem Portal ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).

1. Because that password is temporary, set a new one.
Illustration: Change password ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).

Once you've changed the administrator password, you're signed in automatically and sent to the cloud gems page, which shows your active gems.
Illustration: List of cloud gems ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).

From here you can begin editing your code. Reload the site and your changes should show up.

For setting up Microsoft Visual Studio to build cloud gems, read the next section. To jump straight into building your own cloud gems, see [Creating Cloud Gems](using-the-task-runner-explorer-optional.md).

### Microsoft Visual Studio Setup

Any text editor will do for editing your code, but Microsoft Visual Studio may be your preference for building cloud gems thanks to its Typescript support. To put Visual Studio 2017 to work on cloud gems, you set it up to work with Node.js, add a few TypeScript extensions, and optionally install Task Runner Explorer to run gulp tasks.

#### Configuring Visual Studio to Work with Node.js

Run through the steps below to set up Visual Studio to work with Node.js.

**To configure Visual Studio to work with Node.js**

1. From Visual Studio, open the `<lumberyard>\dev\Gems\CloudGemFramework\v<N>\Website\CloudGemPortal\Portal.csproj` solution file.

1. On the navigation bar, click **Tools**, **Options**, **Projects and Solutions**, **External Web Tools**.

1. So that Visual Studio can locate them, add your `nodejs` and `node_modules\.bin` directories to the external tools configuration. Path order counts here. Move your `nodejs` and `.node_modules/.bin` paths above the default Visual Studio paths, as the image below shows.
Illustration: Expose Node.js directories to Visual Studio ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).

#### Tools and Extensions Setup

After that, you have to install the TypeScript-related extensions for Visual Studio.

**To install TypeScript-related extensions**

1. Click **Tools**, **NuGet Package Manager**, **Manage NuGet Packages for Solution**.

1. Install these packages:
   + **angularjs.TypeScript.DefinitelyTyped**
   + **es6-shim.TypeScript.DefinitelyTyped**
   + **jquery.TypeScript.DefinitelyTyped**

Illustration: Install NuGet packages ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-cgp-dev-gs.md)).

With these packages installed, you're set to create cloud gems in Visual Studio.


Prerequisites: [owning Getting Started With Game Development On The Cloud Gem Portal context](setting-up-your-environment.md).
