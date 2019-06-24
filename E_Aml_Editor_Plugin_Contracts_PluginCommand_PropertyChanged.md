# PluginCommand.PropertyChanged Event
AutomationML Editor 

Occurs when a property value changes

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public event PropertyChangedEventHandler PropertyChanged
```

**VB**<br />
``` VB
Public Event PropertyChanged As PropertyChangedEventHandler
```

**C++**<br />
``` C++
public:
virtual  event PropertyChangedEventHandler^ PropertyChanged {
	void add (PropertyChangedEventHandler^ value);
	void remove (PropertyChangedEventHandler^ value);
}
```


#### Value
Type: System.ComponentModel.PropertyChangedEventHandler

#### Implements
INotifyPropertyChanged.PropertyChanged<br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />