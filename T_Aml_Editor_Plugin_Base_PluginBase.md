# PluginBase Class
AutomationML Editor 

PluginBase is an abstract base class for PlugIn Implementation which is a basic implementation of the <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorPlugin">IAMLEditorPlugin</a> PlugIn Interface


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Aml.Editor.Plugin.Base.PluginBase<br />
**Namespace:**&nbsp;<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a><br />**Assembly:**&nbsp;AML.Editor.PluginContracts (in AML.Editor.PluginContracts.dll) Version: 2.1

## Syntax

**C#**<br />
``` C#
public abstract class PluginBase : IAMLEditorPlugin
```

**VB**<br />
``` VB
Public MustInherit Class PluginBase
	Implements IAMLEditorPlugin
```

**C++**<br />
``` C++
public ref class PluginBase abstract : IAMLEditorPlugin
```

The PluginBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aml_Editor_Plugin_Base_PluginBase__ctor">PluginBase</a></td><td>
Initializes a new instance of the PluginBase class which contains the two PlugIn Commands <a href="P_Aml_Editor_Plugin_Base_PluginBase_ActivatePlugin">ActivatePlugin</a> and <a href="P_Aml_Editor_Plugin_Base_PluginBase_TerminatePlugin">TerminatePlugin</a> which every PlugIn should have.</td></tr></table>&nbsp;
<a href="#pluginbase-class">Back to Top</a>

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
<a href="#pluginbase-class">Back to Top</a>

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
<a href="#pluginbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Base_PluginBase_PluginActivated">PluginActivated</a></td><td>
The Event occurs when the PlugIn is Activated (for example via an Activation Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn has a UI-Control, the AutomationML Editor will show the UI and dock the Control in a Container Window, used for external Views.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Aml_Editor_Plugin_Base_PluginBase_PluginTerminated">PluginTerminated</a></td><td>
Occurs when the PlugIn is terminated (some UserInteraction inside the PlugIn, i. e. a Window is Closed, or via a Command). This event is raised by the PlugIn and handled by the AutomationML Editor. If the PlugIn is a UI-Control <a href="T_Aml_Editor_Plugin_Contracts_IAMLEditorView">IAMLEditorView</a>, the control is removed from the Container Window. The State of the currently open AutomationML Document is checked, and if it was modified, the User will be asked to reload it.</td></tr></table>&nbsp;
<a href="#pluginbase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aml_Editor_Plugin_Base_PluginBase_commands">commands</a></td><td>
The PlugIn commands which are shown in the PlugIn Menu.</td></tr></table>&nbsp;
<a href="#pluginbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base Namespace</a><br />