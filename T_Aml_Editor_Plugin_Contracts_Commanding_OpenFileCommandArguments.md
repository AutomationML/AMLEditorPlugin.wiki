# OpenFileCommandArguments Class
AutomationML Editor 

The command arguments for the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">OpenFileCommand</a>


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.EditorCommandArguments</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Aml.Editor.Plugin.Contracts.Commanding.OpenFileCommandArguments<br />
**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public sealed class OpenFileCommandArguments : EditorCommandArguments
```

**VB**<br />
``` VB
Public NotInheritable Class OpenFileCommandArguments
	Inherits EditorCommandArguments
```

**C++**<br />
``` C++
public ref class OpenFileCommandArguments sealed : public EditorCommandArguments
```

The OpenFileCommandArguments type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments__ctor">OpenFileCommandArguments(Stream)</a></td><td>
Initializes a new instance of the OpenFileCommandArguments class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments__ctor_1">OpenFileCommandArguments(String)</a></td><td>
Initializes a new instance of the OpenFileCommandArguments class.</td></tr></table>&nbsp;
<a href="#openfilecommandarguments-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Arguments">Arguments</a></td><td>
Gets or sets the input arguments for a command. Specific access properties to the arguments array are provided by the derived classes.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">EditorCommandArguments</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Cancelled">Cancelled</a></td><td>
Gets or sets a value indicating whether an interactive operation has been canceled by the user.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">EditorCommandArguments</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Error">Error</a></td><td>
Gets a value indicating which error occurred during the operation.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">EditorCommandArguments</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments_FileContent">FileContent</a></td><td>
Gets the file content as a stream for the Opened file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments_FilePath">FilePath</a></td><td>
Gets the file path for the Opened file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments_Result">Result</a></td><td>
Gets the result of the command. Specific type conversions for this property are provided by the derived classes.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">EditorCommandArguments</a>.)</td></tr></table>&nbsp;
<a href="#openfilecommandarguments-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br /><a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.EditorCommandArguments</a><br />