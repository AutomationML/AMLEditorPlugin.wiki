# AutomationML Editor Plugin Development
AutomationML Editor 


## Namespaces
&nbsp;<table><tr><th>Namespace</th><th>Description</th></tr><tr><td><a href="N_Aml_Editor_Plugin_Base">Aml.Editor.Plugin.Base</a></td><td></td></tr><tr><td><a href="N_Aml_Editor_Plugin_Contracts">Aml.Editor.Plugin.Contracts</a></td><td>
The Aml.Editor.Plugin.Contracts Namespace contains Classes and Interfaces for AutomationML Editor PlugIn Developers. The Interface Classes should be used as MEF Contracts, that matches Import and Export components, defined by Import and Export Attributes, at runtime. An AutomationML Editor PlugIn will export the components, implementing the Interfaces in the Contract DLL and the AutomationML Editor imports those components. The Contracts DLL is managed on <a href="https://www.nuget.org/packages/Aml.Editor.Plugin.Contract/">nuget.</a></td></tr><tr><td><a href="N_Aml_Editor_Plugin_Contracts_Commanding">Aml.Editor.Plugin.Contracts.Commanding</a></td><td>
The Aml.Editor.Plugin.Commanding name space contains a specific PlugIn Interface class to enable a PlugIn to call a specific command of the AMLEditor using a callback function. Each command has an assigned command argument class, which should be used with the command.</td></tr></table>&nbsp;
