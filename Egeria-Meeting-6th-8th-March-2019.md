# Egeria Meeting 5th - 7th March 2019

## 5th March 2019
8:45h - 17:30h

### Attendees
* Mandy Chessell 
* David Radley 
* Nigel Jones 
* Ferd Scheepers
* Maryna Strelchuk 
* Mike Nicpan 
* Bogdan-Mihail Sava
* Jing Zhou
* Ruxandra-Gabriela Rosu
* Guy Ackermans
* Daniela Otelea
* Raluca Popa
* to be completed 

### Agenda

* Asset Lineage - Current state. Further plan and user story details. (Guy, Jing, Maryna).
* Zoning of assets.
* Control of replication across the cohort.
* Initial Load mechanism/OMAS (11-12 or Thursday) (All).
* Searches – How do we improve search performance. Elastic search: seeding and scoping ? (Bogdan, All)
* Staying/Getting back in sync with Open Metadata(All).
    * When one of the components are not available, but other are publishing or calling information, how do we get in sync?  
 
* IV OMAS (Ruxandra,All)
creating views takes to many calls. Way to improve this…
    * BI Tools – what events and how much context they look for
        * Power BI – delta changes
        * Cognos – wants it all ?
        * Which way we go?
 
* UI + Asset consumer integration + OCF overview (Bogdan,Mandy, All)
* OMAG platform security/secure APIs
* OMASes + Use Cases
    * Data Engine OMAS - define user stories in advance to have better pictures (Raluca, All)
    * GE OMAS (software server discussion?) and secsync (Current state Tuesday + Thursday) (Daniela, All)
        * Put information about server in the connector – how?
 
* Subject Area OMAS Demo (David, All)
* Egeria repository (Graham, All) demo, what we want to achieve and estimation on how much time + effort to reach alpha version
* Apache Atlas Discussion
* IGC to IGC testing
 
## 6th March 2019
Day 2: 6th of March
### Architecture Day Agenda:
 
* Spine Objects and Subject Area and classification resolvent.
* Masking
    * Think about the way to let BI Tool know that the data might be masked. Can we do it through the call to OMAS?
* Tag all schemas?
    * Security officer OMAS (security team to look at how security) to do the tagging on schemas--- configure how schemas are managed from policies perspective -----after GE OMAS gets notification --- configure Ranger?
 

## 7th March 2019
9h - 17h
### Agenda
Day3: 7th of March
* GE OMAS + sec sync - continuation
* Use case: How do we determine that Term in different IGCs that have been imported through the import from master IGC are the same? (Maryna)
* How do we enable repositories to decide what to share?
* VDC going in production: Phases (Maryna)
* How do we approach zone within Egeria?
* If we able to get results: OWASP dependency scan + fortify scan for Egeria (Maryna, Cong)