### Content Index

* [Definitions and Acronyms](#Definitions-and-Acronyms)
* [Change Log](#Change-Log)
* [Abstract](#Abstract)
* [Goal-Objectives](#Goal-Objectives)
    * [StakeHolders](#StakeHolders)
* [Assumptions](#Assumptions)
* [Limitations & Unknowns](#Limitations--Unknowns)
* Out of Scope
* [Proposal](#Proposal)
    * [Architecture](#Architecture)
        * Phase 1: description
        * Phase 2: nex steps
        * Architecture Diagram description
        * [Architecture Diagram](#Architecture-Diagram)
        * External components
        * Owned components
        * End-to-End flow:Sequence Diagram
    * Data Structures
* Costs

### Definitions and Acronyms
Note: many of these terms require knowledge on AWS Services and Products, for more information refer to https://aws.amazon.com/

* AWS: Amazon Web Services
* API: application program interface
* DTO: Data transfer object
* ETA: estimated time of arrival(used to describe how long something might take until it's done)
* Lambda: Aws solution to runcode in a serverless fashion(no servers required).
* SQS: Simple Queue Service (from AWS)
* SNS: Simple notification service(from AWS)
* Dynamo DB: A No-SQL database product from AWS
* Dynamo DB Streams: it's a notification mechanism that allows to send a DynamoDB item to any listening service in AWS, triggered when Dynamo DB detects changes on such item.
* US EPA: United States Environmental Protection Agency
* MIT License: Permissive License by Massachusetts Institute of Technology used in open-source software.

### Change Log
### Abstract
This project aims to use public data of Bloomberg web page, and use this data to send notifications to a given user in a near-realtime fashion. The system will be Cloud based and notifications may be published to the public while providing corresponding attribution(s) to the data source(s).

### Goal-Objectives
Provide a suitable system architecture which would freely provide near-realtime notifications regarding exchange rate from PEN to Dollars. This will allow users to get notified each time window of 1 hour what is the actual exchange rate. This high level design does not inted to dive into the specifics of implementation of the presented components.

Additionally, this project targets the open-source software development community, to share the code of this project, as long as guidance/practices/methodologies used in its development.

#### Stakeholders
* Project owner: Jose Suarez
* Users: anyone interested in using or actively using this system with the intention of receiving air quality notifications in a supported area(Mexico).
* Open-source community: anyone insterested in using this software for learning purposes or those allowed by MIT License.

### Assumptions
* This is a high level design, is not ment to hold specifics of implementation of the presented components on this system.
* Data retrieval frequency is by default every 60 minutes, it is subject to change.
* Notifications sent(ex. in the form of a Tweet) will be validated, won't send the same notification twice(only if there are changes).
* Data communication between components will be by using DTOs. Future integrations may use DTO data structure to integrate.
* For Rate limits at the "publisher" only Twitter's limits will be considered seeTwitters Limits. As of 25/01/2021, the Tweet limit is 300 per 3 hour.
* As per previously mentioned WAQI's terms, all messages/notifications that fail, will be discarded.
* Next steps(Phase 2) section attempts to reflect feedback, is not to be considered final, it may be updated continuously.

### Limitations & Unknowns
* Twitter needs to approve a development account.

### Proposal
#### Architecture
##### Architecture Diagram
![](https://user-images.githubusercontent.com/20952761/151105593-cb269022-48a2-4d96-a45f-e1d846ba0007.jpg)
