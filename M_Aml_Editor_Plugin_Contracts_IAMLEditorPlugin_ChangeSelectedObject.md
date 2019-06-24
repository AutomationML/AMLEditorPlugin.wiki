# IAMLEditorPlugin.ChangeSelectedObject Method 
AutomationML Editor 

Changes the selected object. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a> Property is set to true and the Current Selection changes in the AMLEditor Host Application.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
void ChangeSelectedObject(
	CAEXBasicObject selectedObject
)
```

**VB**<br />
``` VB
Sub ChangeSelectedObject ( 
	selectedObject As CAEXBasicObject
)
```

**C++**<br />
``` C++
void ChangeSelectedObject(
	CAEXBasicObject^ selectedObject
)
```


#### Parameters
&nbsp;<dl><dt>selectedObject</dt><dd>Type: CAEXBasicObject<br />The selected CAEX - object.</dd></dl>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />