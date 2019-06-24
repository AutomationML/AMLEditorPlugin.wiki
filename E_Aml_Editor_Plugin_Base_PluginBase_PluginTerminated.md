# PluginBase.PluginTerminated Event
AutomationML Editor 

Occurs when the PlugIn is terminated (some UserInteraction inside the PlugIn, i. e. a Window is Closed, or via a Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn is a UI-Control <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorView">IAMLEditorView</a>, the control is removed from the Container Window. The State of the currently open AutomationML Document is checked, and if it was modified, the User will be asked to reload it.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public event EventHandler PluginTerminated
```

**VB**<br />
``` VB
Public Event PluginTerminated As EventHandler
```

**C++**<br />
``` C++
public:
virtual  event EventHandler^ PluginTerminated {
	void add (EventHandler^ value);
	void remove (EventHandler^ value);
}
```


#### Value
Type: System.EventHandler

#### Implements
<a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginTerminated">IAMLEditorPlugin.PluginTerminated</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />