# RelayCommand(*T*) Constructor (Action(*T*), Predicate(*T*))
AutomationML Editor 

Creates a new command.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public RelayCommand(
	Action<T> execute,
	Predicate<T> canExecute
)
```

**VB**<br />
``` VB
Public Sub New ( 
	execute As Action(Of T),
	canExecute As Predicate(Of T)
)
```

**C++**<br />
``` C++
public:
RelayCommand(
	Action<T>^ execute, 
	Predicate<T>^ canExecute
)
```


#### Parameters
&nbsp;<dl><dt>execute</dt><dd>Type: System.Action(<a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">*T*</a>)<br />The execution logic.</dd><dt>canExecute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">*T*</a>)<br />The execution status logic.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>execute</td></tr></table>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">RelayCommand(T) Class</a><br /><a href="Overload_Aml_Editor_Plugin_Contracts_RelayCommand_1__ctor">RelayCommand(T) Overload</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />