# PluginBase.ChangeSelectedObject Method 
AutomationML Editor 

Changes the selected object. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReactive">IsReactive</a> Property is set to true and the Current Selection changes in the AMLEditor Host Application.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract void ChangeSelectedObject(
	CAEXBasicObject selectedObject
)
```

**VB**<br />
``` VB
Public MustOverride Sub ChangeSelectedObject ( 
	selectedObject As CAEXBasicObject
)
```

**C++**<br />
``` C++
public:
virtual void ChangeSelectedObject(
	CAEXBasicObject^ selectedObject
) abstract
```


#### Parameters
&nbsp;<dl><dt>selectedObject</dt><dd>Type: CAEXBasicObject<br />The selected CAEX - object.</dd></dl>

#### Implements
<a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeSelectedObject">IAMLEditorPlugin.ChangeSelectedObject(CAEXBasicObject)</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />