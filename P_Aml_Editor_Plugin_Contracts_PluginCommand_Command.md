# PluginCommand.Command Property 
AutomationML Editor 

Gets or sets the command, as an example a <a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">RelayCommand(T)</a>. A Command Parameter is set to the FilePath of the Active AMLDocument if a document is loaded, otherwise it is null or empty.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public ICommand Command { get; set; }
```

**VB**<br />
``` VB
Public Property Command As ICommand
	Get
	Set
```

**C++**<br />
``` C++
public:
property ICommand^ Command {
	ICommand^ get ();
	void set (ICommand^ value);
}
```


#### Property Value
Type: ICommand<br />The command.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />