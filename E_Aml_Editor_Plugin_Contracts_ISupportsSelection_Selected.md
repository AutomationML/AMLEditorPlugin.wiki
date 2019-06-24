# ISupportsSelection.Selected Event
AutomationML Editor 

The event which is raised when an element should be selected.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
event EventHandler<SelectionEventArgs> Selected
```

**VB**<br />
``` VB
Event Selected As EventHandler(Of SelectionEventArgs)
```

**C++**<br />
``` C++
 event EventHandler<SelectionEventArgs^>^ Selected {
	void add (EventHandler<SelectionEventArgs^>^ value);
	void remove (EventHandler<SelectionEventArgs^>^ value);
}
```


#### Value
Type: System.EventHandler(<a href="T_Aml_Editor_Plugin_Contracts_SelectionEventArgs">SelectionEventArgs</a>)

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_ISupportsSelection">ISupportsSelection Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />