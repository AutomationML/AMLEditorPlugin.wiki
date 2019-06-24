# PluginBase.ChangeAMLFilePath Method 
AutomationML Editor 

Changes the current amlFilePath. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReactive">IsReactive</a> Property is set to true and the Currently opened AutomationML File changes in the AMLEditor Host Application.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract void ChangeAMLFilePath(
	string amlFilePath
)
```

**VB**<br />
``` VB
Public MustOverride Sub ChangeAMLFilePath ( 
	amlFilePath As String
)
```

**C++**<br />
``` C++
public:
virtual void ChangeAMLFilePath(
	String^ amlFilePath
) abstract
```


#### Parameters
&nbsp;<dl><dt>amlFilePath</dt><dd>Type: System.String<br />The Path to the current AML File in the AML Editor.</dd></dl>

#### Implements
<a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeAMLFilePath">IAMLEditorPlugin.ChangeAMLFilePath(String)</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />