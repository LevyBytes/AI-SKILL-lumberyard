# Configuring Advanced Settings: Configuring Advanced Settings, System Entity Editor, Memory Settings

<a id="source-configuring-advanced-settings"></a> <a id="source-configuring-advanced-settings-1"></a> <a id="source-system-entity-editor"></a> <a id="source-memory-settings"></a>

To set up advanced settings for the project you've selected, click **Advanced Settings** in the **Project Configurator**.

At startup, the **System Entity Editor** spots any missing required system components and pulls them in. The **System Entity Editor** then presents a dialog listing every component it added to your project.

These are the tabs in the **System Entity Editor** interface:
+ **System Entity**
+ **Memory Settings**

### System Entity Editor

At the heart of every Lumberyard application sits a single entity, shown as `SystemEntity` in the picture below. The components on this entity, called [system components](../build-tools/system-components/smart-initialization-order.md), drive Lumberyard's major systems. Through the **System Entity Editor**, game developers can tailor the project's components and configuration settings.

To add a system component, click **Add Component**.

### Memory Settings

Click the **Memory Settings** tab to set up and manage the memory settings for your project.
