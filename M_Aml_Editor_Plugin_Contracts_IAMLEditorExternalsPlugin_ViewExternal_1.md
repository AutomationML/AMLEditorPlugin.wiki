# IAMLEditorExternalsPlugin.ViewExternal Method (RefURIAttributeType, String)
AutomationML Editor 

This method is called by the AML editor if the PlugIn's property <a href="P_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_IsExternalsViewer">IsExternalsViewer</a> returns `true` and the URI attribute references a file.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
void ViewExternal(
	RefURIAttributeType attribute,
	string filePath
)
```

**VB**<br />
``` VB
Sub ViewExternal ( 
	attribute As RefURIAttributeType,
	filePath As String
)
```

**C++**<br />
``` C++
void ViewExternal(
	RefURIAttributeType^ attribute, 
	String^ filePath
)
```


#### Parameters
&nbsp;<dl><dt>attribute</dt><dd>Type: RefURIAttributeType<br />The attribute.</dd><dt>filePath</dt><dd>Type: System.String<br />The file path.</dd></dl>

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin">IAMLEditorExternalsPlugin Interface</a><br /><a href="Overload_Aml_Editor_Plugin_Contracts_IAMLEditorExternalsPlugin_ViewExternal">ViewExternal Overload</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />