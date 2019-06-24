# RelayCommand(*T*) Class
AutomationML Editor 

Class RelayCommand as it was defined in an MSDN Article <a href="http://msdn.microsoft.com/en-us/magazine/dd419663.aspx#id0090030">by Josh Smith.</a> This class is an implementation pattern for a plugin command, which the AutomationML Editor can bind to a plugin Menu. This Implementation provides the UI with the state information, to enabled or disable a command, and with the invocation Method.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Aml.Editor.Plugin.Contracts.RelayCommand(T)<br />
**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public class RelayCommand<T> : ICommand

```

**VB**<br />
``` VB
Public Class RelayCommand(Of T)
	Implements ICommand
```

**C++**<br />
``` C++
generic<typename T>
public ref class RelayCommand : ICommand
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of Command Data (this may be the Systemtype 'object')</dd></dl>&nbsp;
The RelayCommand(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_RelayCommand_1__ctor">RelayCommand(T)()</a></td><td>
Initializes a new instance of the RelayCommand(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_RelayCommand_1__ctor_1">RelayCommand(T)(Action(T), Predicate(T))</a></td><td>
Creates a new command.</td></tr></table>&nbsp;
<a href="#relaycommand(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_RelayCommand_1_Identifier">Identifier</a></td><td>
Gets or sets the identifier for the command, when the command is published by the plugin class, the Identifier can be set as an <a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand</a></td></tr></table>&nbsp;
<a href="#relaycommand(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_RelayCommand_1_CanExecute">CanExecute</a></td><td>
Defines the method used to determine whether the command in the current state can be performed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_RelayCommand_1_Execute">Execute</a></td><td>
Defines the method that will be called when the command is invoked.</td></tr></table>&nbsp;
<a href="#relaycommand(*t*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Contracts_RelayCommand_1_CanExecuteChanged">CanExecuteChanged</a></td><td>
Occurs, when property changes are notified, which have an effect on the command execution.</td></tr></table>&nbsp;
<a href="#relaycommand(*t*)-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aml_Editor_Plugin_Contracts_RelayCommand_1__canExecute">_canExecute</a></td><td>
The _can execute</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aml_Editor_Plugin_Contracts_RelayCommand_1__execute">_execute</a></td><td>
The _execute</td></tr></table>&nbsp;
<a href="#relaycommand(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />