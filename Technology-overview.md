## Key FSA Incident Management systems

The following systems support the core work of the Incidents and Resilience unit.

### HorizonScan
Supplied by [Fera](https://horizon-scan.fera.co.uk/), [HorizonScan](https://horizon-scan.fera.co.uk/) takes data from a range of open sources from around the world, including RASFF, and produces a daily email digest of potential risks. It has the broadest range of inputs, but the quality of the data can be varied.

### Zendesk
[Zendesk](https://www.zendesk.co.uk/) is a simple system for tracking, prioritizing, and working through customer support tickets. At FSA, a cloud-hosted instance is used to record and triage incoming signals for investigation and, where needed, to initiate a handoff for incident handling.

Incoming HorizonScan email is turned into Zendesk tickets. The HorizonScan email is also used to manually create a spreadsheet, which forms the basis of a daily meeting to triage issues into red/amber/green priority. Priorities and assignment of issues are then updated in Zendesk so that investigation can be carried out. Where an issue is identified that requires an incident response, this is transferred to Memex.

### Memex
This is currently the core incident recording and management system. The Memex system is based on the [SAS](sas.com) product and is currently run on Azure infrastructure with VPN access by SAS staff using an FSA laptop for maintenance. There is broad agreement that the system is no longer fit for purpose and therefore a key part of this discovery is to assess the current functionality, key strengths and limitations in supporting the Incidents service, and identify options for better meeting service needs.

## Input feeds

The key organisations and systems providing input to the Incidents and Resilience Service are shown on the [data flow](Data-flow) page.

### RASFF
The [RASFF](https://ec.europa.eu/food/safety/rasff_en) service provides EU-wide information on food and feed risk, with elevated access granted to competent authorities. This service is a key area of risk for the Incidents service. Post EU exit only limited access will be available which is expected to significantly reduce operating capability.

### Web form reports
A [web form](https://www.food.gov.uk/contactbusinessesreport-safety-concern/report-a-food-safety-incident) provides a publicly-accessible route for reporting food problems . 

A key limitations of this form for notification are that it is a single channel for all users (e.g. members of the public, small businesses, large businesses). Different user groups may have differing needs and volume/frequency of reports (e.g. a small vs. a large business).

In terms of response time to a notification, the web form is routed to the English team, who are then required to recognise which country the notification relates to (e.g. Wales or Northern Ireland) and pass this on. Whilst in the majority of cases this process works, it places additional burden on the English team and occasionally, when the relevant country is not readily apparent, introduces delays in routing the notification to the right team. This has led to workarounds in practice (e.g. using Word templates downloaded from Smarter Comms and sent over email) to streamline the process. 

## Dissemination

The key information dissemination routes for the agency are detailed on the [data flow](Data-flow) page.

### Smarter Communications

The [Smarter Communications](https://fsa.riams.org/marketing) system operated by [RIAMS](https://www.riams.org/) provides dissemination of agency-wide messaging, including information about ongoing incidents. This ensures that the right stakeholders are kept informed in a timely way and at an appropriate level.

### Food Alerts API

The [Food ALerts API](https://data.food.gov.uk/food-alerts/ui/reference) provides a machine-readable interface for applications to access information about current and recent Food Alerts.

### Other countries

Where alerts need to be disseminated to other countries (both EU and third countries) [AAC](https://ec.europa.eu/food/safety/food-fraud/aas_en), [RASFF](https://ec.europa.eu/food/safety/rasff_en) and [INFOSAN](https://www.who.int/activities/responding-to-food-safety-emergencies-infosan) are used to deliver information.

### Direct communication

A key area of direct communication is with local authorities and (for Northern Ireland) district councils. Because of the number of organisations (especially in England) and the variety of systems implementations, it isn’t currently practical to automate dissemination of information.

The relevant team will often work directly with contacts at the affected local authority or district council as, in practice, information is specific to an incident and may be more sensitive than can be disseminated on a broader platform such as Smarter Communications.

There is direct communication to other government departments, including PHE, FSS, DEFRA and APHA, and to the food and feed industry, including FBOs, BRC and trade associations.

Where an alert affects other countries (both EU and third countries) there may be direct communication with competent authorities, plus WHO and FAO.

