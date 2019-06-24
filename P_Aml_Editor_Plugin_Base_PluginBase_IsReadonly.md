# PluginBase.IsReadonly Property 
AutomationML Editor 

Gets a value indicating whether this instance is read only. A Read only PlugIn should not change any CAEX Objects.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract bool IsReadonly { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property IsReadonly As Boolean
	Get
```

**C++**<br />
``` C++
public:
virtual property bool IsReadonly {
	bool get () abstract;
}
```


#### Property Value
Type: Boolean<br />`true` if this instance is read only; otherwise, `false`.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReadonly">IAMLEditorPlugin.IsReadonly</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />