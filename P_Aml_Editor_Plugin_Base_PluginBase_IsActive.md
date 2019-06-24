# PluginBase.IsActive Property 
AutomationML Editor 

Gets a value indicating whether this instance is active.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public bool IsActive { get; protected set; }
```

**VB**<br />
``` VB
Public Property IsActive As Boolean
	Get
	Protected Set
```

**C++**<br />
``` C++
public:
virtual property bool IsActive {
	bool get () sealed;
	protected: void set (bool value) sealed;
}
```


#### Property Value
Type: Boolean<br />`true` if this instance is active; otherwise, `false`.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsActive">IAMLEditorPlugin.IsActive</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />