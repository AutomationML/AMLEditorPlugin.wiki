# IAMLEditorExternalsPlugin.IsExternalsViewer Property 
AutomationML Editor 

Gets a value indicating whether this PlugIn is an externals viewer. An external viewer is provided with a selected external data source like a PLCopenXML document or a COLLADA document or any other content. An external viewer can restrict itself to a specific MIME type <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_MIMEType">MIMEType</a>. If any external content is ready to be viewed, the AML Editors calls the <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_ViewExternal">ViewExternal(RefURIAttributeType, Stream)</a> or <a href="M_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_ViewExternal_1">ViewExternal(RefURIAttributeType, String)</a>.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
bool IsExternalsViewer { get; }
```

**VB**<br />
``` VB
ReadOnly Property IsExternalsViewer As Boolean
	Get
```

**C++**<br />
``` C++
property bool IsExternalsViewer {
	bool get ();
}
```


#### Property Value
Type: Boolean<br />`true` if this instance is externals viewer; otherwise, `false`.

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin">IAMLEditorExternalsPlugin Interface</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />