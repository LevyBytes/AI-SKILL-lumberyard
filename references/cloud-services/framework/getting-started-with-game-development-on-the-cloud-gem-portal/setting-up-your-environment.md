# Getting Started With Game Development On The Cloud Gem Portal

<a id="source-getting-started-with-game-development-on-the-cloud-gem-portal"></a> <a id="source-getting-started-with-game-development-on-the-cloud-gem-portal-1"></a> <a id="source-setting-up-your-environment"></a> <a id="source-installing-nodejs-and-git"></a> <a id="source-updating-packages-and-running-a-local-server"></a>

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
