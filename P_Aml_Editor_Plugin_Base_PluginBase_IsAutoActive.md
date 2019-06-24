# PluginBase.IsAutoActive Property 
AutomationML Editor 

Gets or sets a value indicating whether this instance is automatic active when loaded. This value can be initially set and will be defined by the user.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public bool IsAutoActive { get; set; }
```

**VB**<br />
``` VB
Public Property IsAutoActive As Boolean
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property bool IsAutoActive {
	bool get () sealed;
	void set (bool value) sealed;
}
```


#### Property Value
Type: Boolean<br />`true` if this instance is automatic active; otherwise, `false`.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsAutoActive">IAMLEditorPlugin.IsAutoActive</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />