
//
Number	Opened	Short description	Caller	Priority	State	Category	Assignment group	Assigned to	Updated	Updated by		
INC0010008	2026-11-26 12:13:56	Denied access to Slack	Tiffany Knust	2 - High	New	Inquiry / Help	(empty)	(empty)	2026-11-26 12:16:19	admin
INC0010007	2026-11-26 12:08:28	Issue with networking	Wes Fontanella	1 - Critical	New	Network	(empty)	(empty)	2026-11-26 12:10:22	admin
INC0010006	2026-11-26 12:05:47	Issue with shared folder access	Angelique Schermerhorn	3 - Moderate	Resolved	Inquiry / Help	(empty)	(empty)	2026-11-26 12:22:20	admin
INC0010005	2026-11-26 12:03:29	Issue with MFA	Andrew Jackson	3 - Moderate	New	Inquiry / Help	(empty)	(empty)	2026-11-26 12:05:43	admin
INC0010001	2026-11-26 11:35:05	User unable to connect to VPN	Alyssa Biasotti	4 - Low	In Progress	Network	(empty)	(empty)	2026-11-26 11:59:33	admin
//

The ticket lifecycle for INC0010006: I investigated why the caller didn't have access to the shared folder. The priority calculated to 3 because they are a part of the sales department. The incident ticket was changed to show that it's resolved.

Number is the Assigned Number for the Incident, so you can filter through numbers or type in the number for the incident you’re trying to find.
Short Description is mandatory. You can use the suggestions option to click through common issues/requests.  Description would give more in depth details to the incident.
Caller is for mandatory and this who made the incident. There is contact information available on the user.
State is the progress for the incident. There is New, In progress, On Hold,  Resolved, Cancelled, and Closed.
Impact measures the effect of an incident. Urgency measures how long the incident can be resolved until it greatly impacts the business.
Priority is calculated through ServiceNow’s default data lookup rules. You can alter or disable this before creating your own logic.
​
Note: When you initially create and save an incident, the Work notes field is not mandatory. If you change the priority of the incident by selecting different Impact or Urgency values on a incident form that was saved, the Work notes field becomes mandatory.
Assignment group and assigned to is the section where you can delegate who is responsible in working on the incident.
