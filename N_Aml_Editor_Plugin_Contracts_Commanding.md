# Aml.Editor.Plugin.Contracts.Commanding Namespace
AutomationML Editor 

The Aml.Editor.Plugin.Commanding name space contains a specific PlugIn Interface class to enable a PlugIn to call a specific command of the AMLEditor using a callback function. Each command has an assigned command argument class, which should be used with the command.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_CloseCAEXFileCommandArguments">CloseCAEXFileCommandArguments</a></td><td>
The command arguments for the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">CloseFileCommand</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandArguments">EditorCommandArguments</a></td><td>
This class defines the base command properties for an AMLEditor command.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_EditorCommandBase">EditorCommandBase</a></td><td>
Some extension methods, which can be used to get access to the commanding interface of a PlugIn</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_GetCAEXFileCommandArguments">GetCAEXFileCommandArguments</a></td><td>
The command arguments for the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">GetCAEXFileCommand</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_ImportLibrariesCommandArguments">ImportLibrariesCommandArguments</a></td><td>
The command arguments for the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">ImportLibrariesCommand</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_NewCAEXFileCommandArguments">NewCAEXFileCommandArguments</a></td><td>
The command arguments for the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">NewFileCommand</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments">OpenFileCommandArguments</a></td><td>
The command arguments for the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">OpenFileCommand</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_SaveCAEXFileCommandArguments">SaveCAEXFileCommandArguments</a></td><td>
The command arguments for the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">SaveFileCommand</a></td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a></td><td>
This interface is a PlugIn interface, that provides a callback function, which can be used to execute commands provided by the AMLEditor.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_CommandExecution">CommandExecution</a></td><td>
This delegate type defines the callback function, provided by the AMLEditor to a PlugIn, implementing the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a> interface.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Aml_Editor_Plugin_Contracts_Commanding_AMLEditorCommandEnum">AMLEditorCommandEnum</a></td><td>
The available commands of the AMLEditor, which can be invoked by a PlugIn, implementing the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a> interface.</td></tr></table>&nbsp;
