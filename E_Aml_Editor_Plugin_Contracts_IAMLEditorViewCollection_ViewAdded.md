# IAMLEditorViewCollection.ViewAdded Event
AutomationML Editor 

The Event occurs when a view has been added to this collection. The AML editor will handle this event and will dock the added view at the dock position, defined by the view.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
event EventHandler<IAMLEditorView> ViewAdded
```

**VB**<br />
``` VB
Event ViewAdded As EventHandler(Of IAMLEditorView)
```

**C++**<br />
``` C++
 event EventHandler<IAMLEditorView^>^ ViewAdded {
	void add (EventHandler<IAMLEditorView^>^ value);
	void remove (EventHandler<IAMLEditorView^>^ value);
}
```


#### Value
Type: System.EventHandler(<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorView">IAMLEditorView</a>)

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorViewCollection">IAMLEditorViewCollection Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />