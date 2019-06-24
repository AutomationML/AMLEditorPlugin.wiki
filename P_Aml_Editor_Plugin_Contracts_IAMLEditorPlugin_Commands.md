# IAMLEditorPlugin.Commands Property 
AutomationML Editor 

Gets the List of commands, which are bound to the PlugIn Menu in the AutomationML Editor. The Command Names are shown in a sub-Menu in the PlugIn-Menu.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
List<PluginCommand> Commands { get; }
```

**VB**<br />
``` VB
ReadOnly Property Commands As List(Of PluginCommand)
	Get
```

**C++**<br />
``` C++
property List<PluginCommand^>^ Commands {
	List<PluginCommand^>^ get ();
}
```


#### Property Value
Type: List(<a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand</a>)<br />The commands.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />