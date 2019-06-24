# IEditorCommanding.EditorCommand Property 
AutomationML Editor 

Property set by the AMLEditor to provide a callback function to a PlugIn, which can be used to execute an editor command. All available commands are listed in <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">AMLEditorCommandEnum</a>. The current implementation only supports synchronous execution of commands.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
CommandExecution EditorCommand { get; set; }
```

**VB**<br />
``` VB
Property EditorCommand As CommandExecution
	Get
	Set
```

**C++**<br />
``` C++
property CommandExecution^ EditorCommand {
	CommandExecution^ get ();
	void set (CommandExecution^ value);
}
```


#### Property Value
Type: <a href="T_Aml_Editor_Plugin_Contracts_Commanding_CommandExecution">CommandExecution</a>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />