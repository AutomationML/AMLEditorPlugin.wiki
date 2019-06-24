# PluginBase.PackageName Property 
AutomationML Editor 

Gets the package name which is used to download the PlugIn package from a NuGet feed. If a Package name is defined, the AMLEditor can update PlugIn packages independently from its own update cycle.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract string PackageName { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property PackageName As String
	Get
```

**C++**<br />
``` C++
public:
virtual property String^ PackageName {
	String^ get () abstract;
}
```


#### Property Value
Type: String<br />The package name.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PackageName">IAMLEditorPlugin.PackageName</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />