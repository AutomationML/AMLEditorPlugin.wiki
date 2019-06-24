# IEditorCommanding Interface
AutomationML Editor 

This interface is a PlugIn interface, that provides a callback function, which can be used to execute commands provided by the AMLEditor.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public interface IEditorCommanding : IAMLEditorPlugin
```

**VB**<br />
``` VB
Public Interface IEditorCommanding
	Inherits IAMLEditorPlugin
```

**C++**<br />
``` C++
public interface class IEditorCommanding : IAMLEditorPlugin
```

The IEditorCommanding type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ActivatePlugin">ActivatePlugin</a></td><td>
Gets the Activation command for the PlugIn.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_Commands">Commands</a></td><td>
Gets the List of commands, which are bound to the PlugIn Menu in the AutomationML Editor. The Command Names are shown in a sub-Menu in the PlugIn-Menu.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_DisplayName">DisplayName</a></td><td>
Gets the display name which is shown in the PlugIn Menu in the AutomationML Editor.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding_EditorCommand">EditorCommand</a></td><td>
Property set by the AMLEditor to provide a callback function to a PlugIn, which can be used to execute an editor command. All available commands are listed in <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">AMLEditorCommandEnum</a>. The current implementation only supports synchronous execution of commands.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsActive">IsActive</a></td><td>
Gets a value indicating whether this instance is active.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsAutoActive">IsAutoActive</a></td><td>
Gets or sets a value indicating whether this instance is automatic active when loaded. This value can be initially set and will be defined by the user.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a></td><td>
Gets a value indicating whether this instance is reactive. Reactive PlugIn will be notified, when the actual CAEX-Object changes (Selection of any Tree view Item in an AutomationML TreeView) via the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeSelectedObject">ChangeSelectedObject(CAEXBasicObject)</a> Method or an AutomationML File is opened via the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeAMLFilePath">ChangeAMLFilePath(String)</a> Method.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReadonly">IsReadonly</a></td><td>
Gets a value indicating whether this instance is read only. A Read only PlugIn should not change any CAEX Objects.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PackageName">PackageName</a></td><td>
Gets the package name which is used to download the PlugIn package from a NuGet feed. If a Package name is defined, the AMLEditor can update PlugIn packages independently from its own update cycle.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_TerminatePlugin">TerminatePlugin</a></td><td>
Gets the Terminate command for the PlugIn.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr></table>&nbsp;
<a href="#ieditorcommanding-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeAMLFilePath">ChangeAMLFilePath</a></td><td>
Changes the current amlFilePath. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a> Property is set to true and the Currently opened AutomationML File changes in the AMLEditor Host Application.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeSelectedObject">ChangeSelectedObject</a></td><td>
Changes the selected object. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a> Property is set to true and the Current Selection changes in the AMLEditor Host Application.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ExecuteCommand">ExecuteCommand</a></td><td>
This Method enables the AutomationML Editor to execute a command. Only those commands are executable, which are identifiable via the <a href="T_Aml_Editor_Plugin_Contracts_PluginCommandsEnum">PluginCommandsEnum</a>.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PublishAutomationMLFileAndObject">PublishAutomationMLFileAndObject</a></td><td>
PublishAutomationMLFileAndObject after the PlugIn is activated. This Method is called by the AutomationML Editor when the <a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginActivated">PluginActivated</a> Event is handled. The AutomationML Editor will send the actual Path of the AutomationML File and the actual selected Object to the PlugIn, when an AutomationML File is currently open. If the Activation happened, when no AutomationML File was opened so far, the PlugIn will be informed as soon as this will happen, but only if the <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a> Flag is set to true.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr></table>&nbsp;
<a href="#ieditorcommanding-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginActivated">PluginActivated</a></td><td>
The Event occurs when the PlugIn is Activated (for example via an Activation Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn has a UI-Control, the AutomationML Editor will show the UI and dock the Control in a Container Window, used for external Views.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PluginTerminated">PluginTerminated</a></td><td>
Occurs when the PlugIn is terminated (some UserInteraction inside the PlugIn, i. e. a Window is Closed, or via a Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn is a UI-Control <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorView">IAMLEditorView</a>, the control is removed from the Container Window. The State of the currently open AutomationML Document is checked, and if it was modified, the User will be asked to reload it.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr></table>&nbsp;
<a href="#ieditorcommanding-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_CloseCAEXFile">CloseCAEXFile</a></td><td>
Calls the command, to close the CAEX file.
 (Defined by <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_GetCAEXFileCommand">GetCAEXFileCommand</a></td><td>
Calls the command, to get the currently edited CAEX file from the AutomationML editor.
 (Defined by <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_ImportLibraries">ImportLibraries</a></td><td>
Calls the command, to open the CAEX file.
 (Defined by <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_NewCAEXFile">NewCAEXFile</a></td><td>
Calls the command, to create a new CAEX file.
 (Defined by <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_OpenCAEXFile_1">OpenCAEXFile(String, OpenFileCommandArguments)</a></td><td>Overloaded.  
Calls the command, to open the CAEX file.
 (Defined by <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_OpenCAEXFile">OpenCAEXFile(Stream, OpenFileCommandArguments)</a></td><td>Overloaded.  
Calls the command, to open the CAEX file from a stream.
 (Defined by <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase_SaveCAEXFile">SaveCAEXFile</a></td><td>
Calls the command, to save the CAEX file.
 (Defined by <a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a>.)</td></tr></table>&nbsp;
<a href="#ieditorcommanding-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br /><a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">Aml.Editor.Plugin.Contracts.IAMLEditorPlugin</a><br />