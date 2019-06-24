# PluginBase.Commands Property 
AutomationML Editor 

Gets the List of commands, which are bound to the PlugIn Menu in the AutomationML Editor. The Command Names are shown in a sub-Menu in the PlugIn-Menu.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public List<PluginCommand> Commands { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Commands As List(Of PluginCommand)
	Get
```

**C++**<br />
``` C++
public:
virtual property List<PluginCommand^>^ Commands {
	List<PluginCommand^>^ get () sealed;
}
```


#### Property Value
Type: List(<a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand</a>)<br />The commands.

#### Implements
<a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_Commands">IAMLEditorPlugin.Commands</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />