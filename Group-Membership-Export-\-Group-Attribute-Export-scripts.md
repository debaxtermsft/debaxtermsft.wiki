Hello Everyone,

I am sure most Admins/Engineers have wanted to be able to restore a deleted azure/office security group.

I have written some powershell scripts using Microsoft.Graph which will export the group memberships (very useful for Assigned Security Groups, or even Unified if deleted and hard-deleted or after 30 days.) and the group attributes.  Very useful to get a groups mailnickname, proxyaddresses, security enabled, isassignable (to aad role).

Having the group object id before a group is deleted allows the admin to be able to view the identity unknowns listed under the RBAC Assignments – Subscription, Resource Groups, etc

Customer CAN export the group members how (1 at a time using the UI) however it can take a very long time if they have a lot of groups.
These scripts allow exporting all subscriptions from any tenant they are connect/linked to.

A CLI version if the user likes command line scripts
[debaxtermsft/AzureGroupExport-MGGraph_CLI.ps1 at main · debaxtermsft/debaxtermsft (github.com)](https://github.com/debaxtermsft/debaxtermsft/blob/main/AzureGroupExport-MGGraph_CLI.ps1)
(the biggest difference is not being able to selecting a group)
-mainmenu options "Group Members","Groups Attributes"
-Grouptypefilter options "All","Assigned","Dynamic"
-SecurityofOffice options "All","Azure","Office"

#group member examples
#  .\AzureGroupExport-MGGraph_CLI.ps1 -mainmenu 'Group Members' -GroupTypeFilter All -SecurityorOfficeGroup All -Outputdirectory "c:\temp\"
#  .\AzureGroupExport-MGGraph_CLI.ps1 -mainmenu 'Group Members' -GroupTypeFilter Assigned -SecurityorOfficeGroup Azure -Outputdirectory "c:\temp\"
# Group Members examples
#  .\AzureGroupExport-MGGraph_CLI.ps1 -mainmenu 'Group Attributes' -GroupTypeFilter All -SecurityorOfficeGroup All -Outputdirectory "c:\temp\"
# .\AzureGroupExport-MGGraph_CLI.ps1 -mainmenu 'Group Attributes' -GroupTypeFilter Dynamic -SecurityorOfficeGroup Office -Outputdirectory "c:\temp\"

The UI Groupmember GroupAttribute export script
[debaxtermsft/AzureGroupExport-MGGraph_UI.ps1 at main · debaxtermsft/debaxtermsft (github.com)](https://github.com/debaxtermsft/debaxtermsft/blob/main/AzureGroupExport-MGGraph_UI.ps1)

 
Selecting the Group Members will bring up the next window asking if they want All, Assigned or Dynamic Groups
All exports all groups\group members
Assigned and Dynamic 


Assigned will bring up a selection window if a customer only wants the Assigned Groups Exported.
All – Assigned Groups will be exported
Azure Security (only Azure Security groups will be exported)
Office Security (only Office Security groups will be exported)
Selected Azure Security (the admin can pick which Azure security group(s) to export) useful if they have a very important Azure Security group they must have a backup to keep.
Selected Office Security (the admin can pick which Azure security group(s) to export) useful if they have a very important Office Security group they must have a backup to keep.
Selected Office (non-security) Although this can be restored, this could be useful if a customer hard-deletes an Office Security Group and realizes it was the wrong one.

 

Once complete the user can then pick where to save the file and name it.
 

If Dynamic is selected the 
All – will export all dynamic security groups
Azure – will export all Azure Dynamic Security Groups
Office – will export all Office Dynamic Security Groups
Selected Azure will export selected all Azure Dynamic Security Group(s)
Selected Office will export selected all Office Dynamic Security Group(s), again this can be restored but just in case (same as above)
 


Group Membership export example
Using the group member bulk import, copy and paste the memberid below line 2 after downloading the template from the UI.
Using the Sort function in Excel for the group needed and copying the memberobjectid

 
Group Attribute export example
 

Selecting Group Attributes will bring up the window to specify what you want exported, like above All, Assigned, Dynamic

 

This will export either All, (all Assigned) or (all Dynamic) group attributes then prompt for a directory \ filename. 
The filename is automatically filled out based on selection made with a date/time stamp to avoid overwriting older exports that may be needed for comparison.

ex: group AAA-SecurityTest – Object ID: dfc34a9d-77c3-4888-81e9-c0d46e1c4d89
Customer accidentally deletes this security group and has the exports.

Subscription RBAC Contributor
 
Running the script to for Assigned \ Selected Azure Security Groups and picking the group “accidentally deleted”
 

The file name is automatically created based on the selections made
 

Saving the attributes:

The 2 exports now have the group members and the group attributes to recreate this security group and the group members which can be used in the portal bulk upload using their object IDs “memberID” in the export

 

Using the group member bulk import, copy and paste the memberid below line 2 after downloading the template from the UI.

Sorting on the group name you can see the attributes to recreate this group

As seen above, if this was an Office Security Group(grouptype Dynamic and Unified), the customer may not remember the mailnickname, or the dynamicmembershiprule, if it was isassignable (aad role) or not and if it had more than 1 proxy address.

Deleting the security group in the portal SHOULD give the admin a heads up they are about to delete a security group with members
 
The Subscription now shows a Role with Identity not found:  
group AAA-SecurityTest – Object ID: dfc34a9d-77c3-4888-81e9-c0d46e1c4d89
This can be found by running the below powershell cmdlet but they will need to check EVERY subscription changing the azcontext for each subscription the group “might” have been assigned
Set-azcontext -subscription “subid”
get-azroleassignment  | Where-Object {$_.objectid -eq “dfc34a9d-77c3-4888-81e9-c0d46e1c4d89”}

However if the RBAC Export script is used it is possible to pull up all of the identity unknowns and quickly find the assignment lost
[debaxtermsft/UI Export RBAC V7.ps1 at main · debaxtermsft/debaxtermsft (github.com)](https://github.com/debaxtermsft/debaxtermsft/blob/main/UI%20Export%20RBAC%20V7.ps1)

NOTE: If PIM is in use, this script ONLY exports the Active Assignments but will get identity unknowns, PIM CMDLet does not get identity Unknowns

Pick the subscription (they will need to be an Owner or User Access Admin) and pick the tenant(s) they want to get RBAC Assignments
Pick the subscription(s) to scan
Select the destination directory
 

Then preventative backup for All RBAC assignments (active), All Users, All Groups, All Service Principals, OR if like this example they have a deleted group they need to find the RBAC assignments for Identity Unknown

 

Opening the CSV in Excel they can then (if that group had multiple assignments) filter on the ObjectID and be able to reassign the RBAC assignments.
group AAA-SecurityTest – Object ID: dfc34a9d-77c3-4888-81e9-c0d46e1c4d89

And finally, if you wanted to be able to get the AAD Role assignments, please use the AAD Role backup script

[Azure AAD Role exporter script](https://github.com/debaxtermsft/debaxtermsft/blob/main/UI%20Export%20AAD%20Roles%20v3.ps1)

Which like the RBAC exporter, they can filter on the objectid and quickly find the AAD Role assignments

There is also a PIM RBAC and PIM AAD Role exporter if your company is using PIM but these need to be run before the deletion. 
PROACTIVE BACKUPS.  But the above command and rbac export utility will get active roles that are unknowns.

All can be found here in this repository:
https://github.com/debaxtermsft/debaxtermsft 

The group membership\group attribute exporter is using Microsoft.graph.
The RBAC\AAD\PIM exporters are still using either Az or AzureADPreview (for now while the Microsoft.graph versions are being written)

There are both UI and CLI versions of each of these scripts (if you want to setup a schedule job or even make these into a runbook or function app) as assigned groups change (possibly daily or hourly)


Derrick Baxter.
