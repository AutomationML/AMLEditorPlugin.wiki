# ImportLibrariesCommandArguments Constructor 
AutomationML Editor 

Initializes a new instance of the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_ImportLibrariesCommandArguments">ImportLibrariesCommandArguments</a> class.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public ImportLibrariesCommandArguments(
	string fileName,
	List<string> libraryNames,
	bool silent
)
```

**VB**<br />
``` VB
Public Sub New ( 
	fileName As String,
	libraryNames As List(Of String),
	silent As Boolean
)
```

**C++**<br />
``` C++
public:
ImportLibrariesCommandArguments(
	String^ fileName, 
	List<String^>^ libraryNames, 
	bool silent
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: System.String<br />Name of the file.</dd><dt>libraryNames</dt><dd>Type: System.Collections.Generic.List(String)<br />The library names.</dd><dt>silent</dt><dd>Type: System.Boolean<br />if set to `true` the import command doesn't require a user interaction.</dd></dl>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_Commanding_ImportLibrariesCommandArguments">ImportLibrariesCommandArguments Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />