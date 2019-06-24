# IEditorCommanding Methods
AutomationML Editor 

The <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a> type exposes the following members.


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
<a href="#ieditorcommanding-methods">Back to Top</a>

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
<a href="#ieditorcommanding-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />