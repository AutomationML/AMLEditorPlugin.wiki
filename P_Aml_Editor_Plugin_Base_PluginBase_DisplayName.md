# PluginBase.DisplayName Property 
AutomationML Editor 

Gets the display name which is shown in the PlugIn Menu in the AutomationML Editor.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public virtual string DisplayName { get; protected set; }
```

**VB**<br />
``` VB
Public Overridable Property DisplayName As String
	Get
	Protected Set
```

**C++**<br />
``` C++
public:
virtual property String^ DisplayName {
	String^ get ();
	protected: void set (String^ value);
}
```


#### Property Value
Type: String<br />The display name.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_DisplayName">IAMLEditorPlugin.DisplayName</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />