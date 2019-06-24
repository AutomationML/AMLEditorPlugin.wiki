# IAMLEditorPlugin.ChangeAMLFilePath Method 
AutomationML Editor 

Changes the current amlFilePath. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a> Property is set to true and the Currently opened AutomationML File changes in the AMLEditor Host Application.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
void ChangeAMLFilePath(
	string amlFilePath
)
```

**VB**<br />
``` VB
Sub ChangeAMLFilePath ( 
	amlFilePath As String
)
```

**C++**<br />
``` C++
void ChangeAMLFilePath(
	String^ amlFilePath
)
```


#### Parameters
&nbsp;<dl><dt>amlFilePath</dt><dd>Type: System.String<br />The Path to the current AML File in the AML Editor.</dd></dl>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />