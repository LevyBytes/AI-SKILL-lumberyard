# Getting Started With Game Development On The Cloud Gem Portal: Creating Dynamic Content

<a id="source-creating-dynamic-content"></a>

For livelier content, put Angular 2 directives to use in your `.html` and `.ts` files. To see it work, edit the `.html` and `.ts` files to add a test button to the Message of the Day Cloud Gem, as the example below shows.

In the `.html` file, add the markup below.

```
<h1> Hello welcome to my new gem! </h1>
<h2 *ngIf="testButton"> Why oh why would you touch that? </h2>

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

Styling cloud gems is done with ordinary CSS. To make that easier, the cloud gems shipped with Lumberyard build on the [Bootstrap 4](https://v4-alpha.getbootstrap.com/) CSS framework. Because you author with plain HTML tags, those tags inherit the CSS automatically, giving you a polished and uniform interface for free.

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


Prerequisites: [owning Getting Started With Game Development On The Cloud Gem Portal context](setting-up-your-environment.md).
