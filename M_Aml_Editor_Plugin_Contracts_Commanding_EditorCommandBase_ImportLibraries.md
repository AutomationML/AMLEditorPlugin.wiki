# EditorCommandBase.ImportLibraries Method 
AutomationML Editor 

Calls the command, to open the CAEX file.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public static bool ImportLibraries(
	this IEditorCommanding plugIn,
	string filePath,
	List<string> libraryNames,
	bool isSilent,
	out ImportLibrariesCommandArguments result
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ImportLibraries ( 
	plugIn As IEditorCommanding,
	filePath As String,
	libraryNames As List(Of String),
	isSilent As Boolean,
	<OutAttribute> ByRef result As ImportLibrariesCommandArguments
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool ImportLibraries(
	IEditorCommanding^ plugIn, 
	String^ filePath, 
	List<String^>^ libraryNames, 
	bool isSilent, 
	[OutAttribute] ImportLibrariesCommandArguments^% result
)
```


#### Parameters
&nbsp;<dl><dt>plugIn</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">Aml.Editor.Plugin.Contracts.Commanding.IEditorCommanding</a><br />The plug in.</dd><dt>filePath</dt><dd>Type: System.String<br />The file path.</dd><dt>libraryNames</dt><dd>Type: System.Collections.Generic.List(String)<br />The library names.</dd><dt>isSilent</dt><dd>Type: System.Boolean<br />if set to `true` no user interaction is required.</dd><dt>result</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_Commanding_ImportLibrariesCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.ImportLibrariesCommandArguments</a><br />The result.</dd></dl>

#### Return Value
Type: Boolean<br />`true`, if the operation has been executed successfully; `false` if an Error exists or the operation has been canceled. Interpret the result output for details.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />