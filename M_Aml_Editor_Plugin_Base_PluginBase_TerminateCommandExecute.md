# PluginBase.TerminateCommandExecute Method 
AutomationML Editor 

The <a href="P_Aml_Editor_Plugin_Base_PluginBase_TerminatePlugin">TerminatePlugin</a> Execution Action. The <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsActive">IsActive</a> Property is set to false and the <a href="E_Aml_Editor_Plugin_Base_PluginBase_PluginTerminated">PluginTerminated</a> Event is raised.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
protected virtual void TerminateCommandExecute(
	Object parameter
)
```

**VB**<br />
``` VB
Protected Overridable Sub TerminateCommandExecute ( 
	parameter As Object
)
```

**C++**<br />
``` C++
protected:
virtual void TerminateCommandExecute(
	Object^ parameter
)
```


#### Parameters
&nbsp;<dl><dt>parameter</dt><dd>Type: System.Object<br />parameter may contain the FilePath of the Active AMLDocument if a document is loaded, otherwise it is null or empty</dd></dl>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />