# PluginCommand.CommandButtonContent Property 
AutomationML Editor 

Gets or sets the button content which should be used, if the command is bound to a button control. This is an alternative to the <a href="P_Aml_Editor_Plugin_Contracts_PluginCommand_CommandIcon">CommandIcon</a> property if the button content is not an icon but any content. The content will be loaded to the Button using a content presenter.

**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public FrameworkElement CommandButtonContent { get; set; }
```

**VB**<br />
``` VB
Public Property CommandButtonContent As FrameworkElement
	Get
	Set
```

**C++**<br />
``` C++
public:
property FrameworkElement^ CommandButtonContent {
	FrameworkElement^ get ();
	void set (FrameworkElement^ value);
}
```


#### Property Value
Type: FrameworkElement

## See Also


#### Reference
<a href="T_Aml_Editor_Plugin_Contracts_PluginCommand">PluginCommand Class</a><br /><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts Namespace</a><br />