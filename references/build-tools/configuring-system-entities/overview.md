# Configuring System Entities

<a id="source-configuring-system-entities-avoiding-data-loss-when-serializing-component-data-using-the-camera-space-populating-a-scene-"></a> <a id="source-overview"></a> <a id="source-configuring-system-entities"></a> <a id="source-configuring-system-entities-1"></a>

Every Lumberyard application has, at its core, one lone *system entity*. Its components — the [system components](../system-components/smart-initialization-order.md) — run Lumberyard's major systems. The Project Configurator's System Entity Editor is where you pick out and set up your project's system components. Working on your project's system entity plays out much the way editing an entity in the **[Entity Inspector](../../components/entity-inspector.md)** does.

**To configure system entities**

1. Build your project in the profile configuration, which lets the Project Configurator pick up your project's compiled code.

1. Fire up the Lumberyard Project Configurator from `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. Should your build platform be Visual Studio 2017, say, the Project Configurator sits at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Within the Project Configurator, pick your project.

1. Click **Advanced Settings**.
Illustration: Click Advanced Settings in the Project Configurator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

On your very first run of the System Entity Editor, it carries out these tasks on your behalf.

1. Reads in your system entity's configuration.

1. Spots any system components that are absent.

1. Folds those absent system components into the configuration.

1. Lays the list out in the **Added required components** dialog box. An example is shown in the image below.
Illustration: Added required components in the System Entity Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).
**Note**
A portion of the system components are optional while others are mandatory. The mandatory ones may originate either in the Lumberyard engine itself or in the gems your project brings in.

1. In the **Added required components** dialog box, click **OK**.

1. Whatever project you picked is reflected in the **Project** option. To switch to editing a different project, use the drop-down menu.
Illustration: Choose a project in the System Entity Editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

1. At the **Configuration** option, choose **Game** when your edits target the `Game` (launcher) system entity, or **Editor** when they target the one for the `Editor`.
Illustration: Choose the Game system entity or the Editor system entity ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

The **System Entity** tab lists any components already added.
Illustration: Added components for the system entity. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

1. To add a component to the system entity, click **Add Component**.
Illustration: Click Add Component to add a component to the system entity ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

1. Want more detail on a component ahead of adding it? Hover your pointer on its name.
Illustration: For a brief description of the component, see its tooltip ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

1. Put the component onto the system entity by selecting it and clicking **Save**. It then appears among the system entity's listed components.

1. To delete, disable, or reposition a component, right-click it and choose the matching action.
Illustration: Right-click a component to delete, disable, or move it. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

1. To configure system memory options, choose the **Memory Settings** tab.
Illustration: System memory settings in the System Entity Editor, ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md)).

1. Commit your changes to disk by clicking **Save**. Whatever you adjust on the **System Entity** and **Memory Settings** tabs gets written into a `Game.xml` or `Editor.xml` application descriptor file.
