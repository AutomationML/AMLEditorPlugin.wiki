# PluginBase.TerminatePlugin Property 
AutomationML Editor 

Gets the Terminate command for the PlugIn.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public PluginCommand TerminatePlugin { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property TerminatePlugin As PluginCommand
	Get
```

**C++**<br />
``` C++
public:
virtual property PluginCommand^ TerminatePlugin {
	PluginCommand^ get () sealed;
}
```


#### Property Value
Type: <a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand</a><br />The terminate command.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_TerminatePlugin">IAMLEditorPlugin.TerminatePlugin</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />