# PluginCommand Properties
AutomationML Editor 

The <a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_Command">Command</a></td><td>
Gets or sets the command, as an example a <a href="T_Aml_Editor_Plugin_Contracts_RelayCommand_1">RelayCommand(T)</a>. A Command Parameter is set to the FilePath of the Active AMLDocument if a document is loaded, otherwise it is null or empty.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandButtonContent">CommandButtonContent</a></td><td>
Gets or sets the button content which should be used, if the command is bound to a button control. This is an alternative to the <a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandIcon">CommandIcon</a> property if the button content is not an icon but any content. The content will be loaded to the Button using a content presenter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandIcon">CommandIcon</a></td><td>
Gets or sets the command icon which should be used, if the command is bound to a button control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandName">CommandName</a></td><td>
Gets or sets the name of the command used by the AutomationML Editor to show the Command in the PlugIn Menu</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandToolTip">CommandToolTip</a></td><td>
Gets or sets the command tool tip</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_DisplayName">DisplayName</a></td><td>
Gets the display name (This returns only the <a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandName">CommandName</a>). A DisplayName Property is needed to bind the CommandName to UI controls.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_IsCheckable">IsCheckable</a></td><td>
Gets or sets a value indicating whether this instance is a checkable command. Checkable Commands get a Check Box in the MenuItem</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_IsChecked">IsChecked</a></td><td>
Gets or sets a value indicating whether this instance is a toggle command. Toggle Commands get a Check Box in the MenuItem</td></tr></table>&nbsp;
<a href="#plugincommand-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />