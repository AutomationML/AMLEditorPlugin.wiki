# IAMLEditorPlugin.IsReactive Property 
AutomationML Editor 

Gets a value indicating whether this instance is reactive. Reactive PlugIn will be notified, when the actual CAEX-Object changes (Selection of any Tree view Item in an AutomationML TreeView) via the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeSelectedObject">ChangeSelectedObject(CAEXBasicObject)</a> Method or an AutomationML File is opened via the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeAMLFilePath">ChangeAMLFilePath(String)</a> Method.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
bool IsReactive { get; }
```

**VB**<br />
``` VB
ReadOnly Property IsReactive As Boolean
	Get
```

**C++**<br />
``` C++
property bool IsReactive {
	bool get ();
}
```


#### Property Value
Type: Boolean<br />`true` if this instance is reactive; otherwise, `false`.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />