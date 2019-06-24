# AMLEditorCommandEnum Enumeration
AutomationML Editor 

The available commands of the AMLEditor, which can be invoked by a PlugIn, implementing the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_IEditorCommanding">IEditorCommanding</a> interface.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public enum AMLEditorCommandEnum
```

**VB**<br />
``` VB
Public Enumeration AMLEditorCommandEnum
```

**C++**<br />
``` C++
public enum class AMLEditorCommandEnum
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Aml.Editor.Plugin.Contracts.Commanding.AMLEditorCommandEnum.CloseFileCommand">**CloseFileCommand**</td><td>0</td><td>The close file command. Use this command with the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_CloseCAEXFileCommandArguments">CloseCAEXFileCommandArguments</a> callback arguments. The command executes identical to the close command invoked from the File/Close menu item of the AutomationML Editor.</td></tr><tr><td /><td target="F:Aml.Editor.Plugin.Contracts.Commanding.AMLEditorCommandEnum.SaveFileCommand">**SaveFileCommand**</td><td>1</td><td>The save file command. Use this command with the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_SaveCAEXFileCommandArguments">SaveCAEXFileCommandArguments</a> callback arguments. The command executes identical to the save command invoked from the File/Save menu item of the AutomationML Editor.</td></tr><tr><td /><td target="F:Aml.Editor.Plugin.Contracts.Commanding.AMLEditorCommandEnum.OpenFileCommand">**OpenFileCommand**</td><td>2</td><td>The open file command. Use this command with the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_OpenFileCommandArguments">OpenFileCommandArguments</a> callback arguments. The command executes nearly identical to the open command invoked from the File/Open menu item, except that no open file browser dialog is presented to the user.</td></tr><tr><td /><td target="F:Aml.Editor.Plugin.Contracts.Commanding.AMLEditorCommandEnum.NewFileCommand">**NewFileCommand**</td><td>3</td><td>The new file command. Use this command with the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_NewCAEXFileCommandArguments">NewCAEXFileCommandArguments</a> callback arguments. The command executes identical to the close command invoked from the File/New menu item. The new file's CAEX schema is set to the currently selected schema.</td></tr><tr><td /><td target="F:Aml.Editor.Plugin.Contracts.Commanding.AMLEditorCommandEnum.GetCAEXFileCommand">**GetCAEXFileCommand**</td><td>4</td><td>The get current CAEX file command. Use this command with the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_GetCAEXFileCommandArguments">GetCAEXFileCommandArguments</a> callback arguments.</td></tr><tr><td /><td target="F:Aml.Editor.Plugin.Contracts.Commanding.AMLEditorCommandEnum.ImportLibrariesCommand">**ImportLibrariesCommand**</td><td>5</td><td>The command to insert AML libraries from an external file into the current document. Use this command with the <a href="T_Aml_Editor_Plugin_Contracts_Commanding_ImportLibrariesCommandArguments">ImportLibrariesCommandArguments</a> callback arguments. The command executes nearly identical to the import from file command invoked from the File/ImportFromFile menu item, except that no selection dialog is presented to the user, if the command mode is set to silent. In silent mode, libraries are automatically transformed if a schema transformation is needed.</td></tr></table>

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding Namespace</a><br />