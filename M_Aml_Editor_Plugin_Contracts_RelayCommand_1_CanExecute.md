# RelayCommand(*T*).CanExecute Method 
AutomationML Editor 

Defines the method used to determine whether the command in the current state can be performed.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public bool CanExecute(
	Object parameter
)
```

**VB**<br />
``` VB
Public Function CanExecute ( 
	parameter As Object
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool CanExecute(
	Object^ parameter
) sealed
```


#### Parameters
&nbsp;<dl><dt>parameter</dt><dd>Type: System.Object<br />Data used from the command. When the command does not require data transfer, the object can be set to null.</dd></dl>

#### Return Value
Type: Boolean<br />true, if the command can be executed, otherwise false.

#### Implements
ICommand.CanExecute(Object)<br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">RelayCommand(T) Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />