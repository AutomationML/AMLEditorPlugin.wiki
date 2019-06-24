# EditorCommandArguments Class
AutomationML Editor 

This class defines the base command properties for an AMLEditor command.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Aml.Editor.Plugin.Contracts.Commanding.EditorCommandArguments<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy">More...</a>
**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract class EditorCommandArguments
```

**VB**<br />
``` VB
Public MustInherit Class EditorCommandArguments
```

**C++**<br />
``` C++
public ref class EditorCommandArguments abstract
```

The EditorCommandArguments type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments__ctor">EditorCommandArguments</a></td><td>
Initializes a new instance of the EditorCommandArguments class</td></tr></table>&nbsp;
<a href="#editorcommandarguments-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Arguments">Arguments</a></td><td>
Gets or sets the input arguments for a command. Specific access properties to the arguments array are provided by the derived classes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Cancelled">Cancelled</a></td><td>
Gets or sets a value indicating whether an interactive operation has been canceled by the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Error">Error</a></td><td>
Gets a value indicating which error occurred during the operation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Result">Result</a></td><td>
Gets the result of the command. Specific type conversions for this property are provided by the derived classes.</td></tr></table>&nbsp;
<a href="#editorcommandarguments-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;Aml.Editor.Plugin.Contracts.Commanding.EditorCommandArguments<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aml_Editor_Plugin_Contracts_Commanding_CloseCAEXFileCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.CloseCAEXFileCommandArguments</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aml_Editor_Plugin_Contracts_Commanding_GetCAEXFileCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.GetCAEXFileCommandArguments</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aml_Editor_Plugin_Contracts_Commanding_ImportLibrariesCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.ImportLibrariesCommandArguments</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aml_Editor_Plugin_Contracts_Commanding_NewCAEXFileCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.NewCAEXFileCommandArguments</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.OpenFileCommandArguments</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aml_Editor_Plugin_Contracts_Commanding_SaveCAEXFileCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.SaveCAEXFileCommandArguments</a><br />