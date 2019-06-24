# PluginCommand Class
AutomationML Editor 

Class PluginCommand is used to publish Commands from a PlugIn to the AutomationML Editor.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Aml.Editor.Plugin.Contracts.PluginCommand<br />
**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public class PluginCommand : INotifyPropertyChanged
```

**VB**<br />
``` VB
Public Class PluginCommand
	Implements INotifyPropertyChanged
```

**C++**<br />
``` C++
public ref class PluginCommand : INotifyPropertyChanged
```

The PluginCommand type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_PluginCommand__ctor">PluginCommand</a></td><td>
Initializes a new instance of the PluginCommand class.</td></tr></table>&nbsp;
<a href="#plugincommand-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_Command">Command</a></td><td>
Gets or sets the command, as an example a <a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">RelayCommand(T)</a>. A Command Parameter is set to the FilePath of the Active AMLDocument if a document is loaded, otherwise it is null or empty.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandButtonContent">CommandButtonContent</a></td><td>
Gets or sets the button content which should be used, if the command is bound to a button control. This is an alternative to the <a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandIcon">CommandIcon</a> property if the button content is not an icon but any content. The content will be loaded to the Button using a content presenter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandIcon">CommandIcon</a></td><td>
Gets or sets the command icon which should be used, if the command is bound to a button control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandName">CommandName</a></td><td>
Gets or sets the name of the command used by the AutomationML Editor to show the Command in the PlugIn Menu</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandToolTip">CommandToolTip</a></td><td>
Gets or sets the command tool tip</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_DisplayName">DisplayName</a></td><td>
Gets the display name (This returns only the <a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandName">CommandName</a>). A DisplayName Property is needed to bind the CommandName to UI controls.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_IsCheckable">IsCheckable</a></td><td>
Gets or sets a value indicating whether this instance is a checkable command. Checkable Commands get a Check Box in the MenuItem</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_IsChecked">IsChecked</a></td><td>
Gets or sets a value indicating whether this instance is a toggle command. Toggle Commands get a Check Box in the MenuItem</td></tr></table>&nbsp;
<a href="#plugincommand-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Contracts_PluginCommand_PropertyChanged">PropertyChanged</a></td><td>
Occurs when a property value changes</td></tr></table>&nbsp;
<a href="#plugincommand-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />