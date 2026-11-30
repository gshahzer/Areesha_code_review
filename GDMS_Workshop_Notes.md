### GDMS – Workshop Meeting Notes

### 1\. Business Outcomes and Ownership

* Stephen and Mahlaina are the decision-makers for ITSM.

* Stephen and Aileen are responsible for CMDB and Discovery.

* Vince owns the Incident, Problem and Change Management processes and will be involved in discussions as needed.

* Current performance metrics include ticket volume, call volume, resolution time, backlog and customer satisfaction.

* Customer satisfaction surveys currently have an approximate 12% response rate.

* The initial target is 10% ticket deflection, with an interest in achieving a higher percentage where possible.

* Baseline metrics need to be established for AI usage, ticket deflection and time spent completing catalog forms.

* Ticket deflection should not be measured solely on incident volume, as AI can also help reduce resolution time and improve self-service.

### 2\. Licensing and Existing Capabilities

* GDMS currently has ITSM Professional licensing.

* 25 Now Assist licenses are available for Service Desk agents.

* Two AI use cases have already been approved.

* AI access is restricted to read-only or notes-only activities.

* Further clarification is required on available AI licensing and specialist capabilities.

* UAT is available for testing and proof-of-concept activities.

* The internal team is also exploring ServiceNow SDK and MCP integrations using their own LLMs.

### 3\. Incident Management and Service Desk

* Incident routing is currently based on Service, Configuration Item and Program Environment.

* Predictive Intelligence is not currently being used for automatic categorization or prioritization.

* First Contact Resolution is approximately 44%. One of the reasons for this is that several tickets bypass the Service Desk and go directly to their respective support groups.

* Approximately 80% of tickets were estimated to have good-quality resolution notes.

* Resolution templates are being used, although the accuracy of the information entered remains a concern.

* An expedite process is available to track when and why tickets are expedited.

* Notifications for assigned support team members and managers are being implemented.

* There is an opportunity to consolidate the existing incident submission forms into a single form.

* Users experiencing a complete work stoppage are advised to contact the Service Desk directly.

### 4\. Employee Center and User Experience

* GDMS migrated from Service Portal to Employee Center in June.

* Following the migration, users experienced difficulty finding the appropriate catalog items and submitting the correct ticket types.

* Quick links were added based on user feedback.

* Software requests redirect users to the external App Store, while hardware requests are handled within ServiceNow.

* Users can return to ServiceNow to submit a request if the required software is unavailable.

* There is an opportunity to improve navigation, search results and accessibility of frequently used catalog items.

* Catalog items need a more consistent design and user experience.

* The customer is currently working on improving the password reset process, which accounts for approximately 300–500 users per week.

### 5\. Virtual Agent and AI

* Virtual Agent is currently enabled but has limitations in retrieving user-specific ticket information.

* Users are unable to consistently retrieve their ticket numbers or status through Virtual Agent.

* Users often return to Employee Center and manually search for their tickets.

* Additional Virtual Agent topics should be explored, particularly around ticket status and existing requests.

* Virtual Agent should ideally retrieve tickets associated with the logged-in user and allow them to select the relevant ticket.

* Potential AI use cases include ticket triage, knowledge article recommendations, resolution assistance and change risk review.

* AI-related activities must remain within the organization's approved security and compliance controls.

* Further discussion is planned during the Virtual Agent and AI readiness workshop.

### 6\. Request and Catalog Management

* A single RITM can have multiple associated catalog tasks.

* End users have limited visibility into the progress and assignment of their requests.

* Task-level assignment information is not always available on the parent record.

* Support teams sometimes need to update multiple records, creating additional manual effort.

* There is an opportunity to improve the synchronization of comments and updates between parent and child records.

* Request and RITM approval statuses can be confusing for end users.

* The existing configuration should be reviewed to improve request tracking and communication.

* A standard approach to catalog item design should be considered.

### 7\. Change and Release Management

* Releases are scheduled every other Wednesday.

* An approved Change Record is required for production releases.

* Customer sign-off and testing approvals are required before deployment.

* Routine and repeatable changes generally follow the Standard Change process.

* New implementations or significant changes may require a Normal Change.

* The internal team would like visibility into changes being implemented by other vendors to determine whether additional testing is required.

* GDMS will share its existing release management workflow and Citizen Developer process.

### 8\. Platform Upgrades and Compliance

* GDMS generally follows an annual upgrade cycle and a current-minus-one release strategy.

* The previous upgrade took approximately four to five weeks.

* Maintaining automated tests has historically required significant effort.

* Product family updates and patching frequency need further review.

* ServiceNow is subject to SOC compliance controls within the organization.

* No major compliance concerns were raised during the workshop.

* Controls are in place to prevent non-human accounts from approving changes.

* Additional governance considerations may arise as AI capabilities are expanded.

### 9\. Platform Health and Reporting

* Different teams currently maintain their own dashboards.

* A formal platform health assessment has not yet been completed.

* Reporting around incident and request backlog aging needs improvement.

* Additional reporting is required for Employee Center and Virtual Agent usage.

* The team would like to better understand platform performance, customization levels and alignment with OOTB functionality.

* Improvements should be measurable from both a technical and end-user perspective.

### 10\. Potential Quick Wins

* Add ticket status topics to Virtual Agent.

* Retrieve user-specific tickets through Virtual Agent.

* Standardize catalog item design.

* Improve Employee Center navigation.

* Introduce customer satisfaction survey reminders.

* Implement aging-ticket notifications.

* Consolidate incident submission forms.

* Improve RITM and catalog task visibility.

* Improve Employee Center and Virtual Agent reporting.

### 11\. Next Steps

| Date       | Workshop / Activity                          |
| ---------- | -------------------------------------------- |
| December 1 | Virtual Agent and AI Readiness               |
| December 2 | CMDB and Discovery                           |
| TBD        | Certificate Management POC in UAT            |
| TBD        | Firewall POC in UAT                          |
| TBD        | Additional reporting discussion, if required |

Follow-up items:

* GDMS to share the release management workflow.

* GDMS to share the Citizen Developer process and guidelines.

* Confirm available licensing and AI capabilities.

* Establish baseline metrics for ticket deflection and AI effectiveness.

* Continue reviewing existing configurations and identifying improvement opportunities.

* Review the feasibility of the identified quick wins.

* Continue the planned workshops and raise additional questions as needed.

The identified improvements are currently discussion points and will require further assessment before being finalized as implementation requirements. Figures and licensing details should also be confirmed where necessary.