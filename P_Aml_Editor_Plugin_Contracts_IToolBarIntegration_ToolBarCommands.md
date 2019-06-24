# IToolBarIntegration.ToolBarCommands Property 
AutomationML Editor 

Gets the commands to be integrated into the tool bar. The commands shall specify an image source for the tool bar button.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
List<PluginCommand> ToolBarCommands { get; }
```

**VB**<br />
``` VB
ReadOnly Property ToolBarCommands As List(Of PluginCommand)
	Get
```

**C++**<br />
``` C++
property List<PluginCommand^>^ ToolBarCommands {
	List<PluginCommand^>^ get ();
}
```


#### Property Value
Type: List(<a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand</a>)

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IToolBarIntegration">IToolBarIntegration Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />