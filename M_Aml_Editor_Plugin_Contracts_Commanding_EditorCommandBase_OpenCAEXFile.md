# EditorCommandBase.OpenCAEXFile Method (IEditorCommanding, Stream, OpenFileCommandArguments)
AutomationML Editor 

Calls the command, to open the CAEX file from a stream.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public static bool OpenCAEXFile(
	this IEditorCommanding plugIn,
	Stream fileContent,
	out OpenFileCommandArguments result
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function OpenCAEXFile ( 
	plugIn As IEditorCommanding,
	fileContent As Stream,
	<OutAttribute> ByRef result As OpenFileCommandArguments
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool OpenCAEXFile(
	IEditorCommanding^ plugIn, 
	Stream^ fileContent, 
	[OutAttribute] OpenFileCommandArguments^% result
)
```


#### Parameters
&nbsp;<dl><dt>plugIn</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">Aml.Editor.Plugin.Contracts.Commanding.IEditorCommanding</a><br />The plug in.</dd><dt>fileContent</dt><dd>Type: System.IO.Stream<br />The file content stream.</dd><dt>result</dt><dd>Type: <a href="T_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments">Aml.Editor.Plugin.Contracts.Commanding.OpenFileCommandArguments</a><br />The result.</dd></dl>

#### Return Value
Type: Boolean<br />`true`, if the operation has been executed successfully; `false` if an Error exists or the operation has been canceled. Interpret the result output for details.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase Class</a><br /><a href="Overload_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_OpenCAEXFile">OpenCAEXFile Overload</a><br /><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />