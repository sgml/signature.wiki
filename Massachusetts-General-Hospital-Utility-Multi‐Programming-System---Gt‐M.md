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

## Certification Path

https://www.dice.com/jobs/q-epic+cache+ehr

https://www.intersystems.com/knowledge-hub/certification-program/

## Historical Comparison
### Chronicles

* chronicles stores records in master files  
* master files contain items, values, contacts, and time slices  
* chronicles flow is shown through item definitions and rule driven workflows  
* chronicles is used for clinical, billing, and operational data

### Iris

* iris uses globals for persistent storage  
* iris uses objects for structured storage  
* both globals and objects store hierarchical data  
* iris logic runs through routines and class methods  
* iris is used in health, finance, and logistics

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

## Tutorials
* https://www.cs.uni.edu/~okane/source/MUMPS-MDH/[MumpsTutorial.pdf](https://www.cs.uni.edu/~okane/source/MUMPS-MDH/MumpsTutorial.pdf)

## Global Storage for GT.M Migration
```
.plan
----------------------------------------------------------------------
GIT SUBMODULES AS A GT.M‑LIKE GLOBAL STORAGE MODEL
----------------------------------------------------------------------

SECTION: OVERVIEW
----------------------------------------------------------------------

Git submodules, when unlimited in depth and treated as monorepos, form
a persistent, hierarchical, sparse, multidimensional, mutable global
storage system. Gitconfig provides the shared mutable global state.
This combination satisfies nearly all GT.M global properties except
ACID semantics and language‑integrated storage.

----------------------------------------------------------------------

SECTION: GT.M GLOBAL PROPERTIES
----------------------------------------------------------------------

1. Persistence
2. Hierarchical keys
3. Sparse multidimensional associative indexing
4. ACID safety
5. Crash‑safe durability
6. Cross‑process concurrency
7. Language‑integrated storage
8. Mutable global nodes

----------------------------------------------------------------------

SECTION: SYSTEM COMPARISON
----------------------------------------------------------------------

VIMINFO / SHADA
- Persistence: yes
- Hierarchical keys: no
- Sparse arrays: no
- ACID safety: no
- Crash durability: no
- Cross‑process concurrency: no
- Language‑integrated storage: no
- Mutable global nodes: no

GDBM
- Persistence: yes
- Hierarchical keys: no
- Sparse arrays: no
- ACID safety: partial
- Crash durability: partial
- Cross‑process concurrency: no
- Language‑integrated storage: no
- Mutable global nodes: yes

ELISP
- Persistence: partial
- Hierarchical keys: yes
- Sparse arrays: yes
- ACID safety: no
- Crash durability: no
- Cross‑process concurrency: yes
- Language‑integrated storage: yes
- Mutable global nodes: yes

GIT (UNLIMITED SUBMODULES + GITCONFIG)
- Persistence: yes
- Hierarchical keys: yes
- Sparse arrays: yes
- ACID safety: partial
- Crash durability: yes
- Cross‑process concurrency: yes
- Language‑integrated storage: partial
- Mutable global nodes: yes

----------------------------------------------------------------------

SECTION: SUMMARY
----------------------------------------------------------------------

Git, when modeled as unlimited monorepo submodules with gitconfig as
shared mutable global state, satisfies all structural properties of
GT.M globals except ACID semantics and language‑integrated storage.
Elisp remains closest in language‑integrated behavior, but git exceeds
it in durability, persistence, and multidimensional indexing.

----------------------------------------------------------------------

FOOTNOTE: BIGGEST DIFFERENCE BETWEEN GIT SUBMODULES AND HG SUBREPOS
----------------------------------------------------------------------

Git submodules are independent repositories with their own `.git`
directories, allowing arbitrary recursive nesting and multidimensional
associative indexing. Mercurial subrepos are not fully independent:
they are tied to the parent repo’s manifest and lack git’s unlimited
recursive autonomy, making their hierarchy shallower and less flexible.

----------------------------------------------------------------------

.end
```