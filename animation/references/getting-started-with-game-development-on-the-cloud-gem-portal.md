# Getting Started With Game Development On The Cloud Gem Portal

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### Getting Started With Game Development on the Cloud Gem Portal

As an introduction to game development on the Cloud Gem Portal (CGP), this tutorial covers how to:
+ Get your environment ready for the Cloud Gem Portal.
+ Build a cloud gem along with a dynamic Cloud Gem Portal.
+ Run your Cloud Gem Portal locally for testing.
+ Push your Cloud Gem Portal to AWS and see it in production.

### Setting Up Your Environment

Getting your environment ready covers installing Node.js packages and Git, creating a test URL, and configuring Microsoft Visual Studio should you be using it.

### Installing Node.js and Git

For programming, the Cloud Gem Portal relies on the Angular 2 version of [AngularJS], and for dependency management it relies on the Node.js package manager (npm).

**To install Node.js and git**

1. Grab Node.js from the [Node.js website] and install it.

1. Grab Git from the [Git download page] and install it.

1. Set up a [GitHub] account if you don't already have one. A GitHub account is needed to pull the GitHub packages for the Cloud Gem Portal and for the optional [jspm] package management tool. jspm manages packages for the [SystemJS universal module loader] and is built atop the dynamic [ES6 Module Loader].

### Updating Packages and Running a Local Server

At a command prompt, run the commands below to switch into the `CloudGemPortal` directory, install packages, and launch a [gulp] server. gulp is a toolkit that automates tedious or time-consuming programming chores.

**To update packages and run a local server**

1. Run the command below to switch into the `CloudGemPortal` directory.

```
   cd <Lumberyard directory path>\dev\Gems\CloudGemFramework\v<N>\Website\CloudGemPortal
   ```

1. Should you want JSPM, run the command below.

```
   npm install -g jspm
   ```

1. Run the commands below.

```
   npm install -g gulp
   npm install
   gulp serve
   ```

The `npm install` command pulls in the packages needed to run the Cloud Gem Portal website. On perforce, you'll have to check out the `package.json` and `config.js` files to make them writable. The `gulp serve` command runs the default gulp task to stand up a [browsersync] server. Running `npm install` again isn't necessary unless you add or update packages.

1. Output from the `gulp serve` command resembles the following.

```
   [  ] Access URLs:
   -----------------------------------
          Local: 
          External: 
   -----------------------------------
          UI: 
         UI External: 
   -----------------------------------
   ```

1. Launch a browser and go to ` A login page should come up.

### Creating an Administrator Account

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
![[Sample project settings string]]

Before signing in with your administrator credentials, you have to copy that project settings string into a file in your Cloud Gem Portal code.

1. Open `\dev\Gems\CloudGemFramework\v<N>\Website\CloudGemPortal\cgp_bootstrap.js` in a text editor for editing.

1. Assign the `cgpBootstrap` variable the project settings JSON string you generated, as the example below shows.
![[Set cgpBootstrap to your project settings string]]
**Note**
The HTTPS URL that got generated isn't needed. Take care not to paste it into the `cgp_bootstrap.js` file.

1. Save your changes.

1. With your browser pointed at ` sign in using the temporary administrator credentials that were generated.
![[Sign in to the Cloud Gem Portal]]

1. Because that password is temporary, set a new one.
![[Change password]]

Once you've changed the administrator password, you're signed in automatically and sent to the cloud gems page, which shows your active gems.
![[List of cloud gems]]

From here you can begin editing your code. Reload the site and your changes should show up.

For setting up Microsoft Visual Studio to build cloud gems, read the next section. To jump straight into building your own cloud gems, see [Creating Cloud Gems](#cloud-canvas-cgf-cgp-dev-gs-developing-cloud-gems).

### Microsoft Visual Studio Setup

Any text editor will do for editing your code, but Microsoft Visual Studio may be your preference for building cloud gems thanks to its Typescript support. To put Visual Studio 2017 to work on cloud gems, you set it up to work with Node.js, add a few TypeScript extensions, and optionally install Task Runner Explorer to run gulp tasks.

#### Configuring Visual Studio to Work with Node.js

Run through the steps below to set up Visual Studio to work with Node.js.

**To configure Visual Studio to work with Node.js**

1. From Visual Studio, open the `<lumberyard>\dev\Gems\CloudGemFramework\v<N>\Website\CloudGemPortal\Portal.csproj` solution file.

1. On the navigation bar, click **Tools**, **Options**, **Projects and Solutions**, **External Web Tools**.

1. So that Visual Studio can locate them, add your `nodejs` and `node_modules\.bin` directories to the external tools configuration. Path order counts here. Move your `nodejs` and `.node_modules/.bin` paths above the default Visual Studio paths, as the image below shows.
![[Expose Node.js directories to Visual Studio]]

#### Tools and Extensions Setup

After that, you have to install the TypeScript-related extensions for Visual Studio.

**To install TypeScript-related extensions**

1. Click **Tools**, **NuGet Package Manager**, **Manage NuGet Packages for Solution**.

1. Install these packages:
   + **angularjs.TypeScript.DefinitelyTyped**
   + **es6-shim.TypeScript.DefinitelyTyped**
   + **jquery.TypeScript.DefinitelyTyped**

![[Install NuGet packages]]

With these packages installed, you're set to create cloud gems in Visual Studio.

#### Using the Task Runner Explorer (Optional)

For running the gulp task, you can reach for [Task Runner Explorer], a Visual Studio UI extension that runs any grunt or gulp task or target.

**To use Task Runner Explorer**

1. In Visual Studio, right-click **gulpfile.js**.

1. Pick **Task Runner Explorer**. The tool then lists every current gulp task.

1. Double-click a task to start it.

1. To bring up a server, run **default** or **gulp serve** from the list of gulp **Tasks**.
![[Run the default gulp task to start a server]]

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
| <gem name>.module.ts | The main cloud gem module. |
| `<gem name>.ts` | Required. The factory entry point for the gem. |
| api-handler.class.ts | A custom service API handler class. |
| index.component.html | HTML for the index component. |
| index.component.scss | Style sheet definition for the index component. |
| index.component.ts | The index component (the main component for the gem). |
| index.ts | The export barrel. |
| model.class.ts | Contains component model classes. |
| thumbnail.component.html | HTML markup for the thumbnail component that appears on the Cloud Gems page. |
| thumbnail.component.ts | The thumbnail component that appears on the Cloud Gems page. |

#### Advanced Cloud Gem

When you intend to build a more elaborate cloud gem (say, one with lots of components, services, and pipes), the file structure below is what we suggest.

```
<gem name>
      <gem name>.ts
      <gem name>.module.ts
      component
            *.component.ts
            *.component.html
            *.component.scss
      module
            *.module.ts
      directive
            *.directive.ts
      service
            *.service.ts
      pipes
            *.pipe.ts
```

#### Example Starter Cloud Gem .ts Files

The example `.ts` files below are for the Message of the Day Cloud Gem.

```
// cloudgemmessageoftheday.module.ts
import { GemModule } from 'app/view/game/module/cloudgems/gem.module';
import { MessageOfTheDayIndexComponent, MessageOfTheDayThumbnailComponent } from './index'
import { GameSharedModule } from 'app/view/game/module/shared/shared.module'
import { NgModule } from '@angular/core';

/*
*  The Cloud Gem Angular 2 NgModule defines context for the cloud gem
*/
@NgModule({
    imports: [
        GameSharedModule,
        GemModule
    ],
    declarations: [
        MessageOfTheDayIndexComponent,
        MessageOfTheDayThumbnailComponent
    ],
    providers: [

],
    bootstrap: [MessageOfTheDayThumbnailComponent, MessageOfTheDayIndexComponent]
})
export class CloudGemMessageOfTheDayModule { }
```

```
// cloudgemmessageoftheday.ts
import { CloudGemMessageOfTheDayModule } from './index'
import { NgModule } from '@angular/core';

/*
*  Entry point for the cloud gem factory
*/
export function definition(context: any): NgModule {
    return CloudGemMessageOfTheDayModule;
}
```

```
// index.component.ts
import { Input, Component } from '@angular/core';
import { AbstractCloudGemIndexComponent } from 'app/view/game/module/cloudgems/class/index';

@Component({
    selector: 'message-of-the-day-index',
    template: `Welcome to the message of the day index page`
    // OR you can use a templateUrl: 'external/cloudgemmessageoftheday/index.component.html'
})
export class MessageOfTheDayIndexComponent extends AbstractCloudGemIndexComponent {
    @Input() context: any;  //REQUIRED

constructor() {
        super()
    }

//Your component controller code
}
```

```
// thumbnail.component.ts (without a REST API handler)
import { AbstractCloudGemThumbnailComponent, TackableStatus, TackableMeasure, Measurable } from 'app/view/game/module/cloudgems/class/index';
import { Component, Input, OnInit } from '@angular/core'
import { Observable } from 'rxjs/rx'

@Component({
    selector: 'cloudgemmessageoftheday-thumbnail',
    template: `
    <thumbnail-gem
        [title]="displayName"
        [cost]="'High'"
        [srcIcon]="srcIcon"
        [metric]="metric"
        [state]="state"
        >
    </thumbnail-gem>`
})
export class MessageOfTheDayThumbnailComponent implements AbstractCloudGemThumbnailComponent{
    @Input() context: any
    @Input() displayName: string = "Your first Cloud Gem";
    @Input() srcIcon: string = "https://m.media-amazon.com/images/G/01/cloudcanvas/images/message_of_the_day._V536715120_.png";

public state: TackableStatus = new TackableStatus();
    public metric: TackableMeasure = new TackableMeasure();

constructor() {
        super()
    }

ngOnInit() {
        this.report(this.metric)
        this.assign(this.state)
    }

public report(metric: Measurable) {
        metric.name = "My Metric";
        metric.value = "1million!";

new Observable<any>(observer => {
            setTimeout(() => {
                observer.next({
                    value: '100,000,000'
                });
            }, 3000);

setTimeout(() => {
                observer.complete();
            }, 1000);
        }).subscribe(response => {
            metric.value = response.value;
        })
    }

public assign(status: TackableStatus) {
        status.label = "My Status";
        status.styleType = "Enabled";

new Observable<any>(observer => {
            setTimeout(() => {
                observer.next({
                    status: 'Online'
                });
            }, 3000);

setTimeout(() => {
                observer.complete();
            }, 1000);
        }).subscribe(response => {
            status.label = response.status;
            status.styleType = response.status;
        })
    }

}
```

```
// index.ts (export barrel)
export * from './thumbnail.component'
export * from './index.component'
export * from './cloudgemmessageoftheday.module
```

#### Testing the Results

With your `.ts` files set up, you're ready to test the outcome. If your local server is running under `gulp serve` or `gulp serve-watch`, head to `localhost:3000`. Your new gem ought to show up in the **Cloud Gems** section.

![[Your cloud gem in the portal]]

Clicking the gem thumbnail brings up a blank page, but that's what to expect at this stage.

### Creating an HTML File

To confirm your gem works, add a header like the one below to your `.html` file.

```
<h1> Hello welcome to my new gem! </h1>
```

Reload the Cloud Gem Portal page, navigate to your gem, and your new text shows up.

![[HTML header showing]]

#### Creating Dynamic Content

For livelier content, put Angular 2 directives to use in your `.html` and `.ts` files. To see it work, edit the `.html` and `.ts` files to add a test button to the Message of the Day Cloud Gem, as the example below shows.

In the `.html` file, add the markup below.

```
<h1> Hello welcome to my new gem! </h1>
<h2 *ngIf="testButton"> Why oh why would you touch that? </h2>

```
<form>
    <button class="btn l-primary" (click)="testButton = !testButton">
        Check out this fancy button
    </button>
</form>
```

Edit your `.ts` file along the lines of the sample below.

```
export class Motd extends DynamicGem {
    ...
    private testButton: boolean;

ngOnInit() {
          this.testButton = false;
      }
}
```

Clicking the button produces the result captured in the image below.

### Creating a CSS File

Styling cloud gems is done with ordinary CSS. To make that easier, the cloud gems shipped with Lumberyard build on the [Bootstrap 4] CSS framework. Because you author with plain HTML tags, those tags inherit the CSS automatically, giving you a polished and uniform interface for free.

### Deploying Your Changes

Once the gem meets your expectations, push it up to AWS to confirm it behaves correctly. Rolling out your edits breaks down into three parts: bundling the changes, moving the files into a local AWS folder, and pushing both your cloud gem and the Cloud Gem Portal files up to AWS.

### 1. Packaging Your Changes

Bundle your edits by carrying out either of these actions:
+ In Visual Studio, run the gulp task `build_deploy`.
+ From a command line prompt, run `gulp build_deploy`.

That action bundles the three Cloud Gem Portal files `index.html`, `bundles\app.bundle.js`, and `bundles\dependencies.bundles.js`, then drops them into the `lumberyard\Gems\CloudGemFramework\AWS\www` publishing directory.

### 3. Uploading the Cloud Gem With Your Cloud Gem Portal Content

Confirm that your new cloud gem has already been added to the project through the Project Configurator before sending it up to AWS. The upload itself can run through one of two paths: a command-line prompt, or Lumberyard Editor.

**To push your cloud gem along with its Cloud Gem Portal content up to AWS from Lumberyard Editor**

1. Within Lumberyard Editor, follow **AWS**, **Cloud Canvas**, **Resource Manager**.

1. Beneath **Administration**, **Deployments**, select the deployment that is active. Should none exist yet, make one before continuing.

1. Choose **Upload All Resources**.

1. Once the upload finishes, in Lumberyard Editor pick **AWS**, **Open Cloud Gem Portal** to reach the portal you just published. The live site should now reflect your edits.

**To push your cloud gem along with its Cloud Gem Portal content up to AWS from a command line prompt**

1. Refresh every file under the cloud's `Gems\cgp-resource-code` directory by issuing this command:

```
   lmbr_aws cloud-gem-framework upload-portal
   ```

1. Sync your Amazon S3 Cloud Gem Portal bucket with the newest contents of your `lumberyard\Gems\CloudGemFramework\AWS\www` directory by running the command below.

```
   lmbr_aws cloud-gem-framework upload-portal --project
   ```

### Summary

Over the course of this walkthrough, you completed these steps:

1. Brought a gem into the `CloudGemPortal` framework.

1. Authored the three required `.js`, `.html`, and `.css` files with TypeScript and Angular 2.

1. Pushed your edits to Amazon S3 by way of Lumberyard Editor.

1. Confirmed your edits in production.
