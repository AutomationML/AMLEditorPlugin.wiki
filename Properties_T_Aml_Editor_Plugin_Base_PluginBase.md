# PluginBase Properties
AutomationML Editor 

The <a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_ActivatePlugin">ActivatePlugin</a></td><td>
Gets the Activation command for the PlugIn.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_Commands">Commands</a></td><td>
Gets the List of commands, which are bound to the PlugIn Menu in the AutomationML Editor. The Command Names are shown in a sub-Menu in the PlugIn-Menu.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_DisplayName">DisplayName</a></td><td>
Gets the display name which is shown in the PlugIn Menu in the AutomationML Editor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_IsActive">IsActive</a></td><td>
Gets a value indicating whether this instance is active.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_IsAutoActive">IsAutoActive</a></td><td>
Gets or sets a value indicating whether this instance is automatic active when loaded. This value can be initially set and will be defined by the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReactive">IsReactive</a></td><td>
Gets a value indicating whether this instance is reactive. Reactive PlugIn will be notified, when the actual CAEX-Object changes (Selection of any Tree view Item in an AutomationML TreeView) via the <a href="M_Aml_Editor_Plugin_Base_PluginBase_ChangeSelectedObject">ChangeSelectedObject(CAEXBasicObject)</a> Method or an AutomationML File is opened via the <a href="M_Aml_Editor_Plugin_Base_PluginBase_ChangeAMLFilePath">ChangeAMLFilePath(String)</a> Method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_IsReadonly">IsReadonly</a></td><td>
Gets a value indicating whether this instance is read only. A Read only PlugIn should not change any CAEX Objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_PackageName">PackageName</a></td><td>
Gets the package name which is used to download the PlugIn package from a NuGet feed. If a Package name is defined, the AMLEditor can update PlugIn packages independently from its own update cycle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Base_PluginBase_TerminatePlugin">TerminatePlugin</a></td><td>
Gets the Terminate command for the PlugIn.</td></tr></table>&nbsp;
<a href="#pluginbase-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Base_PluginBase">PluginBase Class</a><br /><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />