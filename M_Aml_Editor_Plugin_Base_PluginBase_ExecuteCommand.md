# PluginBase.ExecuteCommand Method 
AutomationML Editor 

This Method enables the AutomationML Editor to execute a command. Only those commands are executable, which are identifiable via the <a href="T_Aml_Editor_Plugin_Contracts_PluginCommandsEnum">PluginCommandsEnum</a>.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public virtual void ExecuteCommand(
	PluginCommandsEnum command,
	string amlFilePath
)
```

**VB**<br />
``` VB
Public Overridable Sub ExecuteCommand ( 
	command As PluginCommandsEnum,
	amlFilePath As String
)
```

**C++**<br />
``` C++
public:
virtual void ExecuteCommand(
	PluginCommandsEnum command, 
	String^ amlFilePath
)
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_PluginCommandsEnum">Aml.Editor.Plugin.Contracts.PluginCommandsEnum</a><br />The command identifier.</dd><dt>amlFilePath</dt><dd>Type: System.String<br />The FilePath of the currently loaded AMLDocument, if a CAEXDocument is loaded, otherwise null or empty</dd></dl>

#### Implements
<a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ExecuteCommand">IAMLEditorPlugin.ExecuteCommand(PluginCommandsEnum, String)</a><br />

## Examples

```
// ...
switch (command)
{
case PluginCommandsEnum.Activate:
// activation code;
// call your ActivateCommand execution method
ActivateCommand.Execute (amlFilePath);
break;
case PluginCommandsEnum.Terminate:
// termination code;
// call your TerminateCommand execution method
// the Execution Method of the PlugIn may save the changes of the AMLDocument if it was edited by the PlugIn.
// It should raise the PluginTerminated Event. This Event is handled by the AMLEditor, the Editor will
// check, if the Document was modified and ask the user to reload the document. The Editor will also return
// to editing mode if it was disabled during activation.
TerminateCommand.Execute (amlFilePath);
break;
}
```


## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />