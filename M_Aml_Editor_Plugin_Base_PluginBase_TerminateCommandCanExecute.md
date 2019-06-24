# PluginBase.TerminateCommandCanExecute Method 
AutomationML Editor 

Test, if the <a href="P_Aml_Editor_Plugin_Base_PluginBase_TerminatePlugin">TerminatePlugin</a> can execute.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
protected virtual bool TerminateCommandCanExecute(
	Object parameter
)
```

**VB**<br />
``` VB
Protected Overridable Function TerminateCommandCanExecute ( 
	parameter As Object
) As Boolean
```

**C++**<br />
``` C++
protected:
virtual bool TerminateCommandCanExecute(
	Object^ parameter
)
```


#### Parameters
&nbsp;<dl><dt>parameter</dt><dd>Type: System.Object<br />parameter may contain the FilePath of the Active AMLDocument if a document is loaded, otherwise it is null or empty</dd></dl>

#### Return Value
Type: Boolean<br />true, if command can execute

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />