# PluginBase.PluginActivated Event
AutomationML Editor 

The Event occurs when the PlugIn is Activated (for example via an Activation Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn has a UI-Control, the AutomationML Editor will show the UI and dock the Control in a Container Window, used for external Views.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public event EventHandler PluginActivated
```

**VB**<br />
``` VB
Public Event PluginActivated As EventHandler
```

**C++**<br />
``` C++
public:
virtual  event EventHandler^ PluginActivated {
	void add (EventHandler^ value);
	void remove (EventHandler^ value);
}
```


#### Value
Type: System.EventHandler

#### Implements
<a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginActivated">IAMLEditorPlugin.PluginActivated</a><br />

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />