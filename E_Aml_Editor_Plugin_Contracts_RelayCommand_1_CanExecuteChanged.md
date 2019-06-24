# RelayCommand(*T*).CanExecuteChanged Event
AutomationML Editor 

Occurs, when property changes are notified, which have an effect on the command execution.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public event EventHandler CanExecuteChanged
```

**VB**<br />
``` VB
Public Event CanExecuteChanged As EventHandler
```

**C++**<br />
``` C++
public:
virtual  event EventHandler^ CanExecuteChanged {
	void add (EventHandler^ value);
	void remove (EventHandler^ value);
}
```


#### Value
Type: System.EventHandler

#### Implements
ICommand.CanExecuteChanged<br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">RelayCommand(T) Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />