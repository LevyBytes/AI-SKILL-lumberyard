# Configuring System Entities, Avoiding Data Loss When Serializing Component Data, Using The Camera Space, Populating A Scene ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Configuring System Entities; Avoiding Data Loss when Serializing Component Data; Using the Camera Space; Populating a Scene; Getting Started with the Cloud Gem Framework.

## Configuring System Entities

### Configuring System Entities

Every Lumberyard application has, at its core, one lone *system entity*. Its components — the [system components](az-module-system-components.md) — run Lumberyard's major systems. The Project Configurator's System Entity Editor is where you pick out and set up your project's system components. Working on your project's system entity plays out much the way editing an entity in the **[Entity Inspector](component-entity-inspector.md)** does.

**To configure system entities**

1. Build your project in the profile configuration, which lets the Project Configurator pick up your project's compiled code.

1. Fire up the Lumberyard Project Configurator from `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. Should your build platform be Visual Studio 2017, say, the Project Configurator sits at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Within the Project Configurator, pick your project.

1. Click **Advanced Settings**.
![[Click Advanced Settings in the Project Configurator.]]

On your very first run of the System Entity Editor, it carries out these tasks on your behalf.

1. Reads in your system entity's configuration.

1. Spots any system components that are absent.

1. Folds those absent system components into the configuration.

1. Lays the list out in the **Added required components** dialog box. An example is shown in the image below.
![[Added required components in the System Entity Editor.]]
**Note**
A portion of the system components are optional while others are mandatory. The mandatory ones may originate either in the Lumberyard engine itself or in the gems your project brings in.

1. In the **Added required components** dialog box, click **OK**.

1. Whatever project you picked is reflected in the **Project** option. To switch to editing a different project, use the drop-down menu.
![[Choose a project in the System Entity Editor]]

1. At the **Configuration** option, choose **Game** when your edits target the `Game` (launcher) system entity, or **Editor** when they target the one for the `Editor`.
![[Choose the Game system entity or the Editor system entity]]

The **System Entity** tab lists any components already added.
![[Added components for the system entity.]]

1. To add a component to the system entity, click **Add Component**.
![[Click Add Component to add a component to the system entity]]

1. Want more detail on a component ahead of adding it? Hover your pointer on its name.
![[For a brief description of the component, see its tooltip]]

1. Put the component onto the system entity by selecting it and clicking **Save**. It then appears among the system entity's listed components.

1. To delete, disable, or reposition a component, right-click it and choose the matching action.
![[Right-click a component to delete, disable, or move it.]]

1. To configure system memory options, choose the **Memory Settings** tab.
![[System memory settings in the System Entity Editor,]]

1. Commit your changes to disk by clicking **Save**. Whatever you adjust on the **System Entity** and **Memory Settings** tabs gets written into a `Game.xml` or `Editor.xml` application descriptor file.

### Application Descriptor Files

When you edit a system entity's configuration through the Project Configurator **Advanced Settings** dialog box, you're really editing an application descriptor file.

An application descriptor file spells out all of the modules a given project draws on. In its asset directory, every project needs both a `Game.xml` and an `Editor.xml` application descriptor file:

`lumberyard_version\dev\project_asset_directory\Config\Game.xml`

`lumberyard_version\dev\project_asset_directory\Config\Editor.xml`

Inside the Project Configurator **Advanced Settings** dialog box, that pair of files lines up with the **Configuration** menu's **Game** and **Editor** options.

What the example below presents is the start of a `Game.xml` file; the structure of the `Editor.xml` file is identical to it.

```
<ObjectStream version="1">
   <Class name="ComponentApplication::Descriptor" type="{70277A3E-2AF5-4309-9BBF-6161AFBDE792}">
      <Class name="bool" field="useExistingAllocator" value="false" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="bool" field="grabAllMemory" value="false" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="bool" field="allocationRecords" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="bool" field="autoIntegrityCheck" value="false" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="bool" field="markUnallocatedMemory" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="bool" field="doNotUsePools" value="false" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="bool" field="enableScriptReflection" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="unsigned int" field="pageSize" value="65536" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
      <Class name="unsigned int" field="poolPageSize" value="4096" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
      <Class name="unsigned int" field="blockAlignment" value="65536" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
      <Class name="AZ::u64" field="blockSize" value="0" type="{D6597933-47CD-4FC8-B911-63F3E2B0993A}"/>
      <Class name="AZ::u64" field="reservedOS" value="0" type="{D6597933-47CD-4FC8-B911-63F3E2B0993A}"/>
      <Class name="AZ::u64" field="reservedDebug" value="0" type="{D6597933-47CD-4FC8-B911-63F3E2B0993A}"/>
      <Class name="char" field="recordsMode" value="2" type="{3AB0037F-AF8D-48CE-BCA0-A170D18B2C03}"/>
      <Class name="unsigned char" field="stackRecordLevels" value="5" type="{72B9409A-7D1A-4831-9CFE-FCB3FADD3426}"/>
      <Class name="bool" field="enableDrilling" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
      <Class name="AZStd::vector" field="modules" type="{2BADE35A-6F1B-4698-B2BC-3373D010020C}">
         <Class name="DynamicModuleDescriptor" field="element" type="{D2932FA3-9942-4FD2-A703-2E750F57C003}">
            <Class name="AZStd::string" field="dynamicLibraryPath" value="LmbrCentral" type="{EF8FF807-DDEE-4EB0-B678-4CA3A2C490A4}"/>
         </Class>
[...]
```

Within the application descriptor file, the lineup of system components corresponds to what the **System Entity** tab shows over in the Project Configurator, **Advanced Settings**, **System Entity Editor** dialog box, and every component there carries settings of its own. That descriptor file also keeps properties that dictate memory allocation; those map onto what you'll find on the **Memory Settings** tab of the **System Entity Editor** dialog box.

## Avoiding Data Loss when Serializing Component Data

### Avoiding Data Loss when Serializing Component Data

Several techniques exist for keeping component data intact as it is serialized. The discussion here walks through the slice data patch problems that arise alongside version converters, then collects recommendations for keeping your data safe.

### Avoiding Data Loss and Maintaining Stability in Lumberyard v1.22 and Earlier

What follows applies specifically to every Lumberyard release up to and including v1.22. It opens with the considerations to bear in mind around version converters and the steps that help you sidestep later data loss in slice data patches. After that, a two-step routine for protecting your data and keeping things stable is laid out.

**Note**
Starting with Lumberyard v1.23, the problems covered in the topics below were resolved through a new slice file format together with the NameChange and TypeChange class builders. To learn more about those class builders and the process of upgrading your slice file format, see [Versioning your Component Serialization](component-entity-system-versioning.md).

**Topics**
+ [The Data Patching Issue](#version-converters-and-data-patches)
+ [How to Avoid Data Loss](#version-converters-and-avoiding-data-loss)

### The Data Patching Issue

Components change a great deal over the course of development. You add, drop, rename, and alter member variables, which in turn shifts how the component is serialized. Whenever serialization is affected by such a change, a version converter function can transform the older data so it keeps functioning against the updated object state.

**Note**
A version converter function operates only if a whole class is handed to it.

That said, certain situations leave no complete class on hand. Take data patches inside slice files: they capture the delta between a pair of serializable objects. Such a patch can be as little as a single serialized value or span entire classes. Whenever they lack a class's full set of information, the contents of a data patch cannot be passed through a version converter function. As a result, once a component's serialization is altered, any data patches held in nested slices that target those components stop being valid and cannot be salvaged.

Below is an illustration of a version change that might trigger data loss. It begins with a minimal component carrying just enough data to be reflected. An integer ranging from 1 to 100 stands in for the current blend state.

```
// Blend Component (V1)
class BlendComponent : public Component
{
public:
    AZ_TYPE_INFO(BlendComponent , "{ED986571-2B3D-4E22-A2D8-F74A29A730DE}");
    static void Reflect(ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<SerializeContext*>(context))
        {
            serializeContext->Class<BlendComponent>()
                ->Version(1)
                ->Field("BlendState", &BlendComponent::m_blendState);
        }
    }
private:
    // A value from 1 to 100 representing the blend state
    int m_blendState;
};
```

Later in development, someone decides the blend component needs finer resolution. The integer therefore becomes a floating point value valid between 0.0f and 1.0f to hold the current blend state. Because many assets were already saved using the original integer, a version converter gets added to handle this upgrade on its own.

```
// Blend Component (V2)
class BlendComponent : public Component
{
public:
    AZ_TYPE_INFO(BlendComponent , "{ED986571-2B3D-4E22-A2D8-F74A29A730DE}");
    static void Reflect(ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<SerializeContext*>(context))
        {
            serializeContext->Class<BlendComponent>()
                ->Version(2, BlendComponent::VersionUpgrader)
                ///// SERIALIZATION OF THE FIELD HASN'T CHANGED /////
                ->Field("BlendState", &BlendComponent::m_blendState);
        }
    }

///// ONLY WORKS WITH A CLASS ELEMENT REPRESENTING THE ENTIRE BLEND COMPONENT TYPE /////
    bool VersionUpgrader(SerializeContext& context, DataElementNode& classElement)
    {
        if(version < 2)
        {
            int oldBlendValue;
            int oldBlendIndex = classElement.FindElement(AZ_CRC("BlendState"));
            if(oldBlendIndex != -1)
            {
                if(classElement.GetSubElement(oldBlendIndex).GetData(oldBlendValue))
                {
                    float newBlendValue = float(oldBlendValue) / 100.0f;
                    classElement.RemoveElement(oldBlendIndex);
                    classElement.AddElementWithData(context, "BlendState", newBlendValue);
                }
            }

}
    }
private:
    // A value from 1 to 100 representing the blend state
    ///// CHANGED FROM INT TO FLOAT /////
    float m_blendState;
};
```

This automatic upgrade behaves perfectly while loading any slices and levels that hold entities carrying old BlendComponents. Each earlier version is silently adjusted to make proper use of the new floating point representation. The trouble is that the conversion function has no effect once data patches enter the picture. Since a data patch carries no representation of the full BlendComponent class, the version converter has nothing to act on for the lone value the patch stores. The serializer, in fact, has no means of detecting that the integral value handed to it is stale. From here behavior is undefined and may end in a crash or, occasionally, lost or corrupted data.

The sequence below traces the chain of events capable of producing that loss or corruption.

**An example sequence of events**

1. BlendComponent Version 1 is created.

1. A content creator makes "Slice A," which includes an entity with BlendComponent Version 1 on it.

1. A content creator instantiates Slice A and changes the Blend Value field in the Blend Component.

1. The creator now selects Slice A, and possibly other entities, and creates a new nested slice, "Slice B."

1. Slice B now contains a *data patch*, which points to the Blend Value field in Slice A and contains an integer.

1. The BlendComponent is updated to Version 2. Blend Value is now stored as a float.

1. A content creator instantiates Slice B. This results in undefined behavior.

### How to Avoid Data Loss

To steer clear of data loss and stability problems in Lumberyard v1.22 and earlier, we suggest this three-step routine:

1. Leave existing serialization fields untouched. When a change can't be avoided, introduce a fresh field instead. Doing so keeps older data patches from possibly triggering crashes and lets old assets keep loading. As you write a version converter, hold on to the old field rather than deleting it. Simply read from the old field and create a new one.

1. Within your component's Init function, run the conversion once more over the old data. Should the outcome not match what sits in the new field, that value must have originated from a data patch, and you're free to swap it in.

1. Carry every change made to the new field's value back across to the old field. This stops the Init function from clobbering any later edits to the new field's value during loading.

**Note**
When keeping the two values synchronized in step 3 isn't feasible, the only remaining safeguard after you've carried out steps 1 and 2 is to load and re-save every slice holding the versioned component, then strip out the Init function and the old field.

The sample that follows walks through these protective steps by reworking the earlier version 2 of the **BlendComponent **.

```
// Blend Component (V2)
class BlendComponent : public Component
{
public:
    AZ_TYPE_INFO(BlendComponent , "{ED986571-2B3D-4E22-A2D8-F74A29A730DE}");
    static void Reflect(ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<SerializeContext*>(context))
        {
            serializeContext->Class<BlendComponent>()
                ->Version(2, BlendComponent::VersionUpgrader)
                ->Field("BlendState", &BlendComponent::m_blendState)
                ///// REFLECT THE NEW FIELD AND THE OLD FIELD /////
                ->Field("NewBlendState", &BlendComponent::m_floatBlendState);
        }
    }

void Init() override
    {
        ///// MIGRATE DATA PATCHES TO NEW DATA HERE /////
        float newBlendState = float(m_blendState) / 100.0f;
        if(newBlendState != m_floatBlendState)
        {
            m_floatBlendState = newBlendState;
        }
    }

bool VersionUpgrader(SerializeContext& context, DataElementNode& classElement)
    {
        if(version < 2)
        {
            int oldBlendValue;
            int oldBlendIndex = classElement.FindElement(AZ_CRC("BlendState"));
            if(oldBlendIndex != -1)
            {
                if(classElement.GetSubElement(oldBlendIndex).GetData(oldBlendValue))
                {
                    float newBlendValue = float(oldBlendValue) / 100.0f;
                    ///// NO LONGER REMOVE THE OLD DATA /////
                    classElement.AddElementWithData(context, "NewBlendState", newBlendValue);
                }
            }
        }
    }
private:
    // A value from 1 to 100 representing the blend state
    ///// ADD A NEW FIELD RATHER THAN REPLACING THE OLD ONE /////
    int m_blendState;
    float m_floatBlendState;
};
```

## Using the Camera Space

### Using the Camera Space

The rotation manipulator carries a camera space manipulator within it. This lets you turn entities relative to the editor's camera viewpoint.

**To use the camera space**

1. Within the viewport, pick an entity.

1. Move the camera around your chosen entity inside the viewport. The camera shortcuts below help you reposition your view.
**Adjusting the Camera View**
[[See the AWS documentation website for more details]](camera-space.html)
**Moving the Camera**
[[See the AWS documentation website for more details]](camera-space.html)
**Example**

The example that follows lets you shift the camera space so your selected entity stays centered as the focus of the viewport.
![[Rotate the camera view around a selected entity in Lumberyard.]](viewport-selection-model-5.gif)

## Populating a Scene

### Populating a Scene

Cinematic scenes — sequences, in other words — are made up of a set of nodes, tracks, and track events. The moment you create a sequence, that sequence name stands as the top (parent) node in the node browser.

For more information, see [Using the Track View Editor](cinematics-track-view-editor.md).

**Topics**
+ [Setting Sequence Properties](cinematics-sequence-props.md)
+ [Working with Slices and Sequences](working-with-slices-cinematic-sequences.md)
+ [Adding Component Entities](cinematics-adding-component-entities.md)
+ [Moving a Component Entity in a Sequence](cinematics-moving-a-component-entity.md)

## Getting Started with the Cloud Gem Framework

### Getting Started with the Cloud Gem Framework

With Lumberyard cloud gems, adding cloud-connected behavior to your games becomes straightforward. You can either rely on the cloud gems that ship with Lumberyard or build your own by way of Lumberyard's Cloud Gem Framework.

### Cloud Gems

A cloud gem is a Lumberyard gem that relies on [Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md) (CCRM) to declare the AWS resources behind its operation. CCRM supplies whatever infrastructure is required to build, set up, and reach AWS resources. By declaring resources and supplying the operations they need, a cloud gem delivers an entire game subsystem.

The AWS features cloud gems rely on are general purpose and run inside your own AWS account. They are not game-specific services that Amazon runs for you. Architecturally, cloud gems follow a [serverless] [microservice] design, leaning on [AWS Lambda] functions for compute and on [Amazon DynamoDB], [Amazon RDS], and [Amazon S3] for storing data. That said, any AWS service is fair game for a cloud gem.

Consider, for instance, a cloud gem that supplies a leaderboard backed by a DynamoDB table holding high scores. Such a gem might lean on an AWS Lambda function to check submitted scores and to strip out any fraudulent ones.

For that scenario, CCRM handles the following:
+ Builds the gem-defined DynamoDB table and Lambda function.
+ Lets the game client call the API to post a score.
+ Keeps the leaderboard honest by pruning fraudulent scores on its own.
+ Makes room for a UI through which an authorized staffer can strip fraudulent scores by hand.

### Cloud Gem Framework

A bundle of tooling and API operations that back the building and running of cloud gems is what the Cloud Gem Framework provides.

A top-level look at how the Cloud Gem Framework is put together appears in the diagram below.

The Cloud Gem Framework is built from these primary pieces:
+ [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md) – Exposes a cloud gem's capabilities behind a secure interface.
+ [AWS API Jobs](cloud-canvas-cgf-aws-api-jobs.md) – Wires the AWS API into Lumberyard's job execution systems (not illustrated).
+ [HTTP Request Job](cloud-canvas-cgf-http-requests.md) – A Lumberyard job that carries out HTTP requests (not illustrated).
