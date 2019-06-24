# CommandExecution Delegate
AutomationML Editor 

This delegate type defines the callback function, provided by the AMLEditor to a PlugIn, implementing the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a> interface.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public delegate bool CommandExecution(
	IAMLEditorPlugin source,
	AMLEditorCommandEnum command,
	EditorCommandArguments args
)
```

**VB**<br />
``` VB
Public Delegate Function CommandExecution ( 
	source As IAMLEditorPlugin,
	command As AMLEditorCommandEnum,
	args As EditorCommandArguments
) As Boolean
```

**C++**<br />
``` C++
public delegate bool CommandExecution(
	IAMLEditorPlugin^ source, 
	AMLEditorCommandEnum command, 
	EditorCommandArguments^ args
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">Aml.Editor.Plugin.Contracts.IAMLEditorPlugin</a><br />The source PlugIn which calls the delegate.</dd><dt>command</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">Aml.Editor.Plugin.Contracts.Commanding.AMLEditorCommandEnum</a><br />The command which should be executed.</dd><dt>args</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.EditorCommandArguments</a><br />The command arguments.</dd></dl>

#### Return Value
Type: Boolean<br />

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />