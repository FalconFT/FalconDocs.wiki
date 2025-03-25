## How to check parameters applied to a report or a pack

Parameters report bar is created at runtime from the table '[Falcon].[analysis].[AnalysisCustomBarsParametersDefinition]'. This table contains the parameter definition from each report (filter by TreeItemId).

Sometimes, if the report is a pack (a group of reports) the table may contain no rows associated to the TreeItemId. In this case, all parameters from all the reports of the group will be used.

![image](https://github.com/user-attachments/assets/732a9b3f-6dfb-4010-ac85-276e47884cb3)

The method that build the parameter bar is located in:

Project
`Falcon.Client.Analysis`

Namespace
`Falcon.Client.Analysis.Core.Modules`

Class
`AnalysisViewerBaseUserControl`

Method
`public async Task LoadTreeItemParametersControl(Model.DTO.Analysis.TreeItemDTO currentTreeItem)`


