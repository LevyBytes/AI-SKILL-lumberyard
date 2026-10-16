# Lumberyard UI 2\.0 Developer Documentation

<a id="source-lumberyard-ui-20-developer-documentation"></a> <a id="source-lumberyard-ui-20-developer-documentation-1"></a> <a id="source-what-is-lumberyard-ui-20"></a> <a id="source-ui-20-overview"></a> <a id="source-review-the-ui-20-components"></a>

Lumberyard's editors and tools are driven by UI 2.0, the user interface framework that shipped with Amazon Lumberyard version 1.25. Built on the C++ Qt UI library, it can be extended so you can add your own customizations and modifications.

### What is Lumberyard UI 2.0?

The purpose behind UI 2.0 is to make workflows easy to use and to help your game designers and developers turn ideas into fast simulations. As we built the new LumberyardUI, four tenets guided us:
+ Efficiency
+ Accessibility
+ Familiarity
+ Modularity

We delivered on that by giving you a full kit of Qt-based interface building blocks, letting you assemble tools that suit your own purposes while preserving one consistent, standardized UI experience right across the Lumberyard Editor.

As you build tools, you can reach for the same controls now in use throughout Lumberyard, which include these elements:
+ Breadcrumbs
+ Browse edit *(input field with button)*
+ Button
+ Card
+ Check box / toggle switch
+ Color picker and color label
+ Combo box
+ Filtered search widget
+ Gradient slider
+ Hyperlinks
+ Line edit
+ Menu
+ Progress indicators
+ Radio buttons
+ Reflected property editor
+ Scrollbar
+ Segment control
+ Slider
+ Sliders with combo box
+ Spin-box *(Line edit with drag support)*
+ Vector input spin-box
+ Splitter
+ Styled dock widget
+ Tabs
+ Table view
+ Toolbar
+ Tree view
+ Typography

### UI 2.0 overview

From Lumberyard 1.25 onward, developers can tap Lumberyard's custom Qt widget library to build their own developer tools and to reshape existing ones so they fit in with the rest of the Lumberyard Editor's experience. We have layered a set of styles and interaction patterns on top of the Qt framework — the C++-based library that Lumberyard depends on for its UI. To learn more about how UI 2.0 operates and about UI component development, see the [Amazon Lumberyard UI Extensions Guide]

### Review the UI 2.0 components

Before starting, confirm that Lumberyard 1.25 or later is installed on your machine.

**To review the UI components**

1. Open File Explorer and head to your build directory. (For instance, **C:\{your-lumberyard-installation-path}\{version}\dev\Bin64vc141\** or **Bin64vc142\**.)
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui20.md)

1. Double-click **AmazonQtControlGallery.exe** to launch the `UI 2.0 Qt Control Gallery` app.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui20.md)

1. Page through with the main dropdown menu. For each component, the right column gives a live preview of how that widget behaves inside the Lumberyard Editor or your own tool, while the left column shows the code that produced it.
**Note**
The Gallery does not walk you through setting up a window for your tool or explain the basics of how the Qt library works. Its main goal is to demonstrate the attributes of the Lumberyard Component Gallery.
