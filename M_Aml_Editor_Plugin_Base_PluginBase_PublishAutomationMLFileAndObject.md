# PluginBase.PublishAutomationMLFileAndObject Method 
AutomationML Editor 

PublishAutomationMLFileAndObject after the PlugIn is activated. This Method is called by the AutomationML Editor when the <a href="E_Aml_Editor_Plugin_Base_PluginBase_PluginActivated">PluginActivated</a> Event is handled. The AutomationML Editor will send the actual Path of the AutomationML File and the actual selected Object to the PlugIn, when an AutomationML File is currently open. If the Activation happened, when no AutomationML File was opened so far, the PlugIn will be informed as soon as this will happen, but only if the <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReactive">IsReactive</a> Flag is set to true.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract void PublishAutomationMLFileAndObject(
	string amlFilePath,
	CAEXBasicObject selectedObject
)
```

**VB**<br />
``` VB
Public MustOverride Sub PublishAutomationMLFileAndObject ( 
	amlFilePath As String,
	selectedObject As CAEXBasicObject
)
```

**C++**<br />
``` C++
public:
virtual void PublishAutomationMLFileAndObject(
	String^ amlFilePath, 
	CAEXBasicObject^ selectedObject
) abstract
```


#### Parameters
&nbsp;<dl><dt>amlFilePath</dt><dd>Type: System.String<br />The AML file path.</dd><dt>selectedObject</dt><dd>Type: CAEXBasicObject<br />The selected CAEX Object.</dd></dl>

#### Implements
<a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PublishAutomationMLFileAndObject">IAMLEditorPlugin.PublishAutomationMLFileAndObject(String, CAEXBasicObject)</a><br />

## Examples

```
// To Load the content of the AutomationML Document the AmlEngine can be used
var document = CAECDocument.LoadFromFile (amlFilePath);
```


## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />