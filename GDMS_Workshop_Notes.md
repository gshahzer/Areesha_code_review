Workshop 3 – CMDB Foundation, Discovery & CMDB/CSDM Health

1. Workshop Overview

The workshop focused on assessing the current CMDB foundation, Discovery coverage, CSDM maturity, CI lifecycle management, and Service Mapping readiness. The discussion identified existing configuration gaps, data quality issues, integration challenges, and opportunities for improvement.

2. Recap of Previous Workshop

- Licensing and compliance must be considered when implementing ServiceNow capabilities.
- Analytics and AI could support automated ticket routing and other non-user-facing activities.
- Service Mapping is a higher priority than firewall auditing.
- Virtual Agent success should be measured through adoption, interactions, unique users, successful request resolution, and user sentiment.
- Mylima to provide common service requests and previous Virtual Agent conversation themes.
- Steven uploaded the tag governance spreadsheet containing existing and proposed tags.
- A discussion with the Knowledge Management team is required to understand knowledge availability for Virtual Agent and Employee Center.

3. CMDB Data Quality and IRE

- Unclassified CI records primarily originate from Tenable and require matching against existing CIs.
- Duplicate CIs are mainly created through manual imports that bypass IRE rules.
- Both customized and out-of-the-box IRE rules are currently in use.
- Existing identification rules and unique attributes should be reviewed to prevent duplicate creation.
- Deduplication is currently performed through the manual wizard. Reusable deduplication templates would help streamline remediation.
- No specific prioritization exists for duplicate CIs based on criticality.
- No baseline infrastructure inventory is available to validate Discovery completeness and accuracy.

Tag Governance

- Azure tags are synchronized into ServiceNow, but changes made in ServiceNow are not synchronized back to Azure.
- Approximately 200 CIs were identified with mismatched tags.
- Tag governance and consistent synchronization between Azure and ServiceNow are required.
- Standardized tags will also support tag-based Service Mapping.
- The tag governance spreadsheet has been uploaded to the engagement folder.

4. Discovery Coverage and Optimization

Current Discovery Configuration

- Discovery runs nightly across on-premises and cloud infrastructure.
- Approximately seven Azure subscriptions are covered.
- Azure subscriptions contain mixed Development, Test, and Production workloads, making subscription-based environment classification unreliable.
- Discovery schedules are currently organized primarily by location.
- Some subnets are missing, and infrastructure teams have raised concerns about multiple credential attempts against their devices.

Proposed Discovery Redesign

The team proposed restructuring Discovery schedules based on:

- Location.
- VLAN and subnet.
- Device or network category.
- Responsible infrastructure team.
- Discovery schedule-specific credentials.

A complete network inventory is unavailable from the network team. Existing VLAN information was obtained from the Zscaler team, resulting in gaps such as printer networks.

Quarterly scans of approximately 17 million IP addresses are performed in the POC environment to identify missing networks. This process is cumbersome and time-consuming.

5. Infrastructure Discovery Gaps

Aruba Switches and Wireless Access Points

- Aruba uses custom MIBs that are not fully supported by out-of-the-box Discovery patterns.
- A custom pattern was developed, but the network team raised concerns regarding switch-stack representation and IP address accuracy.
- ServiceNow represents individual switches as separate CIs because they have unique serial numbers and warranties, whereas the network team prefers a single CI per stack.
- Aruba Central REST integration was explored, but authentication changes caused integration failures.
- Wireless access point Discovery coverage requires validation due to credential limitations.
- Aruba Central is being considered as an alternative source for switch and wireless access point inventory.

Rubrik, ESX and UCS

- Rubrik Discovery is pending additional ServiceNow licensing.
- The Rubrik Service Graph Connector will be used once licensing is available.
- Approximately two to three ESX hosts and a UCS chassis remain in the environment despite previously being reported as decommissioned.
- Remaining infrastructure and Discovery requirements need to be validated.

6. MID Servers and Credential Management

- Existing MID Servers are functioning satisfactorily across environments.
- Additional Production MID Servers may be required for segmented Limited Access Areas (LAAs).
- The team is evaluating dedicated MID Servers within larger LAAs versus centrally hosted MID Servers dedicated to those networks.
- Credentials are managed through ServiceNow Credentials and Aliases.
- No external credential vault is integrated.
- Credential assignment and affinity should be reviewed during Discovery redesign.

Classified Environment Discovery

The team discussed discovering infrastructure within classified environments without internet connectivity.

An offline Discovery data collection and transfer approach was discussed but has not been validated.

Key considerations:

- Classified IP addresses must not be transferred into the unclassified ServiceNow instance.
- Device names and other attributes may be restricted depending on the program.
- Data sanitization and approved transfer mechanisms are required.
- A follow-up meeting with the LAA team is planned to determine permitted data attributes.
- ServiceNow guidance is required to establish a supported and secure approach.

7. CSDM Implementation and Maturity

Component| UAT| Production
Business Applications| Implemented| Implemented
Business Capabilities| Implemented| Implemented
Business Services| Built| Requires restructuring
Technical Services| Built| Pending
Service Offerings| Built| Pending
Application Services/Instances| Built| Pending
Relationships| Pending| Pending

- The CSDM structure is largely implemented in UAT, except for relationships.
- Production currently has Business Applications and Business Capabilities aligned with the target model.
- Existing Business Services need to be restructured according to CSDM.
- Previously developed data-loading scripts stopped working due to format changes between ServiceNow releases, including Yokohama and Australia.
- Scripts require updates before completing the Production implementation.

8. Cloud Discovery and Service Graph Connectors

Existing Integrations

Integration| Status
Azure Service Graph Connector| In use
SCCM Service Graph Connector| In use
Rubrik Service Graph Connector| Planned
Kubernetes KVA Agent| In use
Service Mapping Plus| Installed in POC

Most plugins in DEV are up to date, with minor updates identified for CI Class Models, Extended Models, Service Mapping, and Integration Commons.

Identified Gaps

- Neither Cloud Discovery nor Azure Service Graph Connector independently provides complete coverage.
- Additional visibility is required for cloud databases and cloud web servers.
- Kubernetes Discovery through the KVA agent does not populate complete dependency relationships.
- Dependency View displays partial relationship chains, requiring users to navigate multiple components.
- Cloud and Kubernetes relationships need to be reviewed to support end-to-end Service Mapping.

9. CI Lifecycle Management and ITAM

Lifecycle Management

- The organization uses out-of-the-box CSDM lifecycle stages and statuses.
- Approximately 17 custom lifecycle mappings/configurations were created to translate legacy status fields.
- Legacy fields include Install Status, Hardware Status, Hardware Substatus, and Operational Status.
- Bidirectional synchronization causes conflicting lifecycle updates.
- For example, an RMA-related update can incorrectly change an End-of-Life device back to Operational/In Use.
- ServiceNow recommended moving toward one-way synchronization.
- Existing mappings and authoritative data sources need to be reviewed.

Cloud server decommissioning information is received through Azure integrations, while on-premises servers are manually updated to End of Life/Retired.

ITAM, HAM and SAM

- HAM Foundation is licensed and used for physical asset management.
- HAM Pro is not implemented.
- SAM Pro is licensed and currently in the early stages of implementation.
- SAM rollout is expected to continue throughout the following year.
- Dedicated lifecycle management catalog items are not currently used.
- Lifecycle updates are primarily driven through integrations.

10. Palo Alto Firewall Auditing and Certificate Management

- Palo Alto firewall auditing has not yet been implemented.
- The relevant plugin has been installed, but configuration is pending.
- A limited POC is proposed using the UAT/POC environment and a single Palo Alto firewall.
- The objective is to demonstrate ServiceNow capabilities and establish confidence with the firewall team before broader implementation.
- Certificate management POC requirements will be discussed separately.
- Service Mapping remains the higher priority.

11. Service Mapping – IFS Application

IFS has been identified as the initial application for Service Mapping.

Application Overview

- Used for procurement and manufacturing operations.
- Hybrid infrastructure spanning on-premises and Azure.
- Approximately five or more versions behind the current release.
- Multiple Development and Test environments and two Production environments.
- The older application stack remains on-premises, while another stack has migrated to Azure.
- Includes thick-client desktop functionality and a web-based component called IFS Lite.
- Some components are hosted within segmented enclaves.

Dependencies

John Williamson is the identified application stakeholder.

The following information is required:

- Application architecture documentation.
- Details of both application stacks.
- Infrastructure components and dependencies.
- Application entry points and connectivity.
- Environment and hosting details.

The same workshop audience can participate in further Service Mapping discussions.

12. Action Items and Next Steps

#| Action Item| Owner / Dependency
1| Review IRE rules and duplicate CI prevention| CMDB team
2| Evaluate deduplication templates| CMDB team
3| Review tag governance and Azure synchronization| CMDB / Azure team
4| Redesign Discovery schedules and credential assignments| Discovery team
5| Obtain network topology, VLAN and subnet inventory| Network team
6| Investigate Aruba Central authentication and Discovery gaps| Discovery / Network team
7| Obtain Rubrik licensing and configure the connector| Licensing / Discovery team
8| Validate remaining ESX hosts and UCS chassis| Infrastructure team
9| Evaluate MID Server requirements for LAAs| Discovery / Security team
10| Investigate secure classified environment Discovery| ServiceNow / Security team
11| Update CSDM scripts and complete relationships| CSDM team
12| Investigate cloud and Kubernetes relationship gaps| Discovery team
13| Resolve lifecycle synchronization issues| CMDB / Integration team
14| Conduct a limited Palo Alto firewall auditing POC, subject to approval| Firewall / Technical team
15| Obtain IFS architecture documentation| John Williamson
16| Review certificate management POC requirements| Technical team

13. Workshop Conclusion

The workshop identified the following primary workstreams:

- CMDB data quality and governance.
- Discovery coverage and configuration optimization.
- CSDM implementation and Service Mapping.
- CI lifecycle management and synchronization.
- Firewall auditing, certificate management, and classified environment Discovery.

The organization has an established ServiceNow foundation. The primary focus is to optimize existing configurations, improve data quality and Discovery coverage, complete CSDM relationships, and establish effective Service Mapping.

The information gathered will support technical design, implementation planning, and story creation.
