# Node Libraries: Node Libraries

<a id="source-node-libraries"></a> <a id="source-node-libraries-1"></a>

A gem usually keeps its nodes inside node libraries. Beyond helping register nodes with the Script Canvas Gem, these libraries also keep the nodes tidy within the Script Canvas editor's **Node Palette**.

The procedure below works through the Script Canvas Diagnostic Library Gem, a worked example of how to build gems that extend Script Canvas. You'll find its source files in `\dev\Gems\ScriptCanvasDiagnosticLibrary\Code\Source`.

**To create a node library for a gem for use with Script Canvas**

1. Declare your library. The `Debug.h` example below shows a library declaration from the Script Canvas Diagnostic Library Gem.

```
   struct Debug : public Library::LibraryDefinition
   {
       AZ_RTTI(Debug, "{3E28E41D-F4C9-4542-A08F-2B1F5DAA9509}", Library::LibraryDefinition); 
       static void Reflect(AZ::ReflectContext*);
       static void InitNodeRegistry(NodeRegistry& nodeRegistry);
       static AZStd::vector<AZ::ComponentDescriptor*> GetComponentDescriptors();
   };
```

1. With the library declared, reflect it next. Here's how that looks in `Debug.cpp`.

```
   void Debug::Reflect(AZ::ReflectContext* reflection)
   {
       AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);
       if (serializeContext)
       {
           serializeContext->Class<Debug, Library::LibraryDefinition>()
               ->Version(1)
               ; 
           AZ::EditContext* editContext = serializeContext->GetEditContext();
           if (editContext)
           {
               editContext->Class<Debug>("Debug", "")->
                   ClassElement(AZ::Edit::ClassElements::EditorData, "")->
                   Attribute(AZ::Edit::Attributes::Icon, "Editor/Icons/ScriptCanvas/Debug.png")
                   ;
           }
       }
   }
```

1. Register the library's nodes with the `InitNodeRegistry` and `AddNodeToRegistry` functions (`Debug.cpp`).

```
   void Debug::InitNodeRegistry(NodeRegistry& nodeRegistry)
   {
       Library::AddNodeToRegistry<Debug, Nodes::Debug::Log>(nodeRegistry);
   } 
   AZStd::vector<AZ::ComponentDescriptor*> Debug::GetComponentDescriptors()
   {
       return AZStd::vector<AZ::ComponentDescriptor*>({
              Nodes::Debug::Log::CreateDescriptor()
        });
   }
```

1. Confirm that your library and its nodes get reflected inside your gem's `Reflect` function.

```
   ScriptCanvas::Libraries::Debug::Reflect(context); 
```

1. Drop the following into your gem's `Init` function. This sample is from `ScriptCanvasDiagnosticSystemComponent.cpp`, and it matters because it injects your gem's nodes into the Script Canvas Gem's environment.

```
   AZ::EnvironmentVariable<ScriptCanvas::NodeRegistry> nodeRegistryVariable = AZ::Environment::FindVariable<ScriptCanvas::NodeRegistry>(ScriptCanvas::s_nodeRegistryName);
   if (nodeRegistryVariable)
   {
       ScriptCanvas::NodeRegistry& nodeRegistry = nodeRegistryVariable.Get();
       ScriptCanvas::Libraries::Debug::InitNodeRegistry(nodeRegistry);
   }
```

1. See that the library's descriptor gets registered inside your gem's module. The code below comes from `ScriptCanvasDiagnosticLibraryGem.cpp`.

```
   Module::Module()
       : AZ::Module()
   {
       m_descriptors.insert(m_descriptors.end(), {
           ScriptCanvasDiagnostics::SystemComponent::CreateDescriptor(),
       }); 
       AZStd::vector<AZ::ComponentDescriptor*> componentDescriptors(ScriptCanvas::Libraries::Debug::GetComponentDescriptors());
       m_descriptors.insert(m_descriptors.end(), componentDescriptors.begin(), componentDescriptors.end());
   }
```
