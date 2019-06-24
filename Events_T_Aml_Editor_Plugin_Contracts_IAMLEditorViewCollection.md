# IAMLEditorViewCollection Events
AutomationML Editor 

The <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorViewCollection">IAMLEditorViewCollection</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginActivated">PluginActivated</a></td><td>
The Event occurs when the PlugIn is Activated (for example via an Activation Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn has a UI-Control, the AutomationML Editor will show the UI and dock the Control in a Container Window, used for external Views.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginTerminated">PluginTerminated</a></td><td>
Occurs when the PlugIn is terminated (some UserInteraction inside the PlugIn, i. e. a Window is Closed, or via a Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn is a UI-Control <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorView">IAMLEditorView</a>, the control is removed from the Container Window. The State of the currently open AutomationML Document is checked, and if it was modified, the User will be asked to reload it.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorViewCollection_ViewAdded">ViewAdded</a></td><td>
The Event occurs when a view has been added to this collection. The AML editor will handle this event and will dock the added view at the dock position, defined by the view.</td></tr></table>&nbsp;
<a href="#iamleditorviewcollection-events">Back to Top</a>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorViewCollection">IAMLEditorViewCollection Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />