# PluginBase.IsReactive Property 
AutomationML Editor 

Gets a value indicating whether this instance is reactive. Reactive PlugIn will be notified, when the actual CAEX-Object changes (Selection of any Tree view Item in an AutomationML TreeView) via the <a href="M_Aml_Editor_Plugin_Base_PluginBase_ChangeSelectedObject">ChangeSelectedObject(CAEXBasicObject)</a> Method or an AutomationML File is opened via the <a href="M_Aml_Editor_Plugin_Base_PluginBase_ChangeAMLFilePath">ChangeAMLFilePath(String)</a> Method.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract bool IsReactive { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property IsReactive As Boolean
	Get
```

**C++**<br />
``` C++
public:
virtual property bool IsReactive {
	bool get () abstract;
}
```


#### Property Value
Type: Boolean<br />`true` if this instance is reactive; otherwise, `false`.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IAMLEditorPlugin.IsReactive</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />