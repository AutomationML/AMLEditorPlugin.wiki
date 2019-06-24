# EditorCommandArguments.Error Property 
AutomationML Editor 

Gets a value indicating which error occurred during the operation.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public Exception Error { get; set; }
```

**VB**<br />
``` VB
Public Property Error As Exception
	Get
	Set
```

**C++**<br />
``` C++
public:
property Exception^ Error {
	Exception^ get ();
	void set (Exception^ value);
}
```


#### Property Value
Type: Exception

## Remarks
If an exception is raised during an operation, the AutoamtionML editor will assign the exception to the Error property. The PlugIn application should check the Error property before accessing any properties in a class derived from EditorCommandArguments; otherwise, the property will raise a TargetInvocationException with its InnerException property holding a reference to Error. The value of the Error property is null if the operation was completed successful or canceled.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">EditorCommandArguments Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />