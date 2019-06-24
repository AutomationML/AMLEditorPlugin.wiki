# INotifyAMLDocumentLoad.IsDocumentLoaded Event
AutomationML Editor 

Occurs when the PlugIn has loaded a new document, which should be loaded into the AutomationML editor for editing.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
event EventHandler<CAEXDocument> IsDocumentLoaded
```

**VB**<br />
``` VB
Event IsDocumentLoaded As EventHandler(Of CAEXDocument)
```

**C++**<br />
``` C++
 event EventHandler<CAEXDocument^>^ IsDocumentLoaded {
	void add (EventHandler<CAEXDocument^>^ value);
	void remove (EventHandler<CAEXDocument^>^ value);
}
```


#### Value
Type: System.EventHandler(CAEXDocument)

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_INotifyAMLDocumentLoad">INotifyAMLDocumentLoad Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />