# EditorCommandArguments.Cancelled Property 
AutomationML Editor 

Gets or sets a value indicating whether an interactive operation has been canceled by the user.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public bool Cancelled { get; set; }
```

**VB**<br />
``` VB
Public Property Cancelled As Boolean
	Get
	Set
```

**C++**<br />
``` C++
public:
property bool Cancelled {
	bool get ();
	void set (bool value);
}
```


#### Property Value
Type: Boolean

## Remarks
The PlugIn application should check the Canceled property before accessing any properties in a class derived from EditorCommandArguments; otherwise, the property will raise an InvalidOperationException if the operation was aborted.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">EditorCommandArguments Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />