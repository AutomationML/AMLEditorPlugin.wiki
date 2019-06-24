# PluginBase Methods
AutomationML Editor 

The <a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_ActivateCommandCanExecute">ActivateCommandCanExecute</a></td><td>
Test, if the <a href="P_Aml_Editor_Plugin_Base_PluginBase_ActivatePlugin">ActivatePlugin</a> can execute.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_ActivateCommandExecute">ActivateCommandExecute</a></td><td>
The <a href="P_Aml_Editor_Plugin_Base_PluginBase_ActivatePlugin">ActivatePlugin</a> Execution Action. The <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsActive">IsActive</a> Property is set to true and the <a href="E_Aml_Editor_Plugin_Base_PluginBase_PluginActivated">PluginActivated</a> Event is raised.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_ChangeAMLFilePath">ChangeAMLFilePath</a></td><td>
Changes the current amlFilePath. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReactive">IsReactive</a> Property is set to true and the Currently opened AutomationML File changes in the AMLEditor Host Application.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_ChangeSelectedObject">ChangeSelectedObject</a></td><td>
Changes the selected object. The Host Application will call this method when the PlugIns <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReactive">IsReactive</a> Property is set to true and the Current Selection changes in the AMLEditor Host Application.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_ExecuteCommand">ExecuteCommand</a></td><td>
This Method enables the AutomationML Editor to execute a command. Only those commands are executable, which are identifiable via the <a href="T_Aml_Editor_Plugin_Contracts_PluginCommandsEnum">PluginCommandsEnum</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_PublishAutomationMLFileAndObject">PublishAutomationMLFileAndObject</a></td><td>
PublishAutomationMLFileAndObject after the PlugIn is activated. This Method is called by the AutomationML Editor when the <a href="E_Aml_Editor_Plugin_Base_PluginBase_PluginActivated">PluginActivated</a> Event is handled. The AutomationML Editor will send the actual Path of the AutomationML File and the actual selected Object to the PlugIn, when an AutomationML File is currently open. If the Activation happened, when no AutomationML File was opened so far, the PlugIn will be informed as soon as this will happen, but only if the <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReactive">IsReactive</a> Flag is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_RaisePluginActivated">RaisePluginActivated</a></td><td>
Raises the PlugIn activated.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_RaisePluginTerminated">RaisePluginTerminated</a></td><td>
Raises the PlugIn terminated.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_TerminateCommandCanExecute">TerminateCommandCanExecute</a></td><td>
Test, if the <a href="P_Aml_Editor_Plugin_Base_PluginBase_TerminatePlugin">TerminatePlugin</a> can execute.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase_TerminateCommandExecute">TerminateCommandExecute</a></td><td>
The <a href="P_Aml_Editor_Plugin_Base_PluginBase_TerminatePlugin">TerminatePlugin</a> Execution Action. The <a href="P_Aml_Editor_Plugin_Base_PluginBase_IsActive">IsActive</a> Property is set to false and the <a href="E_Aml_Editor_Plugin_Base_PluginBase_PluginTerminated">PluginTerminated</a> Event is raised.</td></tr></table>&nbsp;
<a href="#pluginbase-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />