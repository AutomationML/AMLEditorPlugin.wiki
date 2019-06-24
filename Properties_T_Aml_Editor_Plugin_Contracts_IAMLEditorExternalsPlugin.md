# IAMLEditorExternalsPlugin Properties
AutomationML Editor 

The <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin">IAMLEditorExternalsPlugin</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ActivatePlugin">ActivatePlugin</a></td><td>
Gets the Activation command for the PlugIn.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_Commands">Commands</a></td><td>
Gets the List of commands, which are bound to the PlugIn Menu in the AutomationML Editor. The Command Names are shown in a sub-Menu in the PlugIn-Menu.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_DisplayName">DisplayName</a></td><td>
Gets the display name which is shown in the PlugIn Menu in the AutomationML Editor.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsActive">IsActive</a></td><td>
Gets a value indicating whether this instance is active.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsAutoActive">IsAutoActive</a></td><td>
Gets or sets a value indicating whether this instance is automatic active when loaded. This value can be initially set and will be defined by the user.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_IsExternalsViewer">IsExternalsViewer</a></td><td>
Gets a value indicating whether this PlugIn is an externals viewer. An external viewer is provided with a selected external data source like a PLCopenXML document or a COLLADA document or any other content. An external viewer can restrict itself to a specific MIME type <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_MIMEType">MIMEType</a>. If any external content is ready to be viewed, the AML Editors calls the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_ViewExternal">ViewExternal(RefURIAttributeType, Stream)</a> or <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_ViewExternal_1">ViewExternal(RefURIAttributeType, String)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReactive">IsReactive</a></td><td>
Gets a value indicating whether this instance is reactive. Reactive PlugIn will be notified, when the actual CAEX-Object changes (Selection of any Tree view Item in an AutomationML TreeView) via the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeSelectedObject">ChangeSelectedObject(CAEXBasicObject)</a> Method or an AutomationML File is opened via the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_ChangeAMLFilePath">ChangeAMLFilePath(String)</a> Method.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_IsReadonly">IsReadonly</a></td><td>
Gets a value indicating whether this instance is read only. A Read only PlugIn should not change any CAEX Objects.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_MIMEType">MIMEType</a></td><td>
Gets the MIME type defining the content class, this viewer is able to handle. The AML editor looks at the MIME type, found in the external reference or AutomationML container relation. As an example, the MIME type in the Collada is set to "model/vnd.collada+xml".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_PackageName">PackageName</a></td><td>
Gets the package name which is used to download the PlugIn package from a NuGet feed. If a Package name is defined, the AMLEditor can update PlugIn packages independently from its own update cycle.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin_TerminatePlugin">TerminatePlugin</a></td><td>
Gets the Terminate command for the PlugIn.
 (Inherited from <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a>.)</td></tr></table>&nbsp;
<a href="#iamleditorexternalsplugin-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin">IAMLEditorExternalsPlugin Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />