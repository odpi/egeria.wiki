# Egeria Meeting 1st-2nd October 2019

### Preliminary Attendees
* Ferd Scheepers
* Christopher Grote
* Mandy Chessell 
* David Radley 
* Nigel Jones 
* Graham Wallis
* William Bittles
* Maryna Strelchuk 
* Mike Nicpan
* Guy Ackermans
* Dimitrios Maimaris
* Cong Chen
* Moya Brannan 
* Chris Replogle
* Bogdan-Mihail Sava
* Ruxandra-Gabriela Rosu

### Agenda
## 1st October 2019, 9:00 - 17:00
### Day 1: Architecture & Use Case Discussion
#### Morning Session 9:00 - 12:00
* Review changes to Asset zones and recent Asset management content
* Lineage Group: Update of ING lineage use case & end-to-end workflow
  * Data Engine Proxy update and Data Engine OMAS 
  * Asset Lineage & Open Lineage Services 
    * Design patterns of connectors for Open Lineage Services
  * Egeria Graph Repository 
    * Integration with Cassandra and ElasticSearch
  * Asset Search & Lineage UI 

#### Afternoon Session 13:00 - 17:00
* Updates on Egeria integration or use case from each company
  * SAS
  * IBM
  * ING
* Review of governance and security flows
  * Closer look at the “magic algorithm” sitting at the connector for security officer
* Multi-tenant & UI architecture discussion
  * Discuss customised static resource per tenant
  * Discuss user stores and how this would work per tenant  
  * Designing views and web components
  * Using url for location
  * Authorization approach: token vs session 
  * Authorization for users based on profile
  * Plugin mechanism for views and components

## 2nd October 2019
### Day 2:  Components Update, Operation & Security 9:00 - 17:00
#### Morning Session 9:00 - 12:00
* Review new process for updating open metadata types
* Review the schema attribute/type changes 
* Education how the platform services work 
#### Afternoon Session 13:00 - 17:00
* DevOps OMAS Update
* Conformance Tests Suite: what and how
* Process of dependency management and security checks
  * our policy for updating dependencies
  * use of tools like dependabot
  * reviewing security scan results
  * adding additional checks into the mandatory build
* Release 1.1 - when should we cut this
* End Session: how can we make a better Egeria Community