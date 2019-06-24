# RelayCommand(*T*).Execute Method 
AutomationML Editor 

Defines the method that will be called when the command is invoked.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public void Execute(
	Object parameter
)
```

**VB**<br />
``` VB
Public Sub Execute ( 
	parameter As Object
)
```

**C++**<br />
``` C++
public:
virtual void Execute(
	Object^ parameter
) sealed
```


#### Parameters
&nbsp;<dl><dt>parameter</dt><dd>Type: System.Object<br />Data used from the command. When the command does not require data transfer, the object can be set to null.</dd></dl>

#### Implements
ICommand.Execute(Object)<br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">RelayCommand(T) Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />