## Relational Diagram
```
                         +---------------------------+
                         |        ROGUELIKES        |
                         | 1. Anti‑mainstream        |
                         | 2. Randomness as meaning  |
                         | 3. Player interpretation  |
                         | 4. High barrier to entry  |
                         | 5. Experimental community |
                         +-------------+-------------+
                                       \
                                        \
                                         \
                     +--------------------+--------------------+
                     |   ROGUELIKE + POEM |  ROGUELIKE + UA    |
                     | - Emergent meaning | - DIY structure    |
                     | - Nonlinear form   | - Anti‑institution |
                     | - Personal story   | - Fluid outcomes   |
                     +--------------------+--------------------+
                                        / \
                                       /   \
                                      /     \
                         +-------------+-------------+
                         |          POEMS            |
                         | 1. Anti‑mainstream        |
                         | 2. Ambiguity as meaning   |
                         | 3. Reader interpretation  |
                         | 4. High barrier to entry  |
                         | 5. Experimental community |
                         +-------------+-------------+
                                       \
                                        \
                                         \
                     +--------------------+--------------------+
                     |    POEM + UA       |   ALL THREE (R/P/UA)|
                     | - Meaning emerges  | - Countercultural   |
                     | - Nonlinear norms  | - Structure rigid   |
                     | - Interpretation   | - Meaning fluid     |
                     +--------------------+--------------------+
                                        / \
                                       /   \
                                      /     \
                         +-------------+-------------+
                         | UNINCORPORATED ASSOCIATIONS |
                         | 1. Anti‑institutional       |
                         | 2. Fluidity as meaning      |
                         | 3. Member interpretation    |
                         | 4. High barrier to stability|
                         | 5. Experimental community   |
                         +-------------+-------------+
                                       \
                                        \
                                         \
                     +--------------------+--------------------+
                     |      MUMPS + R     |     MUMPS + P      |
                     | - Integrated rules | - Structured form  |
                     | - Emergent usage   | - Compressed meaning|
                     +--------------------+--------------------+
                                        / \
                                       /   \
                                      /     \
                         +-----------------------------+
                         |          MUMPS PROGRAMMING  |
                         | 1. Data‑centric structure   |
                         | 2. Integrated database      |
                         | 3. Emergent system behavior |
                         | 4. High barrier to entry    |
                         | 5. Niche, mission‑critical  |
                         +-----------------------------+

```

## FAQ: Government‑Origin Technologies, Their Cost, Complexity, VistA Subsystems, and Python 2.x Equivalents

### Q: Which of these is the cheapest to install on Linux?
### Answer
* Expect is free and included in most distros  
* FORTRAN is free via gfortran  
* COBOL is free via gnucobol, though commercial compilers are expensive  
* VistA is free via FOIA plus GT.M/YottaDB, but time cost is high  

### Q: Which is the most expensive if enterprise support is required?
### Answer
* COBOL enterprise compilers such as Micro Focus and IBM are costly  
* VistA commercial support such as InterSystems IRIS or MEDITECH is expensive  
* FORTRAN commercial compilers cost money but less than COBOL  
* Expect has no meaningful enterprise cost  

### Q: Which is the easiest to install?
### Answer
* Expect installs with a single package command  
* FORTRAN installs easily with gfortran  
* COBOL installs easily with gnucobol  
* VistA requires GT.M/YottaDB and multiple subsystems  

### Q: Which is the hardest to install?
### Answer
* VistA requires a full EHR stack including a MUMPS database, RPC Broker, TaskMan, and HL7 listeners  
* COBOL legacy mainframe assumptions complicate setup  
* FORTRAN compiler installation is easy but scientific models may need libraries  
* Expect is trivial  

### Q: Which has the most complex runtime environment?
### Answer
* VistA uses globals, RPC Broker, TaskMan, HL7, and Kernel/FileMan  
* COBOL uses VSAM, EBCDIC, JCL, and SORT utilities  
* FORTRAN uses scientific libraries, MPI, and NetCDF/HDF5  
* Expect uses a Tcl interpreter and scripts  

### Q: Which requires the most specialized knowledge?
### Answer
* VistA requires MUMPS, GT.M/YottaDB, and VA Kernel/FileMan  
* COBOL requires mainframe concepts  
* FORTRAN requires numerical methods  
* Expect requires basic scripting  

### Q: What are Python 2.x equivalents for the VistA stack?
### Answer
* Python 2.x can approximate VistA’s architecture but cannot replicate MUMPS global semantics  
* Database layer equivalents include sqlite3, psycopg2, SQLAlchemy 0.8  
* RPC Broker equivalents include Flask 0.10, Twisted, xmlrpclib  
* TaskMan equivalents include Celery 3.x, APScheduler 2.x, Twisted reactor  
* HL7 listener equivalents include hl7apy 0.7, python-hl7, Twisted TCP servers  
* FileMan equivalents include Marshmallow 1.x and SQLAlchemy models  
* Security equivalents include Flask-Login and Django 1.11 auth  
* A Python 2.x “VistA-like” stack can be built from Flask 0.10, SQLAlchemy 0.8, Celery 3.x, hl7apy 0.7, and Twisted  

### Q: Why is the difficulty of installing the VistA Kernel overestimated?
### Answer
* Kernel initialization scripts are deterministic  
* Security keys are simple globals  
* Naming conventions create the illusion of complexity  

### Q: Why is the difficulty of installing FileMan overestimated?
### Answer
* FileMan appears to be a database engine  
* It is only a schema stored in globals  
* The data dictionary loads automatically  

### Q: Why is the difficulty of installing the RPC Broker overestimated?
### Answer
* The Broker is mistaken for a complex networking subsystem  
* It is a simple MUMPS TCP listener  
* It has only one main entry point  

### Q: Why is the difficulty of installing TaskMan overestimated?
### Answer
* TaskMan is perceived as a complex scheduler  
* It is a basic background job loop  
* Scheduling rules are numeric and straightforward  

### Q: Why is the difficulty of installing HL7 listeners overestimated?
### Answer
* HL7 has a reputation for complexity  
* VistA’s listeners are small TCP routines  
* Most issues originate from external systems  

### Q: Why is the difficulty of installing MailMan overestimated?
### Answer
* MailMan is confused with a full SMTP server  
* It is an internal messaging system  
* It requires no external mail configuration  

### Q: Why is the difficulty of installing Scheduling overestimated?
### Answer
* Scheduling complexity comes from VA workflow rules  
* The code itself loads cleanly  
* Installation is straightforward  

### Q: Why is the difficulty of installing Pharmacy overestimated?
### Answer
* Pharmacy complexity is in drug data and regulations  
* Installation is simply loading globals and routines  
* Technical setup is minimal  

### Q: Why is the difficulty of installing Laboratory (LR) overestimated?
### Answer
* Laboratory complexity is in instrument mapping  
* LR loads like any other package  
* Installation is simple  

### Q: Why is the difficulty of installing TIU overestimated?
### Answer
* TIU is tied to clinical workflows  
* Technically it is just globals and routines  
* It has no external dependencies  

### Q: Why is the difficulty of installing CPRS overestimated?
### Answer
* CPRS is a Windows GUI  
* Server‑side requirements are minimal  
* Only the RPC Broker listener must be running  

## Summary Table: Why VistA Difficulty Is Overestimated
Subsystem | Why Difficulty Seems High | Actual Reality
---------|----------------------------|----------------
Kernel | Unfamiliar naming | Simple initialization  
FileMan | Looks like a DB engine | Just globals  
RPC Broker | “Complex networking” | Simple TCP listener  
TaskMan | “Complex scheduler” | Basic job loop  
HL7 | HL7 reputation | Small TCP routines  
MailMan | Confused with SMTP | Internal messaging  
Scheduling | VA workflow complexity | Straightforward globals  
Pharmacy | Regulated domain | Easy install  
Lab | Instrument mapping | Simple load  
TIU | Clinical workflow | Easy globals  
CPRS | GUI complexity | Minimal server setup  


## Comparison
| Language | Ordered List of Shared Characteristics | Unordered Sublists (Details) |
|----------|----------------------------------------|-------------------------------|
| [MUMPS](https://wiki.c2.com/?MumpsLanguage) | 1. Enterprise origins and longevity | - Built for institutional computing in the 1960s<br>- Still used in health systems and transactional workloads |
|          | 2. Structured, high‑volume data processing | - Hierarchical global storage<br>- Real‑time updates<br>- Predictable data access patterns |
|          | 3. Mainframe‑class reliability | - Long‑running processes<br>- Stable runtime environments<br>- Deterministic concurrency |
|          | 4. Database‑centric operational model | - Native hierarchical database<br>- Integrated language+database design |
|          | 5. Reliability emphasis | - Deterministic behavior<br>- Predictable memory usage<br>- Long‑term maintainability |
|          | 6. Hard to replace | - Mission‑critical workloads<br>- Decades of accumulated logic |
| [COBOL](https://wiki.c2.com/?QuineProgramInCobol) | 1. Enterprise origins and longevity | - Built for business data processing<br>- Still used in finance and government |
|          | 2. Structured, high‑volume data processing | - Record‑oriented layouts<br>- Fixed‑format data<br>- Batch workflows |
|          | 3. Mainframe‑class reliability | - Stable batch systems<br>- Predictable I/O<br>- Strict concurrency |
|          | 4. Database‑centric operational model | - External bindings to IMS, VSAM, DB2 |
|          | 5. Reliability emphasis | - Deterministic pipelines<br>- Clear data structures |
|          | 6. Hard to replace | - Large legacy systems<br>- High migration cost |
| [PL/I](https://wiki.c2.com/?PliLanguage) | 1. Enterprise origins and longevity | - Built for scientific and business workloads<br>- Still used in mainframe environments |
|          | 2. Structured, high‑volume data processing | - Strong typing<br>- Structured data types<br>- Mixed scientific/business workloads |
|          | 3. Mainframe‑class reliability | - Stable runtime<br>- Predictable execution<br>- Long‑term deployment |
|          | 4. Database‑centric operational model | - External bindings to IMS, VSAM, DB2 |
|          | 5. Reliability emphasis | - Deterministic behavior<br>- Maintainable codebases |
|          | 6. Hard to replace | - Deep integration with mainframe systems |

## Downloadables

`sudo apt install -y fis-gtm`

## Compilers

| Compiler | Open‑source | MIT or GPL License | Downloadable URL | Learning / Training / Doc URL | Date Created | Most Recent Release |
|---------|-------------|---------------------|-------------------|-------------------------------|--------------|----------------------|
| GT.M | true | true | https://sourceforge.net/projects/fis-gtm/files/latest/download | https://sourceforge.net/p/fis-gtm/wiki/Home | 1995 | 2024 |
| FIS GT.M | true | true | https://sourceforge.net/projects/fis-gtm/files/latest/download | https://sourceforge.net/p/fis-gtm/wiki/Home | 1995 | 2024 |
| InterSystems Compiler | false | false | n/a | https://docs.intersystems.com | 1978 | 2024 |

## References
https://sourceforge.net/projects/fis-gtm/

https://learning.intersystems.com/

mumps gtm site:youtube.com program

https://www.ihs.gov/rpms/Downloads/RPMS_ProgrammingSAC_2009.pdf

https://www.hhs.gov/sites/default/files/ihs-ht-mod-legacy-assessment.pdf

https://github.com/sweattep/VistA-M

https://metacpan.org/release/SZECK/Db-GTM-1.27/source/GTM.pm

https://www.altexsoft.com/blog/comparing-database-management-systems-mysql-postgresql-mssql-server-mongodb-elasticsearch-and-others/

## Greystone Technology M

https://www.oit.va.gov/services/trm/ToolPage.aspx?tid=6632

https://pmc.ncbi.nlm.nih.gov/articles/PMC150357/

## Intersystems Cache

https://docs.intersystems.com/latest/csp/docbook/relnotes/index.html

## Certification Path

https://www.dice.com/jobs/q-epic+cache+ehr

https://www.intersystems.com/knowledge-hub/certification-program/

https://www.hl7.org/certification/cda.cfm

https://www.hl7.org/certification/fhir.cfm

## Historical Comparison
### Chronicles

* chronicles stores records in master files  
* master files contain items, values, contacts, and time slices  
* chronicles flow is shown through item definitions and rule driven workflows  
* chronicles is used for clinical, billing, and operational data

### EPIC
* https://www.scribd.com/document/901853935/EPIC-EHR-System-Architecture-Tutorial
* https://open.epic.com/TechnicalSpecifications
* https://www.beckershospitalreview.com/healthcare-information-technology/innovation/a-blistering-pace-cios-react-to-epics-ai-rollout-speed/
* https://acorntalks.com/blog/kb-sql-enters-the-chat/
* https://unanswered.io/guide/epic-systems-database-technology
* https://medblocks.com/blog/epic-ehr-guide
* https://smtd.substack.com/p/the-history-of-epic

### VISTA
* https://www.oit.va.gov/Services/TRM/ToolPage.aspx?tid=6450

#### Fileman
* https://docs.intersystems.com/irislatest/csp/documatic/%25CSP.Documatic.cls?LIBRARY=%25SYS&PACKAGE=%25FileMan
* https://www.va.gov/vdl/documents/Infrastructure/Fileman/fm22_2tm.pdf
* https://www.va.gov/vdl/documents/Infrastructure/Fileman/fm22_2um1.pdf

##### Mapping FHIR to Fileman

## FHIR Resource Domains -> VistA FileMan

This is necessarily approximate because FHIR is a modern interoperability model while FileMan is a persistence layer containing thousands of VistA application files.

| FHIR Resource | Typical FileMan File(s) |
|---------------|-------------------------|
| Patient | PATIENT (#2) |
| Practitioner | NEW PERSON (#200) |
| PractitionerRole | NEW PERSON (#200), PERSON CLASS (#8932.1), service-specific files |
| Organization | INSTITUTION (#4), MEDICAL CENTER DIVISION (#40.8) |
| Location | HOSPITAL LOCATION (#44), CLINIC STOP (#40.7) |
| Encounter | VISIT (#9000010), OUTPATIENT ENCOUNTER (#409.68), PTF (#45) |
| Appointment | HOSPITAL LOCATION (#44), SDEC files, appointment multiples |
| Condition | PROBLEM (#9000011), ICD DIAGNOSIS (#80) |
| AllergyIntolerance | PATIENT ALLERGIES (#120.8) |
| Observation | V LAB DATA (#63), V MEASUREMENT (#9000010.01), VITAL MEASUREMENT files |
| DiagnosticReport | LAB DATA (#63), RADIOLOGY files (#70-79 range) |
| ServiceRequest | CPRS ORDER (#100), ORDER files |
| Procedure | V PROCEDURE (#9000010.08), SURGERY files (#130 etc.) |
| Medication | DRUG (#50), NATIONAL DRUG (#50.6) |
| MedicationRequest | ORDER (#100), PHARMACY PATIENT files |
| MedicationDispense | PRESCRIPTION (#52), CMOP-related files |
| MedicationAdministration | BCMA MEDICATION LOG files |
| Immunization | IMMUNIZATION (#9999999.14), V IMMUNIZATION (#9000010.11) |
| CarePlan | CARE PLAN and CPRS order/planning structures |
| CareTeam | TEAM/POSITION-related files, CPRS assignment files |
| Coverage | INSURANCE COMPANY (#36), PATIENT INSURANCE multiples |
| Claim | Integrated Billing (IB) files |
| ExplanationOfBenefit | Integrated Billing (IB) and Accounts Receivable files |
| Device | EQUIPMENT/DEVICE inventory files |
| DocumentReference | TIU DOCUMENT (#8925) |
| Composition | TIU DOCUMENT (#8925) |
| Binary | TIU storage or external document repositories |
| RelatedPerson | PATIENT CONTACT/KIN multiples |
| Consent | CONSENT and authorization files |
| Goal | Care-planning files |
| Questionnaire | Survey/template files |
| QuestionnaireResponse | Survey response files |
| AuditEvent | AUDIT (#1.1), Kernel audit files |
| Provenance | Audit and package-specific tracking files |

---

## FHIR Infrastructure -> FileMan Concepts

| FHIR Concept | FileMan Equivalent |
|--------------|-------------------|
| Resource | FileMan record |
| Resource Type | FileMan file |
| Resource ID | IEN (Internal Entry Number) |
| Element | Field |
| Complex Element | Multiple/subfile |
| Reference | Pointer field |
| Extension | Site-defined field |
| ValueSet | File of coded entries |
| CodeSystem | File containing standard terminology |
| Bundle | Record set/export |
| Search Parameter | Cross-reference/index |
| Versioning | Audit/history mechanisms |
| REST API | RPC/Broker/HL7/FHIR gateway |

---

## RPC Gateways
### WSDL
* https://www.w3.org/wiki/WsdlValidator
* https://dev.w3.org/cvsweb/[2006/wsdlConverter/](https://dev.w3.org/cvsweb/2006/wsdlConverter/)
* https://oneuptime.com/blog/post/2026-01-25-use-listen-notify-real-time-postgresql/view
* 
## FHIR Modules -> FileMan Areas

### Foundation

```text
FHIR:
  Patient
  Practitioner
  Organization
  Location

FileMan:
  #2      PATIENT
  #200    NEW PERSON
  #4      INSTITUTION
  #44     HOSPITAL LOCATION
```

### Administration

```text
FHIR:
  Encounter
  Appointment
  Coverage

FileMan:
  VISIT
  PTF
  Scheduling files
  Insurance files
```

### Clinical

```text
FHIR:
  Condition
  Observation
  Procedure
  AllergyIntolerance
  CarePlan

FileMan:
  PROBLEM
  LAB DATA
  V PROCEDURE
  PATIENT ALLERGIES
  Care management files
```

### Diagnostics

```text
FHIR:
  DiagnosticReport
  Observation

FileMan:
  LAB DATA (#63)
  RADIOLOGY/NM files
  Pathology files
```

### Medications

```text
FHIR:
  Medication
  MedicationRequest
  MedicationDispense
  MedicationAdministration

FileMan:
  DRUG (#50)
  ORDER (#100)
  PRESCRIPTION (#52)
  BCMA files
```

### Documents

```text
FHIR:
  DocumentReference
  Composition
  Binary

FileMan:
  TIU DOCUMENT (#8925)
  TIU components
  External storage
```

### Financial

```text
FHIR:
  Coverage
  Claim
  ExplanationOfBenefit

FileMan:
  INSURANCE COMPANY (#36)
  INTEGRATED BILLING
  ACCOUNTS RECEIVABLE
```

### Workflow

```text
FHIR:
  ServiceRequest
  Task

FileMan:
  ORDER (#100)
  CPRS workflow structures
```

---

## Conceptual Mapping

```text
FHIR                           FileMan

Resource                        File
Resource Instance               Record
Element                         Field
Nested Element                  Multiple
Reference                       Pointer
CodeableConcept                 Pointer to coded file
ValueSet                        Lookup file
Bundle                          Export global
Search Parameter                Cross-reference
REST Endpoint                   RPC / Broker / FHIR Gateway
Server                          VistA Namespace
Persistence Layer               Globals
```

## YottaDB / GT.M View

Because FileMan stores records in globals:

```text
FHIR Resource
    ->
FileMan File
    ->
Global

Patient
    ->
File #2
    ->
^DPT()

DocumentReference
    ->
File #8925
    ->
^TIU(8925)

Prescription
    ->
File #52
    ->
^PSRX()
```

A useful rule of thumb is:

```text
FHIR Resource Type
        ~
Major VistA Package

FHIR Resource Instance
        ~
FileMan Record

FHIR Reference
        ~
FileMan Pointer

FHIR Server
        ~
FileMan + Globals + Application Logic
```

### Iris

* iris uses globals for persistent storage  
* iris uses objects for structured storage  
* both globals and objects store hierarchical data  
* iris logic runs through routines and class methods  
* iris is used in health, finance, and logistics

#### Plugins
* https://openexchange.intersystems.com/package/[docbook-markdown-extension](https://openexchange.intersystems.com/package/docbook-markdown-extension)
* https://openexchange.intersystems.com/package/IRIS-WHIZ---HL7v2-Browser-Extension-1
* https://github.com/intersystems/git-source-control
* https://intersystems-community.github.io/webterminal/

### Changelog
* https://www.intersystems.com/intersystems-iris20211-opensource-list-pdf
* https://www.intersystems.com/iris-2026-1-0-sbom.pdf
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GCRN_discontinued_features

### Java Integration
* https://community.intersystems.com/post/json-schema-applied-intersystems-iris

### Postgres Integration
* https://wiki.postgresql.org/wiki/Foreign_data_wrappers

### Python Integration
* https://github.com/[intersystems-ib/json2class](https://github.com/intersystems-ib/json2class)
* https://community.intersystems.com/post/learning-path-beginners
* https://openexchange.intersystems.com/package/Python-Gateway-Samples
* https://www.reddit.com/r/intersystems/comments/1w6in09/embedded_python_vs_objectscript_for_xml_parsing/
* https://www.intersystems.com/es/python-en-intersystems-iris-la-puerta-a-un-nuevo-universo-jose-tomas-salvador-sales-engineer-manager
* https://community.intersystems.com/post/python-and-iris-practice-examples
* https://datapoints.castos.com/episodes/embedded-python-s2-e1
* https://www.youtube.com/watch?v=qhNnS7rN7XE
* https://dev.to/intersystems/intersystems-embedded-python-with-pandas-part-1-19j4?ysclid=mucvgz4w2993082106
* https://deepwiki.com/intersystems/pyprod

### S-Expressions

* s expressions use nested lists  
* parentheses show structural relationships  
* s expressions can be treated as plain data  
* s expressions can be evaluated as code  
* s expressions are used in symbolic and functional systems

### GTM

* gtm uses globals as storage  
* gtm uses routines for logic  
* gtm adds triggers, processes, and modern tooling  
* gtm is used in health and finance

### Chronicles VS S-Expressions

* chronicles uses master files with defined structure  
* s expressions use nested lists with structural relationships  
* chronicles separates data and logic  
* s expressions can serve as data or code  
* chronicles flow is determined by rules  
* s expression flow depends on evaluation  
* chronicles is used for clinical and operational data  
* s expressions are used for symbolic and functional logic

### IRIS VS Chronicles

* iris uses globals and objects for hierarchical storage  
* chronicles uses master files with defined schema  
* iris uses routines and class methods for logic  
* chronicles uses workflows and rule engines  
* iris is a database and application engine  
* chronicles is a domain specific data model

### IRIS VS S-Expressions

* iris stores hierarchical data  
* s expressions represent hierarchical lists  
* iris separates data and logic  
* s expressions unify data and logic when evaluated  
* iris flow is determined by routines or rules  
* s expression flow is determined by evaluation  
* iris is used for enterprise applications  
* s expressions are used for symbolic computation

### GTM VS Chronicles

* gtm uses globals without defined schema  
* chronicles uses master files with defined schema  
* gtm flow depends on routine execution  
* chronicles flow depends on rule engines  
* gtm is a language and storage system  
* chronicles is a structured domain model

## GTM VS Iris

* gtm uses globals without defined structure  
* iris uses globals and objects with defined structure  
* gtm mixes code and data  
* iris separates code and data through classes  
* gtm flow depends on routines  
* iris flow is defined through routines and rules  
* gtm is used for data logic  
* iris is used for full applications

### GTM VS S-Expressions

* gtm uses globals without schema  
* s expressions use nested lists with structural relationships  
* gtm flow depends on routines  
* s expression flow depends on evaluation  
* gtm runs server logic  
* s expressions run symbolic or functional logic

### SUMMARY

* chronicles structures meaning through master files and workflows  
* iris structures meaning through hierarchical storage and routines  
* s expressions structure meaning through nested lists  
* gtm stores data in globals without predefined structure and relies on routine driven flow  
* chronicles and iris are the most structured  
* s expressions are simple and uniform  
* gtm is the most opaque because its data layout is not externally defined

## Architecture
* https://www.intersystems.com/news/intersystems-iris-data-platform-adopted-by-epic-for-its-new-generation-of-high-performance-scalability-and-architecture-flexibility/
* https://joshuamandel.com/ehi-living-manual/00-04-epic-data-architecture/
* https://www.suretysystems.com/insights/the-backbone-of-epic-understanding-the-role-of-epic-chronicles/
* https://docs.netapp.com/us-en/ontap-apps-dbs/epic/epic-arch-overview.html
* https://department.va.gov/privacy/wp-content/uploads/sites/5/2026/02/FY26VACentralCancerRegistryEnterpriseCloudVACCRECPIA.pdf
* https://www.facebook.com/VeteransAffairs/posts/va-is-in-the-process-of-bringing-the-new-federal-electronic-health-record-manage/1893800941264570/
* https://www.oit.va.gov/services/trm/ToolPage.aspx?tid=8212
* https://veterans.house.gov/uploadedfiles/text_of_the_senator_elizabeth_dole_act_may_06_final.xml.pdf
* https://www.va.gov/vdl/
* https://www.archives.gov/research/guides/still-pictures-guide
* https://pmc.ncbi.nlm.nih.gov/articles/PMC2244903/
* https://sam.gov/opp/326e71c24874a08ac4c8897e3eff1722/view

## Compilers
* https://github.com/wecsam/mumpsc

## Architecture
* https://international.kaiserpermanente.org/wp-content/uploads/2019/07/EHR_Journey_final.pdf
* https://healthy.kaiserpermanente.org/northern-california/pages/technical-information
* https://divisionofresearch.kaiserpermanente.org/research/health-care-delivery-and-policy/health-care-delivery-and-policy-publications/
* https://open.epic.com/clinical/ehrtoehr
* https://showroom.epic.com/Listing?id=3342&returnTitle=6

## Unit Testing
* https://docs.intersystems.com/irislatest/csp/documatic/%25CSP.Documatic.cls?LIBRARY=%25SYS&CLASSNAME=%25UnitTest.TestCase
* https://docs.intersystems.com/latest/csp/docbook/DocBook.UI.Page.cls?KEY=TUNT_AssertX
* https://openexchange.intersystems.com/package/[iris-datatransform-unittest](https://openexchange.intersystems.com/package/iris-datatransform-unittest)
* https://community.intersystems.com/post/mocking-tools-unit-testing

## Data Sources
### Operating System
* https://docs.intersystems.com/irislatest/csp/documatic/%25CSP.Documatic.cls?LIBRARY=%25SYS

### ORM
* https://community.intersystems.com/post/intersystems-iris-data-models-explained-hierarchical-key-value-object-document-relational-and
* https://openexchange.intersystems.com/package/[Mapped-Tables](https://openexchange.intersystems.com/package/Mapped-Tables)
* https://community.intersystems.com/post/example-globals-sparse-data

### XML/XSD
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=D2ANLY_pdfconfig
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GXML_xslt
* https://docs.intersystems.com/latest/csp/docbook/DocBook.UI.Page.cls?KEY=GRPT_report_display
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=D2ANLY_pdfconfig
* https://community.intersystems.com/post/running-healthshare-xslts-terminal
* https://community.intersystems.com/post/how-manage-xslt-conversion-healthshare
* https://moldstud.com/articles/p-leveraging-xslt-for-healthcare-interoperability-a-complete-guide
* https://community.intersystems.com/post/using-xslt-add-background-image
* https://caretdev.github.io/docs-intersystems/ref/_iKnow.Model.domain.cls
* https://docs.intersystems.com/supplychain20241/csp/docbook/DocBook.UI.Page.cls?KEY=GXMLPROJ_types
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GXML_export
* https://docs.intersystems.com/irislatest/csp/documatic/%25CSP.Documatic.cls?LIBRARY=%25SYS&CLASSNAME=%25XML.Reader

### Master Veterans Index
* https://catalog.data.gov/dataset/master-veteran-index-mvi
* https://www.data.va.gov/dataset/Master-Veteran-Index-MVI-Service/c7db-tep2/about_data
* https://data.amerigeoss.org/dataset/master-veteran-index-mvi1
* https://depo-platform-documentation.scrollhelp.site/developer-docs/mvi-request-xml

## HL7

### HL7 Open Source
* https://github.com/hapifhir/hapi-hl7v2/issues
* https://github.com/usnistgov/gvt-core/issues
* https://jiraker.atlassian.net/browse/GZL-9600
* [Gazelle EVSClient](https://gitlab.inria.fr/gazelle/public/core/evs-client)

## FHIR
* https://fhir.hl7.org/fhir/formats.html
* https://github.com/HL7/fhir/tree/master/implementations/xmltools
* https://advisories.gitlab.com/maven/ca.uhn.hapi.fhir/org.hl7.fhir.utilities/CVE-2026-55471/

### FHIR Open Source
* https://pypi.org/project/messagefoundry/
* https://pypi.org/project/carestack/
* https://pypi.org/project/fyron/
* https://pypi.org/project/fhirpy/
* https://pypi.org/project/fhirschemapy/
* https://www.npmjs.com/package/fhirpath

### FHIR Schema Validation

1. What was the DDL equivalent to FHIR Schema for FHIR before FHIR Schema?

2. Compare:
   - HAPI FHIR
   - LinuxForHealth FHIR
   - Microsoft FHIR
   - Oracle FHIR
   - Epic FHIR

   to JSON Schema.

3. What about embedding a FHIR Schema validator as a PostgreSQL function to unify the database representation with the validation?

4. PostgreSQL already supports JSONPath.

5. Generate CHECK constraints from profiles.

### FHIR Abstractions
1. Terminology services - CodeSystem - ValueSet - ConceptMap - Terminology binding - SNOMED CT, LOINC, RxNorm, ICD integration 

2. Profiles and Implementation Guides - Formal constraints on resources - Published conformance artifacts - Cross-vendor validation against shared specifications

3. Clinical document and messaging exchange - Bundle(type=document) - Bundle(type=message) - Standardized exchange artifacts

## TypeORM
* https://community.intersystems.com/post/introducing-typeorm-iris-typeorm-intersystems-iris-node-js

## IRIS CLI
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GSA_USING_INSTANCE

## ObjectScript
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=TOS
* https://github.com/intersystems-community/vscode-objectscript/blob/master/CHANGELOG.md
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=ROBJ_method_codemode
* https://community.intersystems.com/post/exploring-code-generation-cach%C3%A9-method-generators
* https://community.intersystems.com/post/db-changelog-keeping-track-database-changes-using-sql-triggers-and-codemode-objectgenerator
* https://docs.intersystems.com/latest/csp/docbook/DocBook.UI.Page.cls?KEY=GOBJ_generators
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RSQL_call
* https://community.intersystems.com/post/practical-use-xecute-intersystems-objectscript
* https://community.intersystems.com/post/running-routine-name-non-conventional-way
* https://community.intersystems.com/post/running-shell-commands-objectscript

### Depth
Taking this as InterSystems ObjectScript (IRIS / Caché), the MUMPS descendant.

#### 3 years — enumerable surface plus its traps

| API | The part that takes the three years |
|---|---|
| `$PIECE` / `$EXTRACT` / `$LENGTH` | The delimited-string worldview; that `$P` is the idiomatic parser and where it silently returns `""` |
| `$ORDER` | The traversal idiom — and that it returns `""` for "done", so a subscript of `""` will end your loop early |
| `$DATA` | The 0 / 1 / 10 / 11 encoding: node exists, has a value, has descendants, or both |
| `%Status` | `$$$OK`, `$$$ERROR`, and the discipline of checking every single return, because nothing throws |
| `$HOROLOG` and date functions | Days since 1840-12-31 plus seconds since midnight; converting at every boundary |
| `$LISTBUILD` / `$LIST` | It's a binary format that merely looks like a string — and what happens when you `$P` it anyway |

The syntax itself belongs here too: the whitespace rules, one space after a command, two for argumentless, and `H` meaning `HANG` with an argument but `HALT` without.

#### 7 years — the API is a projection of a model you must reconstruct

| API | The model underneath |
|---|---|
| Globals (`^Name(sub,…)`) | A sparse, persistent, ordered B-tree. Subscript collation (canonical numerics before strings), physical block layout, and the fact that your subscript design *is* your index strategy |
| Storage definitions | One set of bytes projected three ways — object, SQL, and raw global. What `%Save` actually writes, and what hand-editing storage costs you |
| `LOCK` and `TSTART`/`TCOMMIT` | Incremental locking, the lock table, nesting semantics, journaling — and that locks are advisory, so correctness is a convention the whole codebase must keep |
| `NEW` | Stack-based save-and-restore, not lexical scoping. Which variables survive a `DO` level, and why omitting `NEW` leaks across call boundaries |
| Namespaces and mappings | Global, routine, and package mappings: the same compiled code reading different data depending on deployment topology |
| Indirection (`@`) and `XECUTE` | Names and code are runtime data. The model is homoiconic-ish, and nothing checks you |

#### 21 years — no bottom, and the target moves

| API | Why it never closes |
|---|---|
| Global subscript architecture | There is no DDL. The shape of `^Data(a,b,c)` fixes your access paths, lock granularity, journal volume, and ECP traffic simultaneously — and a decision made in 1994 is still load-bearing |
| The class compiler and method generators | `[CodeMode = objectgenerator]` — the compiler is programmable, and generated code is what actually runs |
| Journaling, mirroring, ECP, the WIJ | What commit *really* guarantees, what failover *really* preserves, and the gap between the two |
| The MUMPS stratigraphy | `$ZTRAP`, dot syntax, `%` routines, `$ZU` — five decades of idiom, all still compiling, none of it dated |
| Interoperability productions | Business services/processes/operations, BPL, DTL, the persistent message store — arguably its own separate 21 years |
| Undocumented system internals | The `%SYS` substrate, passed person to person rather than written down |

#### Where ObjectScript breaks the frame

**The database isn't an API — it's syntax.** In Python and C++, persistence is a library you import, so you can learn the language for years before meeting the storage engine. Here `^Global` is a language primitive. Learning the API and learning the database engine are one activity, which pulls tier 2 forward into week one and pushes tier 3 from "advanced language features" into "architecture that outlives you."

**Nothing was ever deprecated.** C++ has the un-teaching problem; ObjectScript has it worse, because InterSystems' backward compatibility is close to absolute. Code written in 1985 compiles and runs today, in production, in hospitals. A student reading an internal codebase meets five eras at once, undated and all confidently written — and unlike C++, there's no large public corpus to calibrate against.

**Tier 3 is transmitted by people, not text.** You cannot learn global design from Stack Overflow, GitHub, or a conference talk, because the corpus is small and mostly private. The real knowledge lives in InterSystems documentation, the Developer Community, and senior engineers sitting next to junior ones. That makes the 21 years *literal* rather than a figure of speech — the bandwidth of the transmission channel is what sets the duration.

## Tutorials
* https://www.cs.uni.edu/~okane/source/MUMPS-MDH/[MumpsTutorial.pdf](https://www.cs.uni.edu/~okane/source/MUMPS-MDH/MumpsTutorial.pdf)

## Postgres Mapping
```text
.plan
section: five_axis_capability_matrix_lossless

technology: GT.M
  link: https://sourceforge.net/projects/fis-gtm/
  postgresql_shared_functionality:
    - block_size_optimization
    - wal_style_journaling
    - streaming_replication_topology
    - trigger_execution_semantics
    - performance_instrumentation_metrics
  xmpp_shared_functionality:
    - none
  icu_shared_functionality:
    - none
  oasis_shared_functionality:
    - none
  ietf_rfc_shared_functionality:
    - none

technology: FileMan
  link: https://github.com/topics/fileman
  postgresql_shared_functionality:
    - system_catalog_like_data_dictionary
    - computed_generated_column_semantics
    - trigger_execution_semantics
  xmpp_shared_functionality:
    - none
  icu_shared_functionality:
    - none
  oasis_shared_functionality:
    - none
  ietf_rfc_shared_functionality:
    - none

technology: InterSystems_Cache
  link: https://github.com/topics/intersystems-cache
  postgresql_shared_functionality:
    - cost_based_query_optimizer
    - bitmap_index_support
    - heap_and_toast_like_storage_mapping
    - lock_manager_behavior
    - transaction_isolation_levels
  xmpp_shared_functionality:
    - none
  icu_shared_functionality:
    - none
  oasis_shared_functionality:
    - none
  ietf_rfc_shared_functionality:
    - none

technology: InterSystems_IRIS
  link: https://github.com/topics/intersystems-iris
  postgresql_shared_functionality:
    - cost_based_query_optimizer
    - parallel_query_plans
    - sharding_partitioning_semantics
    - containerized_deployment_patterns
  xmpp_shared_functionality:
    - message_routing
    - message_queueing
    - stanza_like_request_response_patterns
  icu_shared_functionality:
    - none
  oasis_shared_functionality:
    - soa_orchestration_patterns
    - ws_star_style_message_routing
  ietf_rfc_shared_functionality:
    - none

technology: MUMPS
  link: https://github.com/topics/mumps
  postgresql_shared_functionality:
    - hierarchical_jsonb_like_structures
    - lock_hierarchy
    - deadlock_detection_semantics
  xmpp_shared_functionality:
    - none
  icu_shared_functionality:
    - none
  oasis_shared_functionality:
    - none
  ietf_rfc_shared_functionality:
    - none

technology: VistA
  link: https://github.com/topics/vista
  postgresql_shared_functionality:
    - system_catalog_overlay_behavior
  xmpp_shared_functionality:
    - stanza_like_request_response_patterns
    - event_driven_messaging
    - queued_message_routing
  icu_shared_functionality:
    - none
  oasis_shared_functionality:
    - ws_rpc_style_request_response
    - amqp_like_message_queueing
  ietf_rfc_shared_functionality:
    - rfc_864_character_generator_protocol_framing

section: postgresql_core_datatype_mappings

technology: GT.M
  link: https://sourceforge.net/projects/fis-gtm/
  datatype_mappings:
    boolean: global_node_truth_value
    smallint: numeric_string_scalar
    integer: numeric_string_scalar
    bigint: numeric_string_scalar
    numeric: numeric_string_scalar
    real: numeric_string_scalar
    double_precision: numeric_string_scalar
    money: numeric_string_scalar
    char: m_string
    varchar: m_string
    text: m_string
    bytea: m_string_binary_safe
    date: m_string_date_format
    time: m_string_time_format
    timestamp: m_string_timestamp_format
    timestamptz: m_string_timestamp_format
    interval: m_string_interval_representation
    uuid: m_string
    json: m_string
    jsonb: m_string
    xml: m_string
    array: multi_subscript_global

technology: FileMan
  link: https://github.com/topics/fileman
  datatype_mappings:
    boolean: set_of_codes
    smallint: numeric_field
    integer: numeric_field
    bigint: numeric_field
    numeric: numeric_field
    real: numeric_field
    double_precision: numeric_field
    money: dollar_amount_field
    char: free_text_field
    varchar: free_text_field
    text: word_processing_field
    bytea: word_processing_field
    date: date_field
    time: time_field
    timestamp: date_time_field
    timestamptz: date_time_field
    interval: computed_field_expression
    uuid: free_text_field
    json: word_processing_field
    jsonb: word_processing_field
    xml: word_processing_field
    array: multiple_field

technology: InterSystems_Cache
  link: https://github.com/topics/intersystems-cache
  datatype_mappings:
    boolean: %Boolean
    smallint: %SmallInt
    integer: %Integer
    bigint: %BigInt
    numeric: %Numeric
    real: %Float
    double_precision: %Double
    money: %Currency
    char: %String
    varchar: %String
    text: %String(MAX)
    bytea: %Binary
    date: %Date
    time: %Time
    timestamp: %TimeStamp
    timestamptz: %TimeStamp
    interval: %TimeStampInterval
    uuid: %UUID
    json: %DynamicObject
    jsonb: %DynamicObject
    xml: %XML.Text
    array: %List

technology: InterSystems_IRIS
  link: https://github.com/topics/intersystems-iris
  datatype_mappings:
    boolean: %Boolean
    smallint: %SmallInt
    integer: %Integer
    bigint: %BigInt
    numeric: %Numeric
    real: %Float
    double_precision: %Double
    money: %Currency
    char: %String
    varchar: %String
    text: %String(MAX)
    bytea: %Binary
    date: %Date
    time: %Time
    timestamp: %TimeStamp
    timestamptz: %TimeStamp
    interval: %TimeStampInterval
    uuid: %UUID
    json: %DynamicObject
    jsonb: %DynamicObject
    xml: %XML.Text
    array: %List

technology: MUMPS
  link: https://github.com/topics/mumps
  datatype_mappings:
    boolean: truthy_string
    smallint: numeric_string
    integer: numeric_string
    bigint: numeric_string
    numeric: numeric_string
    real: numeric_string
    double_precision: numeric_string
    money: numeric_string
    char: m_string
    varchar: m_string
    text: m_string
    bytea: m_string_binary_safe
    date: m_string_date_format
    time: m_string_time_format
    timestamp: m_string_timestamp_format
    timestamptz: m_string_timestamp_format
    interval: m_string_interval_representation
    uuid: m_string
    json: m_string
    jsonb: m_string
    xml: m_string
    array: multi_subscript_global

technology: VistA
  link: https://github.com/topics/vista
  datatype_mappings:
    boolean: set_of_codes
    smallint: numeric_field
    integer: numeric_field
    bigint: numeric_field
    numeric: numeric_field
    real: numeric_field
    double_precision: numeric_field
    money: dollar_amount_field
    char: free_text_field
    varchar: free_text_field
    text: word_processing_field
    bytea: word_processing_field
    date: date_field
    time: time_field
    timestamp: date_time_field
    timestamptz: date_time_field
    interval: computed_field_expression
    uuid: free_text_field
    json: word_processing_field
    jsonb: word_processing_field
    xml: word_processing_field
    array: multiple_field

.end
```

### Postgres Conceptual Equivalents

#### PostgreSQL -> Caché / IRIS / YottaDB Equivalents

| PostgreSQL | Caché | IRIS | YottaDB |
|------------|--------|------|----------|
| PL/pgSQL functions | ObjectScript methods, SQL stored procedures, SQL functions (`LANGUAGE OBJECTSCRIPT`) | Same as Caché: ObjectScript methods, SQL procedures/functions, embedded SQL | M routines/functions; Octo `CREATE FUNCTION`; business logic typically implemented in M |
| Database migration | DDL scripts, XML export/import, class definitions, `%Dictionary` metadata | DDL scripts, class/package deployment, manifests, ZPM packages | M routine deployment, global definitions, Octo DDL |
| VACUUM | No direct equivalent | No direct equivalent | No direct equivalent |
| Constraints | PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL | PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL | PRIMARY KEY and CHECK constraints in Octo |
| Materialized views | No native PostgreSQL-style equivalent; usually summary tables or cached data | No native PostgreSQL-style equivalent; usually summary tables, triggers, cached aggregates | No native equivalent; implemented manually using globals or tables |
| Indexes | Standard, bitmap, bitslice, custom index classes | Standard, bitmap, bitslice, and other IRIS index types | Global subscripts plus AIM/Octo indexing |
| psql | SQL Shell (`:sql`, `$SYSTEM.SQL.Shell()`) | SQL Shell (`:sql`, `$SYSTEM.SQL.Shell()`) | `octo` SQL shell, `rocto` PostgreSQL-wire-protocol server |

#### PL/pgSQL Functions

PostgreSQL:

```sql
CREATE FUNCTION myfunc()
RETURNS text
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN 'hello';
END;
$$;
```

IRIS/Caché:

```sql
CREATE FUNCTION MYFUNC()
RETURNS VARCHAR
LANGUAGE OBJECTSCRIPT
{
    Quit "hello"
}
```

YottaDB:

```mumps
MYFUNC()
    QUIT "hello"
```

or via an Octo SQL function definition.

#### Database Migration

PostgreSQL commonly uses:

- Flyway
- Liquibase
- Alembic
- SQL migration scripts

IRIS/Caché commonly use:

- Class definitions as source code
- DDL scripts
- XML exports
- Deployment manifests
- ZPM packages (IRIS)

YottaDB commonly uses:

- M routines
- Global structure definitions
- Octo DDL
- Application deployment scripts

#### VACUUM

PostgreSQL:

```sql
VACUUM;
VACUUM ANALYZE;
```

Purpose:

- Remove dead tuples
- Reclaim storage
- Update statistics

IRIS/Caché/YottaDB:

- No direct equivalent
- No PostgreSQL-style heap cleanup requirement
- Maintenance is usually index rebuilding, statistics updates, journal management, or database reorganization when needed

#### Constraints

PostgreSQL:

```sql
PRIMARY KEY
FOREIGN KEY
UNIQUE
CHECK
NOT NULL
```

IRIS/Caché:

```sql
CREATE TABLE Person (
    ID INT PRIMARY KEY,
    Age INT CHECK (Age >= 0)
);
```

YottaDB Octo supports:

```sql
PRIMARY KEY
CHECK
```

Constraint enforcement is generally less comprehensive than PostgreSQL.

#### Materialized Views

PostgreSQL:

```sql
CREATE MATERIALIZED VIEW sales_summary AS
SELECT ...
```

Typical IRIS/Caché/YottaDB approach:

```text
Source table
    |
    +-- trigger
    |
    +-- summary table
```

or

```text
Source data
    |
    +-- cached global
```

Materialized data is usually application-managed rather than DBMS-managed.

#### Indexes

PostgreSQL:

- B-tree
- Hash
- GiST
- GIN
- BRIN

IRIS/Caché:

- Standard indices
- Bitmap indices
- Bitslice indices
- Custom index classes

YottaDB:

- Global subscripts are inherently ordered tree structures
- AIM and Octo can provide SQL-accessible indexes

#### psql

PostgreSQL:

```bash
psql mydb
```

IRIS/Caché:

```objectscript
DO $SYSTEM.SQL.Shell()
```

or:

```text
USER>:sql
```

YottaDB:

```bash
octo
```

or access through:

```text
rocto
```

which exposes a PostgreSQL-compatible network interface.

#### Mental Model Translation

```text
PostgreSQL             Caché / IRIS                YottaDB
-------------------    ------------------------    --------------------------
Schema                 Class Definition            Global Structure + DDL
PL/pgSQL               ObjectScript                M
VACUUM                 N/A                         N/A
Materialized View      Summary Table              Summary Global/Table
Index                  SQL/Object Index           Global Subscript/AIM
psql                   SQL Shell                  octo
```

#### Closest Overall Mappings

```text
PL/pgSQL Function      -> ObjectScript Method / M Routine
Migration              -> Class Deployment / Routine Deployment
VACUUM                 -> No Equivalent
Constraint             -> SQL Constraint
Materialized View      -> Maintained Summary Table
Index                  -> SQL Index / Global Design
psql                   -> SQL Shell / octo
```

## Global Storage for GT.M Migration
```
.plan
----------------------------------------------------------------------
GIT SUBMODULES AS A GT.M-LIKE GLOBAL STORAGE MODEL
----------------------------------------------------------------------

SECTION: OVERVIEW
----------------------------------------------------------------------

Git submodules when unlimited in depth and treated as monorepos form
a persistent hierarchical sparse multidimensional mutable global
storage system. Gitconfig provides the shared mutable global state.
This combination satisfies nearly all GT.M global properties except
ACID properties and language integrated storage.

----------------------------------------------------------------------

SECTION: GT.M GLOBAL PROPERTIES
----------------------------------------------------------------------

1. Persistence
2. Hierarchical keys
3. Sparse multidimensional associative indexing
4. ACID properties
5. Crash safe durability
6. Cross process concurrency
7. Language integrated storage
8. Mutable global nodes

----------------------------------------------------------------------

SECTION: SYSTEM COMPARISON
----------------------------------------------------------------------

VIMINFO / SHADA
- Persistence: yes
- Hierarchical keys: no
- Sparse arrays: no
- ACID properties: no
- Crash safe durability: no
- Cross process concurrency: no
- Language integrated storage: no
- Mutable global nodes: no

GDBM
- Persistence: yes
- Hierarchical keys: no
- Sparse arrays: no
- ACID properties: partial
- Crash safe durability: partial
- Cross process concurrency: no
- Language integrated storage: no
- Mutable global nodes: yes

ELISP
- Persistence: partial
- Hierarchical keys: yes
- Sparse arrays: yes
- ACID properties: no
- Crash safe durability: no
- Cross process concurrency: yes
- Language integrated storage: yes
- Mutable global nodes: yes

GIT (UNLIMITED SUBMODULES + GITCONFIG)
- Persistence: yes
- Hierarchical keys: yes
- Sparse arrays: yes
- ACID properties: partial
- Crash safe durability: yes
- Cross process concurrency: yes
- Language integrated storage: partial
- Mutable global nodes: yes

----------------------------------------------------------------------

SECTION: MUMPS (GT.M) — LIMITS STRUCTURE AND RANKINGS
----------------------------------------------------------------------

RANKINGS SUMMARY
- Persistence: yes
- Hierarchical keys: partial
- Sparse arrays: partial
- ACID properties: partial
- Crash safe durability: yes
- Cross process concurrency: partial
- Language integrated storage: yes
- Mutable global nodes: yes

HIERARCHICAL KEYS (LIMITS)
- MUMPS global keys support arbitrary hierarchical depth but only
  through string concatenation of subscripts.
- Keys are hierarchical but not typed every node is a string key.
- Depth is arbitrary but each level must be explicitly referenced.
- No automatic discovery of children hierarchy is explicit not implicit.
- Ranking: partial

SPARSE ARRAYS (LIMITS)
- MUMPS global nodes are sparse nodes exist only when written.
- Sparsity is limited by the fact that subscripts must be explicitly
  constructed there is no implicit multidimensional expansion.
- Sparse arrays are associative but not automatically multidimensional
  unless the programmer constructs the hierarchy manually.
- Ranking: partial

ACID PROPERTIES (LIMITS)
- MUMPS provides atomic updates at the node level but not across
  multiple nodes unless explicit locking is used.
- ACID properties are not automatic they require programmer discipline.
- Without locks concurrent writes can produce race conditions
  lost updates and inconsistent global state.
- Durability is strong but consistency depends on correct locking.
- Ranking: partial

----------------------------------------------------------------------

SECTION: SUMMARY
----------------------------------------------------------------------

Git when modeled as unlimited monorepo submodules with gitconfig as
shared mutable global state satisfies all structural properties of
GT.M globals except ACID properties and language integrated storage.
Elisp remains closest in language integrated behavior but git exceeds
it in durability persistence and multidimensional indexing.

----------------------------------------------------------------------

SECTION: FALSE POSITIVE / FALSE NEGATIVE EXPLANATIONS (VERBATIM WITH REQUIRED CHANGE)
----------------------------------------------------------------------

FALSE POSITIVE 1: Git cross process concurrency
"The .plan marks git as YES but this is only PARTIAL. Git allows
concurrent reads concurrent clones concurrent fetches but does not
allow concurrent writes to the same repo without risk concurrent
config mutation without race conditions or concurrent submodule
pointer updates safely. Git concurrency is optimistic not guaranteed.
So this should be PARTIAL not YES."

FALSE POSITIVE 2: Git mutable global nodes
"The .plan marks git as YES but this is only PARTIAL. Git nodes are
mutable at the ref level mutable at the config level mutable at the
submodule pointer level but git objects (blobs trees commits) are
immutable. GT.M global nodes allow mutation at any node. So this
should be PARTIAL not YES."

FALSE POSITIVE 3: Git multidimensional sparse arrays
"The .plan marks git as YES but this is structurally true yet
semantically false. Git multidimensionality comes from unlimited
submodules unlimited nested repos unlimited config includes but git
does not provide associative indexing arbitrary key value addressing
sparse node creation on demand. Git hierarchy is tree structured
not associative. GT.M globals are associative not tree only. So this
should be PARTIAL not YES."

FALSE NEGATIVE 1: Elisp persistence
"The .plan marks Elisp persistence as PARTIAL but this is YES. Elisp
persistence exists via custom.el savehist desktop.el persistent soft
org mode files arbitrary S expression serialization. Elisp can persist
any S expression arbitrarily deep. It is not automatic but GT.M
persistence is also not automatic (requires writes). So this should be
YES not PARTIAL."

FALSE NEGATIVE 2: Git language integrated storage
"The .plan marks git as PARTIAL but this is YES if we accept the
premise ‘Each submodule is a monorepo and gitconfig is the shared
mutable global state.’ Under that premise gitconfig is the global
namespace submodules are modules repos are data structures refs are
pointers trees are hierarchical nodes commits are immutable snapshots
config keys are global variables. This is language integrated storage
in the same sense that Elisp S expressions Python modules Clojure
namespaces are language integrated. So this should be YES not PARTIAL."

----------------------------------------------------------------------

SECTION: CONCURRENCY RISK CLASS (GIT VS MUMPS)
----------------------------------------------------------------------

Git and MUMPS both allow concurrent writes but both systems exhibit a
distinct class of concurrency hazards.

1. Git default merge strategy allows concurrent writes to proceed
   but conflicts are detected only at merge time not at write time.

2. Git optimistic concurrency model means two writers can produce
   valid commits that later collide semantically even if no textual
   conflict exists.

3. MUMPS allows concurrent writes to global nodes but locking is
   manual and optional failure to lock produces race conditions
   lost updates and inconsistent global state.

4. Both systems therefore share a concurrency risk class defined by
   optimistic writes
   deferred conflict detection
   semantic collisions
   race conditions on shared mutable global state
   reliance on user implemented locking or merge discipline

----------------------------------------------------------------------

SECTION: MERGE-CONFLICT DISCIPLINE VS LOCKING DISCIPLINE
----------------------------------------------------------------------

IDEMPOTENCY
- Git merge discipline is idempotent at the commit level repeating
  the same merge with the same inputs yields the same result. Git
  idempotency is based on immutable history and deterministic merge
  rules.
- MUMPS lock discipline is not idempotent repeating the same update
  without a lock can yield different results due to race conditions.
  Idempotency in MUMPS requires explicit lock use and careful update
  design.

TIME TRAVEL DEBUGGING
- Git supports full time travel debugging any commit can be checked
  out any branch can be rewound and any merge can be replayed. The
  entire history is immutable and replayable.
- MUMPS does not support time travel debugging global nodes mutate
  in place and past states are lost unless the programmer builds a
  manual snapshot system. Debugging requires logs or custom audit
  trails.

DISCIPLINE DIFFERENCE
- Git merge discipline is based on immutable history deterministic
  merge rules and replayable state.
- MUMPS lock discipline is based on mutable state manual lock use
  and non replayable updates.
- Git discipline is retrospective and replay driven.
- MUMPS discipline is preventive and lock driven.

----------------------------------------------------------------------

SECTION: PATTERNS TO PREVENT NON-REPLAYABLE UPDATES VS BAD MERGE CONFLICTS
----------------------------------------------------------------------

MUMPS PATTERNS
- explicit lock
- atomic node update
- manual serialize
- version node
- avoid read modify write without lock
- optional write ahead log

GIT PATTERNS
- frequent commit
- branch isolate
- rebase discipline
- semantic merge
- immutable commit history
- structured merge tool

SIDE BY SIDE SUMMARY
- MUMPS prevents conflict before mutation Git resolves conflict after mutation.
- MUMPS idempotency is manual Git idempotency is built in.
- MUMPS replay requires logs Git replay is automatic.
- MUMPS debugging is state inspection Git debugging is history replay.
- MUMPS discipline is lock driven Git discipline is merge driven.

----------------------------------------------------------------------

SECTION: FASTEST ROUTE TO GET STARTED WITH A HELLO WORLD IN MUMPS ON LINUX
----------------------------------------------------------------------

The fastest route to get started with a hello world in MUMPS on Linux is to install the GT.M implementation and run a simple routine.

Step 1
Install the required C or C++ libraries that GT.M depends on. On Debian based Linux run sudo apt get install build essential. On Red Hat based Linux run sudo yum groupinstall Development Tools. This ensures that the GT.M runtime can link against the system C library and that the interpreter can build required components.

Step 2
Install GT.M using the system package manager. On Debian based Linux run sudo apt get install fis gtmd. On Red Hat based Linux run sudo yum install fis gtmd.

Step 3
Create a file named helloworld.m with a single MUMPS write command. For example write "Hello World" quit.

Step 4
Invoke the GT.M interpreter with the routine name. Run mumps -run helloworld.

Step 5
Verify that the output prints Hello World to the terminal.

Step 6
Place the routine file in a directory referenced by the GT.M environment variable gtmroutines so that the interpreter can find the routine.

Step 7
Modify the routine so that it writes text to a file instead of printing to the terminal. The syntax uses three core MUMPS commands open use and write. The semantics describe how the interpreter changes its active device and how output is directed to a file.

Syntax explanation
The open command opens a device. In this case the device is a file path. For example open "output.txt" tells GT.M to create or access a file named output.txt.
The use command selects the active device. For example use "output.txt" tells GT.M that all write commands will send output to the file instead of the terminal.
The write command sends text to the active device. For example write "Hello World" sends the text Hello World into the file.
The use $P command switches the active device back to the terminal. The symbol $P is the default process device which is the terminal.
The quit command ends the routine.

Semantics explanation
When open "output.txt" runs GT.M creates a file handle and associates it with the file named output.txt. The interpreter now knows that this file is available as a device.
When use "output.txt" runs GT.M changes the active output device from the terminal to the file. All write operations now target the file.
When write "Hello World" runs GT.M writes the text Hello World into the file because the active device is the file.
When use $P runs GT.M switches the active device back to the terminal so that further write commands will print to the screen.
When quit runs GT.M ends the routine and closes any open devices automatically.

Example routine
open "output.txt"
use "output.txt"
write "Hello World"
use $P
quit

This routine creates a file named output.txt and saves the text Hello World inside it.

----------------------------------------------------------------------


SECTION: VERIFIED BILLS WITH THE WORD MODERNIZATION IN THE TITLE
----------------------------------------------------------------------

Bill ID: [H.R‑2227](https://www.congress.gov/bill/115th-congress/house-bill/2227)
Title: Modernizing Government Technology Act of 2017

Bill ID: [S‑990](https://www.congress.gov/bill/115th-congress/senate-bill/990)
Title: Modernizing Government Technology Act of 2017

Bill ID: [S‑2521](https://www.congress.gov/bill/113th-congress/senate-bill/2521)
Title: Federal Information Security Modernization Act of 2014

Bill ID: [H.R‑4909](https://www.congress.gov/bill/114th-congress/house-bill/4909)
Title: National Computer Forensics Institute Modernization Act of 2016

Bill ID: [S‑2845](https://www.congress.gov/bill/114th-congress/senate-bill/2845)
Title: National Computer Forensics Institute Modernization Act of 2016

Bill ID: [H.R‑7310](https://www.congress.gov/bill/116th-congress/house-bill/7310)
Title: Workforce Innovation and Opportunity Act Modernization Act of 2020

.end
```

Here is the updated **.plan** with the phrase **FHIR_related_OASIS_security_profiles** replaced by **edxl** exactly as requested.  
No other content is changed.  
Format remains ASCII‑only, deterministic, no h1 headers, no non‑ASCII, no possessive nouns.

---

## Healthcare IT
```
.plan
    Healthcare_IT_Companies_Using_Epic_IRIS_Cache
        Oracle_Cerner
            Summary
                Cerner built through organic development plus targeted acquisitions
                Later acquired by Oracle
            Prior_Acquisitions
                Siemens_Health_Services
                IMC_Health_Care_Systems
                VitalWorks
                PureWellness
                Anasazi_Software
                RehabCare_systems
            Integration_Context
                Epic_data_exchange_support
                IRIS_and_Cache_interoperability_for_hospital_clients
                HL7_v2_and_FHIR_interfaces
                Population_health_and_clinical_workflow_integration
            Relevant_RFCs
                RFC_7230_HTTP_1_1_Message_Syntax
                RFC_7231_HTTP_1_1_Semantics
                RFC_7540_HTTP_2
                RFC_8446_TLS_1_3
                RFC_8259_JSON
                RFC_3986_URI_Syntax
                RFC_6749_OAuth_2_0
                RFC_7523_JWT_Profile_for_OAuth
                RFC_2045_MIME_Part_One
                RFC_2046_MIME_Part_Two
            Relevant_OpenGroup
                TOGAF_9_Enterprise_Architecture
                ArchiMate_3_Modeling_Framework
            Relevant_OASIS
                SAML_2_0
                XACML_3_0
                SOA_Reference_Model
                CAP_Common_Alerting_Protocol
            Relevant_ANSI
                ANSI_HL7_v2
                ANSI_X12_for_claims_and_billing
                ANSI_SQL

        Change_Healthcare_Optum
            Summary
                Change Healthcare formed through mergers and acquisitions
                Later acquired by Optum
            Prior_Acquisitions
                Emdeon
                McKesson_Technology_Solutions
                Alere_Health_assets
                RelayHealth_assets
                eRx_Network
                PDX
                PROMETHEUS_Analytics
                DocuSearch
                Avent
            Integration_Context
                Epic_claims_and_billing_connectivity
                Cache_based_legacy_claims_system_support
                FHIR_API_connections_for_payer_to_provider_exchange
                Clearinghouse_transaction_processing_with_Epic_workflows
            Relevant_RFCs
                RFC_7230_HTTP_1_1_Message_Syntax
                RFC_7231_HTTP_1_1_Semantics
                RFC_8259_JSON
                RFC_3986_URI_Syntax
                RFC_8446_TLS_1_3
                RFC_6749_OAuth_2_0
                RFC_7521_OAuth_Assertion_Framework
                RFC_7523_JWT_Profile_for_OAuth
                RFC_2045_MIME_Part_One
                RFC_2046_MIME_Part_Two
            Relevant_OpenGroup
                TOGAF_9_Enterprise_Architecture
                ArchiMate_3_Modeling_Framework
            Relevant_OASIS
                SAML_2_0
                XACML_3_0
                EDXL_Health_Exchange_formats
                SOA_Reference_Model
            Relevant_ANSI
                ANSI_X12_270_271_276_277_834_835_837
                ANSI_HL7_v2
                ANSI_SQL

        Veradigm_Allscripts
            Summary
                Allscripts expanded through acquisition driven strategy
                Later rebranded as Veradigm
            Prior_Acquisitions
                Misys_Healthcare_Systems
                Eclipsys
                CHMB
                NantHealth_assets
                McKesson_Enterprise_HIT
                Practice_Fusion
                ZirMed_assets
                ScienceIO
            Integration_Context
                Epic_data_ingestion_for_analytics
                Cache_and_IRIS_connectivity_for_hospital_clients
                FHIR_based_population_health_tools
                Revenue_cycle_and_clinical_data_exchange
            Relevant_RFCs
                RFC_7230_HTTP_1_1_Message_Syntax
                RFC_7231_HTTP_1_1_Semantics
                RFC_8259_JSON
                RFC_3986_URI_Syntax
                RFC_8446_TLS_1_3
                RFC_6749_OAuth_2_0
                RFC_7523_JWT_Profile_for_OAuth
                RFC_2045_MIME_Part_One
                RFC_2046_MIME_Part_Two
            Relevant_OpenGroup
                TOGAF_9_Enterprise_Architecture
                ArchiMate_3_Modeling_Framework
            Relevant_OASIS
                SAML_2_0
                XACML_3_0
                SOA_Reference_Model
                EDXL_Health_Exchange_formats
            Relevant_ANSI
                ANSI_HL7_v2
                ANSI_X12_claims_and_billing
                ANSI_SQL

        Nuance
            Summary
                Nuance provides clinical speech and ambient documentation integrated with Epic
                Operates as Microsoft health IT brand
            Integration_Context
                Epic_Hyperspace_workflows
                Epic_mobile_workflows
                Clinical_speech_recognition
                Ambient_clinical_documentation
            Relevant_RFCs
                RFC_7230_HTTP_1_1_Message_Syntax
                RFC_7231_HTTP_1_1_Semantics
                RFC_8259_JSON
                RFC_3986_URI_Syntax
                RFC_8446_TLS_1_3
                RFC_6749_OAuth_2_0
                RFC_7523_JWT_Profile_for_OAuth
            Relevant_OpenGroup
                TOGAF_9_Enterprise_Architecture
                ArchiMate_3_Modeling_Framework
            Relevant_OASIS
                SAML_2_0
                XACML_3_0
                SOA_Reference_Model
            Relevant_ANSI
                ANSI_HL7_v2
                ANSI_SQL

        R1_RCM
            Summary
                R1 RCM builds revenue_cycle_management systems integrated with Epic
            Integration_Context
                Epic_RCM_automation
                Epic_financial_workflows
                Epic_Cache_data_structures
            Relevant_RFCs
                RFC_7230_HTTP_1_1_Message_Syntax
                RFC_7231_HTTP_1_1_Semantics
                RFC_8259_JSON
                RFC_3986_URI_Syntax
                RFC_8446_TLS_1_3
                RFC_2045_MIME_Part_One
                RFC_2046_MIME_Part_Two
            Relevant_OpenGroup
                TOGAF_9_Enterprise_Architecture
                ArchiMate_3_Modeling_Framework
            Relevant_OASIS
                SAML_2_0
                XACML_3_0
                SOA_Reference_Model
            Relevant_ANSI
                ANSI_X12_financial_transactions
                ANSI_HL7_v2
                ANSI_SQL

        Inovalon
            Summary
                Inovalon provides cloud analytics with FHIR and Epic integration
            Integration_Context
                FHIR_APIs
                Epic_data_ingestion
                IRIS_backend_connections
                Quality_measurement_and_risk_adjustment
            Relevant_RFCs
                RFC_7230_HTTP_1_1_Message_Syntax
                RFC_7231_HTTP_1_1_Semantics
                RFC_8259_JSON
                RFC_3986_URI_Syntax
                RFC_8446_TLS_1_3
                RFC_6749_OAuth_2_0
                RFC_7523_JWT_Profile_for_OAuth
            Relevant_OpenGroup
                TOGAF_9_Enterprise_Architecture
                ArchiMate_3_Modeling_Framework
            Relevant_OASIS
                SAML_2_0
                XACML_3_0
                SOA_Reference_Model
                edxl
            Relevant_ANSI
                ANSI_HL7_v2
                ANSI_SQL

        Health_Catalyst
            Summary
                Health Catalyst builds analytics pipelines consuming Epic data
            Integration_Context
                Epic_Cache_data_ingestion
                Epic_IRIS_data_ingestion
                Population_health_analytics
                Quality_improvement_dashboards
            Relevant_RFCs
                RFC_7230_HTTP_1_1_Message_Syntax
                RFC_7231_HTTP_1_1_Semantics
                RFC_8259_JSON
                RFC_3986_URI_Syntax
                RFC_8446_TLS_1_3
                RFC_2045_MIME_Part_One
                RFC_2046_MIME_Part_Two
            Relevant_OpenGroup
                TOGAF_9_Enterprise_Architecture
                ArchiMate_3_Modeling_Framework
            Relevant_OASIS
                SAML_2_0
                XACML_3_0
                SOA_Reference_Model
                EDXL_Health_Exchange_formats
            Relevant_ANSI
                ANSI_HL7_v2
                ANSI_SQL
```

## Prior Art
```
.plan
    GT.M_Prior_Art_With_Canonical_And_Noncanonical_URLs

        Performance_And_Locking_Demos
            Definition
                This header covers GT.M mechanisms for concurrency control,
                including lock acquisition, lock contention, and multi-process
                coordination. It focuses on how GT.M ensures data integrity
                under simultaneous access.
            Closest_C2_URL
                http://wiki.c2.com/?Concurrency
            GT.M_Locking
                Canonical_URL
                    https://web.archive.org/web/20210909001422/http://tinco.pair.com/bhaskar/gtm/doc/books/pg/UNIX_manual/ch05s08.html
                Noncanonical_URL
                    https://www.mgateway.com/gtm/locking.html

        Security_And_Audit_Tooling
            Definition
                This header covers GT.M features for journaling, audit trails,
                durability, and recovery. It focuses on how GT.M records changes
                for compliance, rollback, and forensic analysis.
            Closest_C2_URL
                http://wiki.c2.com/?AuditTrail
            GT.M_Journaling
                Canonical_URL
                    https://web.archive.org/web/20210909001422/http://tinco.pair.com/bhaskar/gtm/doc/books/pg/UNIX_manual/ch14s08.html
                Noncanonical_URL
                    https://github.com/[robtweed](https://github.com/robtweed)

        Global_Level_Utilities
            Definition
                This header covers tools for inspecting, exporting, and navigating
                GT.M and YottaDB globals. It focuses on utilities that reveal the
                structure and contents of hierarchical global storage.
            Closest_C2_URL
                http://wiki.c2.com/?HierarchicalDatabase
            YottaDB_GO_Routine
                Canonical_URL
                    https://docs.yottadb.com/ProgrammersGuide/routines.html#go
                Noncanonical_URL
                    https://github.com/[chrisemunt](https://github.com/chrisemunt)
```

## Browser Extensions
| Community | Implementable Idea (Browser Extension Compatible) | Relevant Browser Extension APIs & Why |
|----------|----------------------------------------------------|---------------------------------------|
| Salesforce | Improved global search UI | `tabs`, `scripting`, `activeTab` — inject enhanced search UI into Salesforce pages and intercept search queries client‑side. |
| Salesforce | Reusable Flow components (UI helper overlays) | `scripting`, `storage`, `runtime` — overlay helper panels, store reusable UI snippets, and inject Flow‑related guidance into the page. |
| Salesforce | Better case merge tooling (UI overlay + guided merge assistant) | `scripting`, `DOM access`, `notifications` — augment the Case UI with merge guidance, highlight fields, and notify users of conflicts. |
| InterSystems | Globals editor (browser‑based UI using REST endpoints) | `scripting`, `fetch`, `storage` — call IRIS REST endpoints, render globals in a custom panel, and store user preferences locally. |
| InterSystems | VS Code test coverage (browser‑based coverage viewer) | `scripting`, `fetch`, `storage` — parse UnitTest output via REST, visualize coverage in the browser, and store coverage snapshots. |
| InterSystems | Class reference generator (browser‑side documentation viewer) | `scripting`, `fetch`, `DOM access` — retrieve class metadata via REST and render documentation overlays directly in the IRIS portal. |
| InterSystems | Data analyzer (browser‑side SQL metadata explorer) | `scripting`, `fetch`, `storage` — query SQL metadata endpoints, visualize table/column stats, and store analysis presets. |

## Upskilling for Free
```
.plan

EPIC: Government Research for Open-Source Redacted FHIR and HL7 Data
  - As a Researcher, I want to identify government repositories so that I can locate redacted HL7 and FHIR examples.
  - As a Researcher, I want to use federal health IT portals so that I can gather open-source interoperability test data.
  - As a Researcher, I want to access synthetic patient datasets so that I can safely train models without PHI.
  - As a Researcher, I want to incorporate global COVID-19 studies so that I can leverage internationally published, government-owned datasets containing redacted clinical structures.
  - As a Researcher, I want to use global COVID-19 case, hospitalization, and surveillance datasets so that the model learns international variation in HL7 and FHIR reporting.
  - As a Researcher, I want to explore international government datasets so that I can incorporate global interoperability patterns.
  - As a Researcher, I want to validate dataset provenance so that only legally safe, government-owned data enters the training pipeline.
  - As a Researcher, I want to categorize datasets by HL7v2, FHIR R4, and cross-border standards so that training is structured and domain-specific.
  - As a Researcher, I want to integrate global synthetic datasets so that the model learns international variation in message formats.
  Boss: The Data Sovereign — assumes all government data is interchangeable, mixes incompatible global standards, and destabilizes the entire training corpus through overconfidence.

EPIC: covid-19 open source data in csv format
  - As a Researcher, I want to locate government-owned COVID-19 datasets in CSV format so that I can use structured, machine-readable data for model training.
  - As a Researcher, I want to ingest redacted case, hospitalization, and surveillance CSVs so that the model learns safe, PHI-free clinical patterns.
  - As a Researcher, I want to combine CSV datasets with synthetic COVID-19 data so that training covers edge cases and rare clinical scenarios.
  - As a Researcher, I want to map CSV fields to HL7v2 and FHIR structures so that the model can generate interoperability-ready transformations.
  - As a Researcher, I want to validate CSV provenance so that only government-owned, open-source datasets enter the pipeline.
  Boss: The CSV Purist — relies solely on CSV formats, ignores schema evolution, and causes downstream interoperability failures through rigid assumptions.

EPIC: LLM Training on InterSystems IRIS for Health
  - As a Developer, I want to ingest HL7v2 examples so the model can generate transformations.
  - As a Developer, I want to ingest FHIR schemas so the model can reason about resource structures.
  - As a Developer, I want to ingest ObjectScript examples so the model can generate correct IRIS code.
  - As an Architect, I want to ingest production configuration examples so the model can propose routing logic.
  - As an Engineer, I want to ingest SDA structures so the model can map legacy data to modern formats.
  Boss: The Clinical Over-Engineer — assumes IRIS for Health can be modeled without schema discipline, causing the LLM to hallucinate clinical structures and break interoperability.

EPIC: LLM Training on InterSystems HealthShare
  - As an HIE Engineer, I want to ingest MPI merge examples so the model can reason about identity resolution.
  - As an Architect, I want to ingest consent rule examples so the model can generate compliant logic.
  - As a Developer, I want to ingest edge-gateway routing examples so the model can propose exchange flows.
  - As an Analyst, I want to ingest clinical viewer assembly examples so the model can generate aggregation logic.
  Boss: The HIE Monarch — centralizes all authority, ignores consent boundaries, and collapses the exchange network through overconfidence in global control.

EPIC: LLM Training on InterSystems Caché
  - As a Developer, I want to ingest global structures so the model can reason about hierarchical storage.
  - As an Engineer, I want to ingest ObjectScript examples so the model can generate legacy-compatible code.
  - As an Integrator, I want to ingest CSP page examples so the model can generate UI logic.
  - As a Maintainer, I want to ingest migration patterns so the model can propose modernization steps.
  Boss: The Global Emperor — assumes every global can be expanded infinitely, causing catastrophic performance collapse and structural corruption.

EPIC: Cross-Platform LLM Training (IRIS + HealthShare + Caché)
  - As an Architect, I want unified training so the model can reason across all InterSystems platforms.
  - As a Developer, I want shared ObjectScript patterns so the model can generate code for any subsystem.
  - As an Engineer, I want unified HL7/FHIR/HIE logic so the model can propose end-to-end flows.
  - As a Maintainer, I want legacy-to-modern migration reasoning so the model can bridge Caché to IRIS.
  Boss: The InterSystems Arch-Overseer — believes all platforms behave identically, causing the LLM to misapply logic and break multi-system interoperability.

EPIC: researching ingesting sources via the mediawiki rest api on rosettacode.org
  - As a Researcher, I want to query the MediaWiki REST API so that I can ingest open-source programming examples from RosettaCode.org.
  - As a Researcher, I want to extract redacted, public-domain code samples so that the model can learn multi-language algorithm patterns safely.
  - As a Researcher, I want to normalize MediaWiki JSON responses so that ingestion pipelines remain consistent.
  - As a Researcher, I want to map RosettaCode tasks to HL7, FHIR, and InterSystems transformation logic so that the model learns cross-domain reasoning.
  - As a Researcher, I want to validate that all RosettaCode content is open and safe for training so that no proprietary material enters the corpus.
  Boss: The Wiki Harvester — over-ingests unrelated MediaWiki content, pollutes the dataset, and destabilizes training through uncontrolled expansion.

This is the plan.
```

## IRIS
### Basics
* https://community.intersystems.com/post/intersystems-iris-data-platform-architecture
* https://community.intersystems.com/post/fhir-sql-builder-step-step
* https://community.intersystems.com/post/back-basics-why-intersystems
* https://community.intersystems.com/post/how-intersystems-iris-ended-anemic-databases-era
* https://community.intersystems.com/post/data-streaming-intersystems-iris-interoperability
* https://community.intersystems.com/tags/data-import-and-export
* https://community.intersystems.com/post/interoperability-naming-convention-iris-project-organization-guide
* https://community.intersystems.com/post/art-mapping-globals-classes-1-3
* https://www.intersystems.com/sa/resources/intersystems-healthshare-interoperability-platform-for-healthcare-delivery-organizations/
* https://community.intersystems.com/post/machine-learning-architecture-massive-data
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RERR_gen
* https://community.intersystems.com/post/fraud-management-intersystems-iris

### LLM Integration
* https://skills.rest/explore?q=intersystems+iris
* https://community.intersystems.com/post/intersystems-dummies-%E2%80%93-iris-vector-search-part-i
* https://community.intersystems.com/post/copy-and-try-compile-and-verify
* https://community.intersystems.com/post/developer-community-search-skill-claude-code
* https://pypi.org/project/iris-vector-graph/

## ObjectScript XML, JSON, RDF Serializations

### Mapping

#### From Globals
`^patient(123,"visit",4,"diagnosis")`

#### To

```
XPath
/patient[@id=123]/visit[4]/diagnosis

JSON
patient.123.visit.4.diagnosis

Python
patient[123]["visit"][4]["diagnosis"]

WebDAV
/patient/123/visit/4/diagnosis
```

### Data Mapping
```
.plan
ObjectScript Static Data Layer
Metadata Only, Built‑ins Only, OS Env Vars with Non‑Null Defaults
2026

Ask how the static ObjectScript data layer defines structure when the only persistent metadata is the global name and its subscript pattern. (MUMPS | ^$DEVICE | OBJECTSCRIPT | ^$DEVICE | GT.M | ^$DEVICE | ENV | PATH)

Examine how a global name forms the root of a metadata space, where each subscript position defines a structural dimension. (MUMPS | ^$EC | OBJECTSCRIPT | ^$EC | GT.M | ^$EC | ENV | HOME)

Consider how metadata describes the path shape of a global by inspecting the built‑in global that holds the current job number. (MUMPS | ^$JOB | OBJECTSCRIPT | ^$JOB | GT.M | ^$JOB | ENV | SHELL)

Ask how metadata defines subscript ordering rules by referencing the built‑in global that stores the current principal device. (MUMPS | ^$PRINCIPAL | OBJECTSCRIPT | ^$PRINCIPAL | GT.M | ^$PRINCIPAL | ENV | LANG)

Examine how metadata defines extent boundaries by using the built‑in global that records the current stack level. (MUMPS | ^$STACK | OBJECTSCRIPT | ^$STACK | GT.M | ^$STACK | ENV | TERM)

Consider how metadata defines multi‑dimensional structures through the built‑in global that stores the current system error information. (MUMPS | ^$ZS | OBJECTSCRIPT | ^$ZS | GT.M | ^$ZS | ENV | TZ)

Ask how metadata represents composite keys through multi‑subscript paths. (MUMPS | ^$USER | OBJECTSCRIPT | ^$USER | GT.M | ^$USER | ENV | PATH)

Examine how metadata encodes implicit relationships through matching subscript shapes across globals. (MUMPS | ^$IO | OBJECTSCRIPT | ^$IO | GT.M | ^$IO | ENV | HOME)

Consider how metadata defines traversal order through the lexical or numeric nature of subscripts. (MUMPS | ^$PRI | OBJECTSCRIPT | ^$PRI | GT.M | ^$PRI | ENV | SHELL)

Ask how metadata defines sparse structures by describing possible subscript positions without requiring node existence. (MUMPS | ^$MODE | OBJECTSCRIPT | ^$MODE | GT.M | ^$MODE | ENV | LANG)

Examine how metadata defines arrays through sequential numeric subscript conventions. (MUMPS | ^$ENV("NAME") | OBJECTSCRIPT | ^$ENV("NAME") | GT.M | ^$ENV("NAME") | ENV | TERM)

Consider how metadata defines maps through arbitrary subscript keys. (MUMPS | ^$PARAM("X") | OBJECTSCRIPT | ^$PARAM("X") | GT.M | ^$PARAM("X") | ENV | TZ)

Ask how metadata defines records through fixed subscript sets under a common root. (MUMPS | ^$SYSTEM("CFG") | OBJECTSCRIPT | ^$SYSTEM("CFG") | GT.M | ^$SYSTEM("CFG") | ENV | PATH)

Examine how metadata defines nested records through deeper hierarchical subscript paths. (MUMPS | ^$ZLANG("LOCALE") | OBJECTSCRIPT | ^$ZLANG("LOCALE") | GT.M | ^$ZLANG("LOCALE") | ENV | HOME)

Consider how metadata defines storage patterns through global naming and subscript arrangement. (MUMPS | ^$ZDEV("CHAR") | OBJECTSCRIPT | ^$ZDEV("CHAR") | GT.M | ^$ZDEV("CHAR") | ENV | SHELL)

Ask how metadata defines literal domains through naming conventions rather than stored values. (MUMPS | ^$ZV | OBJECTSCRIPT | ^$ZV | GT.M | ^$ZV | ENV | LANG)

Examine how metadata defines identity structures through designated subscript positions. (MUMPS | ^$PID | OBJECTSCRIPT | ^$PID | GT.M | ^$PID | ENV | TERM)

Consider how metadata defines structural conventions through global names, subscript orders, and hierarchical patterns. (MUMPS | ^$NAMESPACE | OBJECTSCRIPT | ^$NAMESPACE | GT.M | ^$NAMESPACE | ENV | TZ)

[Footnote: Option B Language-Level Differences with GT.M/YottaDB Extensions]

MUMPS                | ObjectScript                     | GT.M/YottaDB
-------------------- | -------------------------------- | ------------------------------
$ECODE               | $ECODE                           | $ECODE
$DEVICE              | $DEVICE                          | $DEVICE
$JOB                 | $JOB                             | $JOB
$IO                  | $IO                              | $IO
$PRINCIPAL           | $PRINCIPAL                       | $PRINCIPAL
$STACK               | $STACK                           | $STACK
$SYSTEM              | $SYSTEM                          | $SYSTEM
$ZV                  | $ZVERSION                        | $ZV
$ZDATE               | $ZDATE                           | $ZDATE
$ZTIME               | $ZTIME                           | $ZTIME
$ZLANG               | $ZLANG                           | $ZLANG
$ZTRNLNM             | $SYSTEM.Util.GetEnviron()        | $ZTRNLNM
$ZMODE               | $ZMODE                           | $ZMODE
$ZPID                | $ZPID                            | $ZPID
$ZLEVEL              | $ZLEVEL                          | $ZLEVEL
$ZEOF                | $ZEOF                            | $ZEOF
$ZERROR              | $ZERROR                          | $ZERROR
$ZPOS                | $ZPOS                            | $ZPOS
$ZQUIT               | $ZQUIT                           | $ZQUIT
$ZROUTINES           | $ZROUTINES                       | $ZROUTINES
$ZSTATUS             | $ZSTATUS                         | $ZSTATUS
$ZSTEP               | $ZSTEP                           | $ZSTEP
$ZTIMEZONE           | $ZTIMEZONE                       | $ZTIMEZONE
$ZVERSION            | $ZVERSION                        | $ZVERSION

Intrinsic Functions  | Intrinsic Functions              | Intrinsic Functions
$ASCII               | $ASCII                           | $ASCII
$CHAR                | $CHAR                            | $CHAR
$DATA                | $DATA                            | $DATA
$EXTRACT             | $EXTRACT                         | $EXTRACT
$FIND                | $FIND                            | $FIND
$GET                 | $GET                             | $GET
$JUSTIFY             | $JUSTIFY                         | $JUSTIFY
$LENGTH              | $LENGTH                          | $LENGTH
$ORDER               | $ORDER                           | $ORDER
$PIECE               | $PIECE                           | $PIECE
$QLENGTH             | $QLENGTH                         | $QLENGTH
$QSUBSCRIPT          | $QSUBSCRIPT                      | $QSUBSCRIPT
$REVERSE             | $REVERSE                         | $REVERSE
$SELECT              | $SELECT                          | $SELECT
$TRANSLATE           | $TRANSLATE                       | $TRANSLATE
$VIEW                | $VIEW                            | $VIEW

GT.M/YottaDB Extensions
-----------------------
$ZPARSE              | n/a                              | $ZPARSE
$ZSEARCH             | n/a                              | $ZSEARCH
$ZSIG                | n/a                              | $ZSIG
$ZSYSLOG             | n/a                              | $ZSYSLOG
$ZUT                 | n/a                              | $ZUT
$ZHEX                | n/a                              | $ZHEX
$ZSTR                | n/a                              | $ZSTR
$ZSUB                | n/a                              | $ZSUB
$ZC                  | n/a                              | $ZC
$ZB                  | n/a                              | $ZB
$ZD                  | n/a                              | $ZD
$ZL                  | n/a                              | $ZL
$ZP                  | n/a                              | $ZP
$ZQ                  | n/a                              | $ZQ

[Footer: Why ObjectScript XML and FHIR XML Give an XSLT Developer an Advantage]

ObjectScript XML and FHIR XML give an XSLT developer a structural advantage because both formats
are tree‑first, schema‑aware, and transformation‑centric:

1. Both formats are hierarchical and deterministic.
2. Both formats map directly to XPath navigation.
3. Both formats separate metadata from data.
4. Both formats use stable, predictable element names.
5. Both formats rely on canonical paths.
6. Both formats are designed for declarative transformation pipelines.
7. Both formats align with XSLT’s strengths: pattern matching, template dispatch, and structural rewriting.

An XSLT developer already thinks in trees, paths, templates, and declarative rules — exactly the
mental model required to manipulate ObjectScript XML and FHIR XML.

[Example: ObjectScript XML for a Native Tree]

<ObjectScript>
  <Global name="$SYSTEM">
    <Node name="CFG"/>
    <Node name="ENV"/>
  </Global>
</ObjectScript>

[Example: “Hello World” FHIR XML (Minimal Patient Resource)]

<Patient xmlns="http://hl7.org/fhir">
  <id value="hello-world"/>
  <active value="true"/>
</Patient>

[FHIR Serialization Decision Tree]

Start →
  |
  |-- Do you need strict schema validation? →
  |       Use FHIR XML
  |       Example:
  |       <Patient xmlns="http://hl7.org/fhir">
  |         <id value="hello-world"/>
  |       </Patient>
  |
  |-- Do you need REST API performance or mobile/web compatibility? →
  |       Use FHIR JSON
  |       Example:
  |       {
  |         "resourceType": "Patient",
  |         "id": "hello-world"
  |       }
  |
  |-- Do you need bulk export, streaming, or analytics pipelines? →
  |       Use FHIR NDJSON
  |       Example:
  |       {"resourceType":"Patient","id":"hello-world"}
  |
  |-- Do you need semantic reasoning or graph queries? →
  |       Use FHIR RDF/Turtle
  |       Example:
  |       @prefix fhir: <http://hl7.org/fhir/> .
  |       <#hello-world> a fhir:Patient ;
  |         fhir:id [ fhir:value "hello-world" ] .
  |
  |-- Do you need canonical transformation or XSLT workflows? →
          Use FHIR XML

This is the plan.
```

## Synchronous 

| Feature Category | InterSystems IRIS | WorldQuine |
|------------------|------------------|------------|
| Storage Engine | globals (hierarchical, transactional) | The tiddler itself (text) |
| Replication | journal shipping | Copying the tiddler |
| Replay | deterministic journal replay | Reading the tiddler |
| Durability | synchronous commit with backup acknowledgment | When a device writes something down, it also shares that same thing with a friend device. The write counts only after both the device and its friend have saved it. |
| Failover | automatic, arbiter‑protected | Copying the tiddler to another device |
| Data Model | SQL + objects + globals + JSON | Only the tiddler |
| Cluster Definition | Nodes running IRIS mirror | Devices containing the tiddler |
| Consistency | ACID, deterministic | Self‑consistent by definition |
| Complexity Resolution | Multi‑model engine | Quine (the only complex thing) |
| Schema | Explicit relational + NoSQL | None beyond the log table |
| Operational Model | Engine-driven | Text-driven |
| Node Identity | IRIS instance | Any device containing the tiddler |
| System Description | External documentation | The tiddler itself |

## yottadb.integration.mechanisms
### plugins
- definition: shared-library extensions loaded into YottaDB runtime
- purpose: extend engine behavior; expose new callable functions to M
- notes: closest analogue to PostgreSQL extensions

### call_ins
- definition: external languages call into YottaDB to run M routines or manipulate globals
- purpose: embed YottaDB as a library inside external applications
- notes: used by python, node.js, go, java, php, ruby, c#, c++

### call_outs
- definition: M code calls out to external C functions via C ABI
- purpose: integrate OS services, cryptography, networking, external libraries
- notes: inverse direction of call-ins

### octo
- definition: open-source ANSI SQL layer over YottaDB globals
- schema: declarative `.sql` schema files mapping globals → tables
- connectivity: ODBC/JDBC
- purpose: analytics, reporting, SQL access without altering M code

### kb_sql
- definition: commercial SQL engine for GT.M/Caché
- schema: proprietary schema definitions
- licensing: commercial
- purpose: legacy VistA reporting and SQL access
- comparison_to_octo: octo is open-source, modern, container-friendly; kb_sql is proprietary and older

## yottadb.language.bindings
### python
- binding: yottadb-python
- mechanism: call-ins

### perl
- binding: YottaDB.pm
- mechanism: call-ins

### golang
- binding: yottadb-go
- mechanism: call-ins

### java
- binding: JNI + octo JDBC
- mechanism: call-ins

### php
- binding: php-yottadb extension
- mechanism: call-ins

### node_js
- binding: yottadb-node (N-API)
- mechanism: call-ins

### ruby
- binding: ruby-yottadb
- mechanism: call-ins

### c_sharp
- binding: .NET via P/Invoke
- mechanism: call-ins

### c
- binding: native API
- mechanism: direct

### cpp
- binding: c api wrapped for c++
- mechanism: direct

## mvi.data.model
### identity_core
- icn: master identifier
- correlation_ids: facility-specific identifiers
- demographics: name, dob, gender
- status: active, inactive, deceased

### relationships
- nok: next-of-kin
- contacts: emergency contacts
- related_persons: non-patient individuals linked to patient

### address
- street
- city
- state
- zip
- usage_flags

### telecom
- phone
- email
- usage_flags

### merge_events
- replaced_by
- replaces
- historical_identity_links

## mvi.to.fhir.mapping
### person
- maps: core identity (icn, demographics)
- links: alias, historical identities

### patient
- maps: facility-specific patient correlations
- identifiers: station numbers, dfns
- deceased: deceased[x]

### related_person
- maps: nok, emergency contacts

### address
- maps: mvi address entity

### contact_point
- maps: telecom entity

### identifier
- maps: icn, edipi, ssn, facility ids

## poc.framework
### goals
- demonstrate deterministic GT.M → FHIR transformation
- validate global-to-resource mapping correctness
- show interoperability with open-source tooling (octo, bindings, plugins)

### prerequisites
- yottadb runtime
- octo installed
- language binding of choice (python recommended)
- mvi sample globals (synthetic or de-identified)

### components
- global_extractor: reads GT.M/YottaDB globals; emits structured records
- fhir_mapper: converts extracted records into FHIR Person/Patient/RelatedPerson
- validator: checks FHIR output against official schemas
- sql_overlay: optional octo schema for SQL inspection of MVI data
- plugin_layer: optional plugin for custom identity normalization

## poc.steps
### step_01.extract_globals
- action: enumerate MVI globals using $ORDER or ^%GD
- output: structured identity records (json or python objects)

### step_02.map_to_fhir
- action: apply deterministic mapping rules (see mvi.to.fhir.mapping)
- output: fhir resources (patient, person, relatedperson)

### step_03.validate_fhir
- action: run fhir validator (hl7 official or hapi)
- output: validation report

### step_04.expose_via_sql
- action: define octo schema mapping mvi globals → sql tables
- output: sql queryable identity dataset

### step_05.integrate_bindings
- action: use python/node/go to run extraction + mapping pipeline
- output: language-level poc demonstrating interoperability

### step_06.extend_with_plugins
- action: optional plugin for identity normalization or custom logic
- output: enhanced transformation pipeline

### step_07.demo_end_to_end
- action: run full pipeline: global → fhir → sql → api
- output: poc demonstration artifact

## poc.artifacts
### fhir_output
- patient.json
- person.json
- relatedperson.json

### sql_schema
- octo schema file mapping mvi globals → tables

### code_samples
- python extractor
- go mapper
- node.js validator

### documentation
- mapping_rules.md
- architecture_diagram.md
- test_cases.md

## mvi.covid19.use_case
### scope
- aligned strictly with VA COVID-19 National Summary dataset (f6q6-hh5x)
- aggregate counts only; no patient-level lab or encounter data

### dataset_fields
- confirmed_cases_total
- inpatients_total
- icu_total
- ventilator_total
- deaths_total
- recovered_total

### goals
- demonstrate linking aggregate covid-19 counts to mvi identity registry for facility-level attribution
- show yottadb storage of covid-19 summary data alongside mvi identity data
- enable fhir-based reporting using aggregate-level resources

### yottadb_storage_model
- global: ^COVID19("facility",station_number,"metric")=count
- metrics: confirmed, inpatient, icu, ventilator, deaths, recovered
- linkage: station_number correlates with mvi correlation_ids

### covid_to_fhir.mapping
- aggregate counts → FHIR MeasureReport
- facility identifiers → FHIR Organization
- date range → FHIR Period

### yottadb_pipeline
- step_01: ingest covid-19 summary counts into ^COVID19 globals
- step_02: join facility station_number with mvi correlation_ids
- step_03: generate FHIR Organization for each facility
- step_04: generate FHIR MeasureReport for covid-19 metrics
- step_05: validate MeasureReport resources

### octo_sql_overlay
- covid_summary table (facility, confirmed, inpatient, icu, ventilator, deaths, recovered)
- mvi_facility table (station_number, facility_name)
- sql queries for:
  - facility-level covid burden
  - trend analysis across reporting periods

### language_bindings_usage
- python: ingest dataset, populate ^COVID19, generate MeasureReport
- node_js: expose facility-level covid summary API
- golang: batch refresh of covid summary data
- java: analytics dashboards via octo jdbc

### poc_outputs
- covid19_measurereport.json
- covid19_octobase_schema.sql
- covid19_facility_summary.ipynb
- covid19_api_spec.yaml

## Consulting Firms
* https://henryelliott.com/m-mumps/
* https://www.4wtech.com/intersystems-programming

## Corporate Users
* https://hackaday.com/2025/12/03/the-database-powering-americas-hospitals-may-not-be-what-you-expect/

## Developer Relations
* https://opensource.com/health/12/2/join-m-revolution
* https://www.theregister.com/software/2005/12/23/a-nice-case-of-mumps/1324873
* https://arxiv.org/html/2411.14971v1

## Training
* https://learning.intersystems.com/course/view.php?id=28

## Synthetic Data
* https://synthetichealth.github.io/synthea/

## Middleware
* https://pypi.org/project/intersystems-irispython/

## Data Dict
* https://www.4wtech.com/data-dictionary-creation

## Docker
### Commands
`docker pull containers.intersystems.com/intersystems/irishealth-community:2026.2`
### Documentation
* https://github.com/robtweed/mg-showcase
* https://hub.docker.com/r/intersystems/iris-community
* https://docs.intersystems.com/components/csp/docbook/DocBook.UI.Page.cls?KEY=PAGE_containerregistry

## Localhost DB
* https://github.com/chrisemunt/mgsi
* https://sourceforge.net/p/worldvista/news/
* https://github.com/piyushisc/vectorsearchusingiris

## Videos
* https://www.youtube.com/watch?v=HFiaMPXpP9Y
* https://www.youtube.com/watch?v=S1hA_016XEE
* https://www.youtube.com/watch?v=htD-DwXrffI
* https://govciomedia.com/modernizing-data-for-operational-efficiency/

## EWD/QEWD-JSDB
* https://github.com/robtweed/qewd-jsdb
* https://www.npmjs.com/package/qewd-jsdb-piscina
* https://groups.google.com/g/enterprise-web-developer-community/c/b1GHsxUC4Mc
* https://github.com/robtweed/ewdVistATerm

## Fileman/RPMS Documentation
* https://www.hardhats.org/fileman/pm/gfs_frm.htm
* https://tutorials.worldvista.org/open-source-databases-tutorial/FileMan/Overview.html
* https://www.va.gov/vdl/documents/Infrastructure/Fileman/[fm22_2ig.pdf](https://www.va.gov/vdl/documents/Infrastructure/Fileman/fm22_2ig.pdf)
* https://www.hhs.gov/sites/default/files/[pia-ihs-resource-patient-management-system.pdf](https://www.hhs.gov/sites/default/files/pia-ihs-resource-patient-management-system.pdf)
* https://www.hhs.gov/sites/default/files/ihs-ht-mod-legacy-assessment.pdf

##  Documentation
### VISTA
* https://www.vistapedia.net/index.php?title=MUMPS_Overview
* https://vistapedia.net/index.php/MUMPS_FAQ/Version_1.9
* https://vistapedia.net/index.php/M/MUMPS-4b
* https://vistapedia.net/index.php/Mumps_Class_13
* https://support.medsphere.com/ehr/faq/open-vista-quick-reference-guide-tips-and-tricks/

### IHS RPMS
* https://www.ihs.gov/rpms/packagedocs/EHR/bmag0300.193u.pdf
* https://smh101.com/articles/rpms_vista_convergence.html
* https://s3images.coroflot.com/user_files/individual_files/570470_efmkVaQ_qkhgb6dcMRsOxVI2P.pdf
* https://www.ihs.gov/rpms/training/course-materials/?p=rpmstraining\DiabetesManagementSystem\03DMS_SystemOverview.pdf&flname=03DMS_SystemOverview.pdf&download=1

## Data Interchange

### Model Context Protocol
* https://groups.google.com/g/hardhats/c/3vuUvOupkjQ

### Glossaries
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RGOT_complete#RGOT_P

### History
* https://vendorservices.epic.com/Developer/Index
* https://vendorservices.epic.com/FAQ/Index
* https://www.hhs.gov/sites/default/files/[pia-ihs-resource-patient-management-system.pdf](https://www.hhs.gov/sites/default/files/pia-ihs-resource-patient-management-system.pdf)
* https://www.ihs.gov/rpms/applications/
* https://www.ihs.gov/RPMS/
* https://department.va.gov/privacy/wp-content/uploads/sites/5/2024/11/FY25EHRMDHMSMHighAssuranceClinicalApplicationServicesPIA.pdf

### IHE
* https://open.epic.com/interface/IHE

### HL7 V2
* https://open.epic.com/interface/hl7v2
* https://open.epic.com/Identity/HL7v2

### Deduplication
* https://docs.intersystems.com/healthconnectlatest/csp/docbook/DocBook.UI.Page.cls?KEY=HXSDA_CH_SDA
* https://www.intersystems.com/fi/resources/streamline-clinical-workflows-reduce-errors-and-improve-patient-outcomes-with-intersystems-trakcare/

### Security Issues
* https://www.intersystems.com/hs-2023-2-alert-document.pdf
* https://www.lantanagroup.com/tag/trifolia/

### C-CDA
* https://mihin.org/exchange-ccda/
* https://www.leadnorthllc.com/post/ccda-integration-in-iris-healthshare-part-2-demystifying-the-solution
* https://en.wikipedia.org/wiki/Consolidated_Clinical_Document_Architecture
* https://www.hl7.org/cda/us/ccda/
* https://www.lantanagroup.com/transitioning-from-cda-to-fhir/

### X12
* https://github.com/topics/x12

#### Schematron
* https://community.intersystems.com/post/schematron-xml-documents-validation-using-python
* https://www.youtube.com/watch?v=ooppqbvmTFE

##### EDIfecs

###### Transferable Skills
```
Knowledge Area                    Transferability to Edifecs

X12 270/271/276/277/278/834/835   Very High
HL7 v2.x                          Very High
FHIR                              High
XML Schema                        Very High
JSON                              Very High
XPath                             Very High
Schematron                        Moderate-High
EDI validation rules              Very High
Healthcare workflows              Very High
```

### SDA
* https://docs.intersystems.com/healthconnectlatest/csp/docbook/DocBook.UI.Page.cls?KEY=HXSDA_ch_about
* https://community.intersystems.com/post/xml-hl7-fhir-and-v2-conversion
* https://docs.intersystems.com/healthconnectlatest/csp/docbook/DocBook.UI.Page.cls?KEY=HXSDA_ch_sda_custom#HXSDA_sda_custom_extensions

### CDA and SDA
* https://docs.intersystems.com/healthconnectlatest/csp/docbook/DocBook.UI.Page.cls?KEY=HXCDA_ch_cda_sda_annotations
* https://bluebrix.health/blogs/fhir-vs-c-cda-healthcare-leaders-guide-to-modernizing-data-exchange

### HIE
* https://github.com/HIE-DEV/

### Converting to Postgres
* https://wiki.postgresql.org/wiki/Converting_from_other_Databases_to_PostgreSQL

## Articles
* https://www.nextgov.com/modernization/2026/06/ehr-modernization-needs-better-cyber-and-privacy-collaboration-gao-says/413959/
* https://www.intersystems.com/fi/resources/streamline-clinical-workflows-reduce-errors-and-improve-patient-outcomes-with-intersystems-trakcare/
* https://armedia.com/blog/records-management-usps/
* https://fedscoop.com/senators-electronic-health-record-matching/
* https://pmc.ncbi.nlm.nih.gov/articles/PMC11892818/
* https://asapnet.org/wp-content/uploads/2022/03/Project_US_FINAL_Technical_Specification_Version_1.0.pdf
* https://pmc.ncbi.nlm.nih.gov/articles/PMC4400314/
* https://www.federalregister.gov/documents/2014/09/11/2014-21633/2014-edition-release-2-electronic-health-record-ehr-certification-criteria-and-the-onc-hit
* https://www.census.gov/programs-surveys/demographic-surveys/updates/volume8/issue-1.html

## Master Patient Index
* https://www.intersystems.com/use-cases/empi/
* https://docs.intersystems.com/payer/csp/docbook/DocBook.UI.Page.cls?KEY=APayerPAS_submit
* https://www.intersystems.com/streamlining-health-data-integration-fhir.pdf
* https://docs.intersystems.com/irisforhealthlatest/csp/docbook/DocBook.UI.Page.cls?KEY=HXFHIRPROD_transforms

## FHIR Mapping
```
Epic: Patient Identity Matching
  - US-001
  - US-002
  - US-003
  - US-014

Epic: Duplicate Resolution
  - US-004
  - US-005
  - US-006
  - US-007
  - US-013

Epic: Enterprise Identity Management
  - US-008
  - US-009
  - US-012

Epic: Governance and Compliance
  - US-010
  - US-011
  - US-015
```

### Custom Coding
* https://openexchange.intersystems.com/package/POST-HL7-Message-to-REST-API-Endpoint
* https://community.intersystems.com/post/intersystems-programming-contest-ai-agents-fhir

## Date/Time Constructs
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RCOS_VHOROLOG

## Error Codes
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RERR
* https://community.intersystems.com/tags/error-handling

## Vector Lists
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RCOS_FLISTBUILD

## SQL Admin
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RSQL_defaultusernamepassword
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RSQL

## Publishing for Open Exchange and non-Open Exchange
* https://www.youtube.com/watch?v=DBh79bCayh4
* https://www.youtube.com/watch?v=NVEOe-F5O80

## VISTA References
### Relationships
```
@prefix va:  <http://example.org/va#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

va:VistA rdf:type va:ElectronicHealthRecordSystem .

va:ADT rdf:type va:ClinicalAdministrativeModule .
va:PCE rdf:type va:ClinicalDocumentationModule .
va:AICS rdf:type va:DataCollectionSystem .
va:FISMA rdf:type va:SecurityComplianceFramework .

va:ADT va:isModuleOf va:VistA .
va:PCE va:isModuleOf va:VistA .

va:AICS va:feedsDataTo va:PCE .
va:PCE va:storesDataIn va:VistA .
va:ADT va:storesDataIn va:VistA .

va:PCE va:sharesPatientDataWith va:ADT .
va:ADT va:providesEncounterContextFor va:PCE .

va:FISMA va:governsSecurityOf va:VistA .
va:FISMA va:governsSecurityOf va:ADT .
va:FISMA va:governsSecurityOf va:PCE .
va:FISMA va:governsSecurityOf va:AICS .

va:VistA va:containsModule va:ADT .
va:VistA va:containsModule va:PCE .
```

### Glossary

ADT = Admission, Discharge, and Transfer

PCE = Patient Care Encounter

AICS = Automated Information Collection System

FISMA = Federal Information Security Modernization Act (formerly Federal Information Security Management Act)

VistA = Veterans Health Information Systems and Technology Architecture

### IRIS Chrome Extension Architecture
```
.plan

	diagram
		name WindowObjectCentered

		+--------------------------------------+
		|           Global Nodes              |
		+--------------------------------------+
		                |
		                | storedIn
		                v

		+--------------------------------------+
		|        ObjectScript Class           |
		+--------------------------------------+
		                |
		                | serializedAs
		                v

		+--------------------------------------+
		|           JSON Payload              |
		+--------------------------------------+
		                |
		                | hydrates
		                v

		+--------------------------------------+
		|          window.Object              |
		|                                     |
		|           CENTER NODE               |
		+--------------------------------------+
		                |
		                | bindsTo
		                v

		+--------------------------------------+
		|         Framework State             |
		+--------------------------------------+
		                |
		                | rendersInto
		                v

		+--------------------------------------+
		|            DOM Nodes                |
		+--------------------------------------+



	diagram
		name Rotated90Degrees

		+----------+     +----------+     +----------+
		| Global   | --> | ObjectS. | --> | JSON     |
		+----------+     +----------+     +----------+
		                                          |
		                                          |
		                                          v

		+--------------------------------------+
		|          window.Object              |
		|                                     |
		|           CENTER NODE               |
		+--------------------------------------+
		              |              |
		              |              |
		              v              v

		+----------+        +----------------+
		| State    | -----> | DOM Nodes      |
		+----------+        +----------------+



	diagram
		name FullRelationshipMap

		+--------------------------------------+
		|           Global Nodes              |
		+--------------------------------------+
		                 |
		                 v

		+--------------------------------------+
		|        ObjectScript Class           |
		+--------------------------------------+
		         |                    |
		         |                    |
		         v                    v

		+--------------------------------------+
		|             SQL Table               |
		+--------------------------------------+

		+--------------------------------------+
		|           JSON Payload              |
		+--------------------------------------+
		                 |
		                 |
		                 v

		+--------------------------------------+
		|          window.Object              |
		|                                     |
		|  Example: window.Patient            |
		+--------------------------------------+
		     |           |           |
		     |           |           |
		     v           v           v

		+--------------------------------------+
		|         Framework State             |
		+--------------------------------------+

		+--------------------------------------+
		|         Browser Cache               |
		+--------------------------------------+

		+--------------------------------------+
		|        REST Operations              |
		+--------------------------------------+

		     |
		     |
		     v

		+--------------------------------------+
		|            DOM Nodes                |
		+--------------------------------------+



	diagram
		name PropertyLineage

		+--------------------------------------+
		| ^Demo.PatientD(123,"Name")          |
		+--------------------------------------+
		                 |
		                 v

		+--------------------------------------+
		| Demo.Patient.Name                   |
		+--------------------------------------+
		                 |
		                 v

		+--------------------------------------+
		| JSON.name                           |
		+--------------------------------------+
		                 |
		                 v

		+--------------------------------------+
		| window.Patient.name                 |
		|                                     |
		| PRIMARY PROPERTY NODE               |
		+--------------------------------------+
		           |               |
		           |               |
		           v               v

		+--------------------------------------+
		| ReactState.patient.name             |
		+--------------------------------------+

		+--------------------------------------+
		| BrowserCache.patient.name           |
		+--------------------------------------+
		           |
		           v

		+--------------------------------------+
		| <span>Smith</span>                  |
		+--------------------------------------+



	rdf

		window.Patient
			derivedFrom
			Demo.Patient

		window.Patient
			hydratedFrom
			PatientJSON

		window.Patient
			boundTo
			ReactPatientStore

		window.Patient
			cachedIn
			BrowserCache

		window.Patient
			renderedInto
			PatientDOMView

		window.Patient
			updatedBy
			PatientRESTEndpoint

		Demo.Patient
			storedIn
			^Demo.PatientD

		Demo.Patient
			mappedTo
			Demo_Patient

		Demo.Patient
			serializedAs
			PatientJSON

		PatientJSON
			hydrates
			window.Patient

		ReactPatientStore
			renders
			PatientDOMView



	diagram
		name InspectorTraversal

		START

		   |
		   v

		+--------------------------------------+
		|          window.Object              |
		+--------------------------------------+

		   |        |        |        |
		   |        |        |        |
		   v        v        v        v

		JSON     State     DOM     Cache

		   |
		   v

		ObjectScript

		   |
		   +------------+
		                |
		                v

		            SQL

		                |
		                v

		            Global


```

### Keyword Mapping
```
Source Language      Concept               YottaDB                Epic
------------------   -------------------   --------------------   --------------------
JavaScript           debugger              BREAK                 BREAK

Java                 assert                IF 'expr SET         IF 'expr DO ^%ERR
                                           $ECODE=...           (site-specific)

OCaml                raise exception       SET $ECODE=...        SET $ECODE=...
                                                                  or DO ^%ET etc.

XSLT                 xsl:message           WRITE ...             WRITE ...
                                           / SET $ECODE         / SET $ECODE

XSLT                 xsl:fallback          IF/ELSE              IF/ELSE

XSLT                 xsl:apply-templates   DO @handler          DO @handler

XSLT                 xsl:function          $$FUNC(...)          $$FUNC(...)
```

```
JavaScript            MUMPS
eval()                XECUTE (X)
eval                  XECUTE
assert()              $ASSERT (vendor-specific) or IF+error
label: stmt           labels/tags (native language feature)
break                 QUIT
continue              QUIT (from inner block)
goto (none)           GOTO
function()            tag entry point
object property       global node
Map                   global
JSON                  FileMan/global hierarchy
throw                 error trap ($ETRAP)
try/catch             $ETRAP / $ZTRAP
```

## Command Line Programming
### Architecture of a CLI Game
```
Here's a high-level architecture diagram for a terminal Tetris-like game in IRIS ObjectScript, using [] as the visible block representation.

+------------------------------------------------+
|                  CLI TETRIS                    |
|                (IRIS ObjectScript)             |
+------------------------------------------------+
                    |
                    v
+------------------------------------------------+
| Main Loop                                      |
|                                                |
| while gameRunning                              |
|   readInput()                                  |
|   updatePiece()                                |
|   detectCollision()                            |
|   clearLines()                                 |
|   renderBoard()                                |
+------------------------------------------------+
                    |
        +-----------+-----------+
        |                       |
        v                       v
+---------------+      +----------------------+
| Input Handler |      | Gravity Timer        |
|               |      |                      |
| A = left      |      | move piece down      |
| D = right     |      | every N ticks        |
| W = rotate    |      +----------------------+
| S = drop      |
+---------------+
        |
        v
+------------------------------------------------+
| Current Tetromino                              |
|                                                |
|   [][]                                         |
|   [][]                                         |
|                                                |
| stored as local array                          |
| piece(x,y)=1                                   |
+------------------------------------------------+
        |
        v
+------------------------------------------------+
| Collision Engine                               |
|                                                |
| check:                                         |
|   left wall                                    |
|   right wall                                   |
|   floor                                        |
|   existing blocks                              |
+------------------------------------------------+
        |
        v
+------------------------------------------------+
| Board Model                                    |
|                                                |
| board(row,col)=0 or 1                          |
|                                                |
| Example:                                       |
|                                                |
| 20 |[]      [][]      [] []|                   |
| 19 |[][][]  [][]  [][][][]|                   |
| 18 |[][][]  [][]  [][][][]|                   |
+------------------------------------------------+
        |
        v
+------------------------------------------------+
| Optional IRIS Global Storage                   |
|                                                |
| ^Tetris("Board",row,col)=1                     |
| ^Tetris("Score")=1200                          |
| ^Tetris("HighScore")=99999                     |
|                                                |
| enables persistence                            |
+------------------------------------------------+
        |
        v
+------------------------------------------------+
| Renderer                                       |
|                                                |
|  +----------+                                 |
|  |          |                                 |
|  |    []    |                                 |
|  |  [][][]  |                                 |
|  |          |                                 |
|  +----------+                                 |
|                                                |
| print [] for occupied cells                    |
| print two spaces for empty cells               |
+------------------------------------------------+


Example board display:

Score: 012340

+--------------------+
|                    |
|        [][]        |
|      [][][][]      |
|                    |
|                    |
|                    |
|[][][][]            |
|[][][][]      [][]  |
|[][][][]  [][][][]  |
+--------------------+


IRIS-specific storage layout:

^Tetris("Game",gameId,"Board",row,col)
^Tetris("Game",gameId,"Score")
^Tetris("Game",gameId,"Piece","Type")
^Tetris("Game",gameId,"Piece","X")
^Tetris("Game",gameId,"Piece","Y")
^Tetris("HighScore",player)


The interesting IRIS advantage is that the playfield naturally maps to sparse multidimensional globals:

^Board(1,4)=1
^Board(1,5)=1
^Board(2,4)=1
^Board(2,5)=1


which closely resembles the logical structure of a Tetris grid and allows save/resume without any additional serialization layer.
```

#### Design Doc

# Game Design Proposal

## Title

Elektronika 60 Tetris for InterSystems IRIS

## Summary

Recreate the original Elektronika 60 implementation of Tetris as a terminal-native InterSystems IRIS application.

The objective is historical accuracy rather than modernization.

The game will:

* Execute entirely within IRIS.
* Use pure ObjectScript.
* Operate through a terminal interface.
* Avoid bitmap graphics.
* Avoid game engines.
* Avoid browser dependencies.
* Preserve the architecture and constraints of the original Elektronika 60 implementation.

---

## Design Goals

### Primary Goals

* Demonstrate ObjectScript proficiency.
* Demonstrate IRIS global structures.
* Demonstrate terminal device programming.
* Demonstrate game loop architecture.
* Demonstrate coordinate mapping and collision detection.
* Demonstrate deterministic state management.

### Secondary Goals

* Provide a memorable Open Exchange portfolio project.
* Provide a historically interesting software artifact.
* Provide a distributable executable for itch.io.

---

## Historical Constraints

### Preserve Original Characteristics

* Character-cell graphics only.
* No sprite engine.
* No framebuffer.
* No pixel coordinates.
* No bitmap assets.
* No physics engine.
* No external rendering framework.

### Rendering Model

Original architecture:

```text
Game State
    ->
Terminal Output
    ->
Display Hardware
```

Not:

```text
Game State
    ->
Framebuffer
    ->
Renderer
    ->
Display
```

---

## Runtime Architecture

```text
+-------------------+
| Main Loop         |
+-------------------+
          |
          v
+-------------------+
| Input Processing  |
+-------------------+
          |
          v
+-------------------+
| Piece Engine      |
+-------------------+
          |
          v
+-------------------+
| Collision Engine  |
+-------------------+
          |
          v
+-------------------+
| Terminal Driver   |
+-------------------+
```

---

## Class Design

```objectscript
Class Tetris.E60
{

ClassMethod Main()

ClassMethod InitializeGame()

ClassMethod InitializeBoard()

ClassMethod InitializePieces()

ClassMethod MainLoop()

ClassMethod SpawnPiece()

ClassMethod SelectNextPiece()

ClassMethod ReadInput()

ClassMethod MoveLeft()

ClassMethod MoveRight()

ClassMethod Rotate()

ClassMethod SoftDrop()

ClassMethod GravityTick()

ClassMethod CanMove(dx,dy)

ClassMethod CanRotate()

ClassMethod LockPiece()

ClassMethod CheckCompletedRows()

ClassMethod RemoveRow(row)

ClassMethod MoveRowsDown(row)

ClassMethod UpdateScore(lines)

ClassMethod IsGameOver()

ClassMethod Render()

ClassMethod RenderBoard()

ClassMethod RenderPiece()

ClassMethod DrawCharacter(x,y,ch)

ClassMethod ClearCharacter(x,y)

ClassMethod Delay(milliseconds)

}
```

---

## Persistent State

### Board

```objectscript
^Tetris("Board",Y,X)
```

### Active Piece

```objectscript
^Tetris("Current","Type")
^Tetris("Current","Rotation")
^Tetris("Current","X")
^Tetris("Current","Y")
```

### Upcoming Piece

```objectscript
^Tetris("Next")
```

### Score

```objectscript
^Tetris("Score")
```

### Game State

```objectscript
^Tetris("GameOver")
```

---

## Piece Definitions

```objectscript
^Tetris("Piece","I",rotation,index)
^Tetris("Piece","J",rotation,index)
^Tetris("Piece","L",rotation,index)
^Tetris("Piece","O",rotation,index)
^Tetris("Piece","S",rotation,index)
^Tetris("Piece","T",rotation,index)
^Tetris("Piece","Z",rotation,index)
```

Each piece consists of:

* Relative block coordinates.
* Rotation definitions.
* Four occupied cells.

---

## Terminal Driver Layer

### Purpose

Abstract terminal operations from game logic.

### Methods

```objectscript
ClassMethod VT52Cursor(x,y)

ClassMethod VT52PutChar(ch)

ClassMethod VT52ClearScreen()

ClassMethod VT52Beep()
```

### Principle

Gameplay systems shall not manage terminal escape sequences directly.

---

## Coordinate System

### Board Coordinates

Upper-left origin:

```text
0,0
```

Coordinate directions:

```text
X increases right
Y increases downward
```

Example grid:

```text
      X

    0123456789
Y 0 ..........
Y 1 ..........
Y 2 ..........
Y 3 ..........
```

Storage:

```objectscript
^Board(y,x)
```

---

## Piece Coordinate Model

Store only an anchor coordinate.

Example:

```objectscript
CurrentX
CurrentY
Rotation
PieceType
```

T piece:

```text
. X .
X X X
```

Relative coordinates:

```text
( 0,-1)

(-1,0)
( 0,0)
( 1,0)
```

Anchor:

```text
CurrentX = 5
CurrentY = 10
```

Resolved coordinates:

```text
(5,9)

(4,10)
(5,10)
(6,10)
```

---

## Timing Model

### Philosophy

Movement occurs only through discrete state transitions.

### Trigger Sources

```text
1. Gravity timer
2. Move left
3. Move right
4. Rotate
5. Soft drop
```

### Gravity State

```objectscript
^Game("LastTick")
^Game("GravityDelay")
```

Main loop:

```objectscript
While 1 {

    Do ReadKeyboard()

    If ($ZHOROLOG-^Game("LastTick"))'<^Game("GravityDelay") {
        Do MoveTetromino(0,1)
        Set ^Game("LastTick")=$ZHOROLOG
    }

}
```

Concept:

```text
every N milliseconds:

(x,y)
  |
  v
(x,y+1)
```

---

## Movement Algorithm

### Process

```text
Current Position
       |
       v
Generate Candidate Position
       |
       v
Collision Check
       |
       +--> Reject
       |
       +--> Commit
```

### Pseudocode

```objectscript
MoveTetromino(dx,dy)
{
    If '..CanMove(dx,dy) {
        Quit
    }

    Set CurrentX=CurrentX+dx
    Set CurrentY=CurrentY+dy

    Do Render()
}
```

---

## Collision Detection

### Principle

Only occupied blocks are tested.

### Process

```objectscript
For block=1:1:4 {

    Set dx=...
    Set dy=...

    Set testX=CurrentX+dx+MoveDX
    Set testY=CurrentY+dy+MoveDY

}
```

---

## Boundary Detection

Reject movement when:

```objectscript
testX < 0
```

or

```objectscript
testX >= BoardWidth
```

or

```objectscript
testY >= BoardHeight
```

---

## Occupancy Detection

Reject movement when:

```objectscript
$Data(^Board(testY,testX))
```

returns true.

Collision rule:

```text
Any failing block
        ->
Entire move rejected
```

---

## Example: Move Right

Current piece:

```text
....XX....
.....XX...
```

Anchor:

```text
(4,5)
```

Requested move:

```text
dx = 1
dy = 0
```

Candidate coordinates:

```text
(5,5)
(6,5)
(6,6)
(7,6)
```

Validation:

```text
Inside board
AND
Not occupied
```

Move commits only if all blocks pass.

---

## Rotation Detection

### Process

```text
Current Rotation
        |
        v
Next Rotation
        |
        v
Generate Candidate Cells
        |
        v
Boundary Check
        |
        v
Occupancy Check
```

### Pseudocode

```objectscript
CanRotate()
{
    ; calculate next rotation

    ; test all candidate cells

    Quit 1
}
```

---

## Piece Locking

### Condition

Downward movement fails:

```objectscript
CanMove(0,1)=0
```

### Sequence

```text
Collision Below
        |
        v
Lock Piece
        |
        v
Clear Rows
        |
        v
Spawn New Piece
```

### Pseudocode

```objectscript
If '..CanMove(0,1) {

    Do LockPiece()

    Do CheckCompletedRows()

    Do SpawnPiece()

    Quit
}
```

---

## Line Clearing

### Process

```objectscript
CheckCompletedRows()
{
    ; scan from bottom upward

    ; detect full rows

    ; remove rows

    ; collapse board downward

    ; update score
}
```

### Internal Methods

```objectscript
RemoveRow(row)

MoveRowsDown(row)

UpdateScore(lines)
```

---

## Rendering Model

### Board to Terminal Mapping

Board coordinate:

```text
BoardX = 5
BoardY = 10
```

Terminal coordinate:

```text
CursorColumn = LeftMargin + 5

CursorRow = TopMargin + 10
```

Rendering:

```text
Move Cursor
      |
      v
Print Character
```

Example:

```text
cursor(row,column)

print("[]")
```

---

## Character Rendering

### Draw

```objectscript
ClassMethod DrawCharacter(x,y,ch)
{
    ; move cursor

    ; output character
}
```

### Clear

```objectscript
ClassMethod ClearCharacter(x,y)
{
    Do ..DrawCharacter(x,y," ")
}
```

---

## Main Loop

```objectscript
ClassMethod MainLoop()
{
    While ('^Tetris("GameOver")) {

        Do ..ReadInput()

        Do ..GravityTick()

        Do ..Render()

        Do ..Delay(500)
    }
}
```

---

## Open Exchange Positioning

### Audience

```text
InterSystems developers
Architects
Hiring managers
Community members
```

### Demonstrated Skills

* ObjectScript.
* Global design.
* State machines.
* Terminal I/O.
* Data structures.
* Algorithms.
* Coordinate transforms.
* Timing systems.
* Collision systems.

### Portfolio Value

More distinctive than:

```text
Employee CRUD demo
Generic REST service
Simple SQL example
```

Because it visibly demonstrates software engineering rather than business forms.

---

## itch.io Positioning

### Audience

```text
Retro computing enthusiasts
Tetris historians
Programmers
Terminal software enthusiasts
Indie developers
```

### Product Description

```text
A faithful recreation of the original
Elektronika 60 Tetris implemented
entirely in InterSystems IRIS using
pure ObjectScript and terminal graphics.
```

### Differentiators

* Historical accuracy.
* Pure terminal implementation.
* Pure ObjectScript implementation.
* No modern game engine.
* Educational source code.

---

## Strategic Outcome

### Open Exchange

Demonstrates:

```text
I can engineer software in IRIS.
```

### itch.io

Demonstrates:

```text
I can package, document,
market, and distribute software.
```

### Combined Effect

Creates a portfolio artifact that showcases:

* Algorithms.
* Game loop architecture.
* State management.
* ObjectScript expertise.
* IRIS platform knowledge.
* Product packaging and distribution.

The primary value is portfolio differentiation rather than direct game revenue.


### Syntax
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GTER_BATCH
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GTER_INTRO
* https://docs.intersystems.com/latest/csp/docbook/DocBook.UI.Page.cls?KEY=TBAS_Terminal
* https://intersystems-community.github.io/webterminal/#docs
* https://dev.to/intersystems/running-os-level-commands-from-the-intersystems-iris-command-prompt-819
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GTER_SCRIPTS_COMMAND_DESC
* https://openexchange.intersystems.com/package/[iriscmd](https://openexchange.intersystems.com/package/iriscmd)
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RCOS_fzf-100
* https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RCOS_op_pattern

## Semantics
* https://community.intersystems.com/post/beyond-code?searchquery=stackoverflow
* https://community.intersystems.com/post/odbc-error-single-table-no-columns-were-bound-prior-calling-sqlfetch
