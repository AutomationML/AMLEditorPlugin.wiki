# IAMLEditorPlugin.PublishAutomationMLFileAndObject Method 
AutomationML Editor 

PublishAutomationMLFileAndObject after the PlugIn is activated. This Method is called by the AutomationML Editor when the <a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginActivated">PluginActivated</a> Event is handled. The AutomationML Editor will send the actual Path of the AutomationML File and the actual selected Object to the PlugIn, when an AutomationML File is currently open. If the Activation happened, when no AutomationML File was opened so far, the PlugIn will be informed as soon as this will happen, but only if the <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a> Flag is set to true.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
void PublishAutomationMLFileAndObject(
	string amlFilePath,
	CAEXBasicObject selectedObject
)
```

**VB**<br />
``` VB
Sub PublishAutomationMLFileAndObject ( 
	amlFilePath As String,
	selectedObject As CAEXBasicObject
)
```

**C++**<br />
``` C++
void PublishAutomationMLFileAndObject(
	String^ amlFilePath, 
	CAEXBasicObject^ selectedObject
)
```


#### Parameters
&nbsp;<dl><dt>amlFilePath</dt><dd>Type: System.String<br />The AML file path.</dd><dt>selectedObject</dt><dd>Type: CAEXBasicObject<br />The selected CAEX Object.</dd></dl>

## Examples

```
// To Load the content of the AutomationML Document the AmlEngine can be used
var document = CAECDocument.LoadFromFile (amlFilePath);        ///
```


## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />