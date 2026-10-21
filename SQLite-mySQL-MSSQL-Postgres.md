## Triggers vs ORM
## Q: How does each pattern handle enforcement?

### Trigger Pattern
*Enforcement is guaranteed.*  
Logic executes inside the database and cannot be bypassed without elevated DB privileges.

### ORM Anti‑Pattern
*Enforcement is optional.*  
Logic can be bypassed by direct SQL, bulk loads, background jobs, multiple services, or compromised app code.

## Q: How does each pattern handle consistency?

### Trigger Pattern
*Consistency is ACID‑coupled.*  
Logic runs at commit time with the exact snapshot the DB will persist.

### ORM Anti‑Pattern
*Consistency is best‑effort.*  
Logic runs before the write and can be invalidated by concurrent transactions.

## Q: How does each pattern handle data corruption risk?
### Trigger Pattern
*Commit‑time correctness.*  
Invariants are enforced at the only moment that matters: the commit boundary.

### ORM Anti‑Pattern
*Stale‑read corruption.*  
Decisions are made on pre‑commit data that may no longer be valid.

## Q: How does each pattern behave under concurrency?
### Trigger Pattern
*Deterministic and isolated.*  
No race windows, no check‑then‑act gaps, no retry duplication.

### ORM Anti‑Pattern
*Race‑condition factory.*  
Out‑of‑order execution, retries, and stale reads create timing bugs.

## Q: How does each pattern affect operational complexity?
### Trigger Pattern
*Minimal moving parts.*  
The database provides locking, ordering, atomicity, and isolation automatically.

### ORM Anti‑Pattern
*Coordination sprawl.*  
Requires distributed locks, semaphores, idempotency keys, compensating transactions, ordering queues, and reconciliation jobs.

## Q: How does each pattern affect the attack surface?
### Trigger Pattern
*Small, defensible trust boundary.*  
All enforcement is centralized inside the database.

### ORM Anti‑Pattern
*Expanded attack surface.*  
Every service, job, and code path becomes a potential bypass vector.

## Q: How does each pattern impact trust in the data layer?
### Trigger Pattern
*Trust‑preserving.*  
A single, authoritative enforcement point ensures correctness and integrity.

### ORM Anti‑Pattern
*Trust‑eroding.*  
Inconsistent state, corruption, and bypasses undermine confidence in the data.


## Keywords
* https://docs.data.world/documentation/sql/concepts/advanced/WITH.html%20
* https://topanswers.xyz/databases
 
## Canonical Sources

pgpedia.info

postgis.net

postgresql.org

### Vector Search
* https://www.sqliteforum.com/p/sqlite-as-a-vector-database
* https://github.com/asg017/sqlite-vec/
* https://www.tigerdata.com/learn/full-text-search-vs-vector-search
* https://aiindigo.com/blog/bringing-the-model-to-the-data-a-deep-dive-into-postgresml-in-2026
* https://7wdata.be/tool/postgresml/
* https://stackoverflow.com/questions/55209116/indexing-dbpedia-datasets-onto-elasticsearch
* https://neo4j.com/blog/knowledge-graph/knowledge-graph-search-elasticsearch-neo4j/
* https://project-a.github.io/on-site-search-design-patterns-for-e-commerce/

## SQLite Adapter

| Component              | Role in Adapter Pattern                          | Loop-Free Benefit                                                  |
|------------------------|--------------------------------------------------|--------------------------------------------------------------------|
| **SQLite DB**          | Target interface (uniform queryable structure)   | Declarative access replaces imperative iteration                   |
| **SQL Queries**        | Adapted operations (SELECT, JOIN, etc.)          | Express logic without loops; engine handles traversal              |
| **Language Bindings**  | Adapters (Python, Go, Rust, etc.)                | Abstracts away iteration; exposes query results as native types    |
| **Schema Design**      | Interface contract                              | Enforces structure; avoids ad hoc traversal                        |
| **Views & Indexes**    | Optimization overlays                            | Precomputed logic paths; avoids recomputation via loops            |

## UUIDs
* https://sqlite.org/forum/search?s=meta+uuid

## Unicode and ASCII
```
databases_supporting_u_and_char39:
  postgresql:
    supports_U&: true
    supports_CHAR39: true
    notes: "Fully supports Unicode escapes (U&'It\u0027s a great day!') and ASCII escapes (CHAR(39))."

  ibm_db2:
    supports_U&: true
    supports_CHAR39: true
    notes: "Supports both U& Unicode escapes and CHAR(39) for single quote handling."

  teradata:
    supports_U&: true
    supports_CHAR39: true
    notes: "Provides native Unicode shorthand notation and ASCII character escapes."
```

## Fuzzy Matching
* https://www.postgresql.org/docs/current/fuzzystrmatch.html
* https://www.sqlite.org/afl/doc/trunk/README.md

## Date Diffing
* https://www.geeksforgeeks.org/postgresql-datediff-function/
* https://docs.getdbt.com/blog/datediff-sql-love-letter

## SQLite
### Design
```
+-----------------------------+
|      📄 HTML FORM          |
|-----------------------------|
|  Name:  [__________]        |
|  Email: [__________]        |
|  File:  [ Choose File ]     |
|                             |
|  [ Send to Server 📨 ]      |
+-----------------------------+

        |
        v
+-----------------------------+
|     🖥️ SERVER RECEIVES      |
|-----------------------------|
|  ✅ Save name & email to    |
|     SQLite database 🗃️      |
|  ✅ Send email to someone   |
|     using SMTP 📬           |
|  ✅ Upload file to FTP 📤   |
+-----------------------------+

        |
        v
+-----------------------------+
|     🎉 All Done!            |
|-----------------------------|
|  Your file is uploaded      |
|  Your email is sent         |
|  Your info is saved safely  |
+-----------------------------+
```

### Static Site Search
- **Lunr.js**: "Simple & Fast Client-Side Search"
- **Jekyll Search**: "Static Site Search for Jekyll"
- **Hugo-Lunr**: "Prebuilt Search for Hugo Sites"

### Embedded Search in Apps
- **SQLite Full-Text Search (FTS5)**: "Local Search Engine for Mobile Apps"
- **MeiliSearch**: "High-Speed Search API for Apps"
- **Typesense**: "Lightning-Fast Search for Mobile & Web"

### Help and Best Practices
* https://the-pi-guy.com/blog/implementing_user_authentication_and_authorization_in_sqlite_applications/
* https://sqlite.org/test-dbs/help
* https://www.tutorialpedia.org/blog/setting-sqlite-temp-store-directory/

## Postgres
### REST API
* https://sourceforge.net/projects/postgrest.mirror/

### libpq
* https://www.postgresql.org/docs/current/libpq.html

### Templates
* https://news.ycombinator.com/item?id=23781786
## Physical vs Logical
* https://supabase.com/blog/postgresql-physical-logical-backups
 
### MTLS
* https://smallstep.com/hello-mtls/doc/server/postgresql
* https://www.postgresql.org/docs/current/ssl-tcp.html

### Release Notes
* https://www.postgresql.org/docs/release/14.0/
* https://www.postgresql.org/docs/release/15.0/
* https://www.postgresql.org/docs/release/16.0/

### Extensions
* https://wiki.postgresql.org/wiki/Extensions
* https://wiki.postgresql.org/wiki/Building_and_Installing_PostgreSQL_Extension_Modules
* https://www.postgresql.org/docs/current/extend-pgxs.html

### Syntax
* https://www.postgresql.org/docs/current/sql-syntax-lexical.html
* https://wiki.postgresql.org/images/2/26/Useful_yet_frequently_omitted_extensions.pdf

### Design
* https://wiki.postgresql.org/images/9/91/Pguswest2008hnd.pdf
* https://wiki.postgresql.org/images/6/64/Fosdem20150130PostgresqlTemporal.pdf
* https://wiki.postgresql.org/images/2/24/Achieving_PCI_Compliace_PgConfNYC2014.pdf

### Maintenance
* https://wiki.postgresql.org/images/f/fd/Upgrade.pdf
* https://wiki.postgresql.org/images/b/b5/Groth_scale12x_autovacuum.pdf
* https://wiki.postgresql.org/images/e/e4/5.pdf
* https://wiki.postgresql.org/images/b/b8/Postgres_on_OpenStack.pdf

#### PostgREST
```
Approach:
  1. Using PostgREST:
     - Converts PostgreSQL into a RESTful API.
     - Automatically generates endpoints based on database schema.
     - Supports authentication, role-based access, and query filtering.
     - Example: `postgrest postgres://user:password@host:port/dbname`

  2. Direct SQL Execution via HTTP:
     - Use PostgreSQL’s built-in `pg_http` extension to handle HTTP requests.
     - Allows executing SQL queries directly via HTTP.
     - Example: `SELECT * FROM pg_http_get('https://api.example.com/data');`

  3. JSONB-Based API:
     - Store structured JSON data in PostgreSQL using `JSONB`.
     - Query JSON data efficiently with `jsonb_path_query()`.
     - Example: `SELECT jsonb_path_query(data, '$.users[*].name') FROM api_store;`

  4. PL/pgSQL Functions as API Handlers:
     - Define stored procedures that act as API endpoints.
     - Example: `CREATE FUNCTION get_user(id INT) RETURNS JSON AS $$ SELECT row_to_json(u) FROM users u WHERE u.id = id $$ LANGUAGE SQL;`

  5. WebSockets via PostgreSQL LISTEN/NOTIFY:
     - Use PostgreSQL events pub/sub system for real-time updates.
     - Example: `LISTEN new_event; NOTIFY new_event, 'New data available';`
```

#### Pros/Cons
* https://www.reddit.com/r/PostgreSQL/comments/1j73ynx/using_postgrest_what_would_you_improve_in_this/
* https://www.reddit.com/r/ExperiencedDevs/comments/1jgix2f/been_using_postgres_my_entire_career_what_am_i/

### PostgresML
* https://github.com/postgresml/postgresml
* https://www.reddit.com/r/mlops/comments/1kw870a/postgresml_on_gke_unlocking_deployment_for_ml/
 
### Self-Joins
* https://www.atlassian.com/data/sql/how-to-find-duplicate-values-in-a-sql-table
* https://www.datacamp.com/tutorial/sql-remove-duplicates
* https://brickhouseconfessions.wordpress.com/2013/03/05/use-collect-to-avoid-the-self-join/

### Functions
* https://www.slingacademy.com/article/ways-to-fix-postgresql-invalid-datetime-format-error/
* https://www.2ndquadrant.com/en/blog/postgresql-anti-patterns-unnecessary-jsonhstore-dynamic-columns/

### JSON/JSONB/HBase/XML
* https://stackoverflow.com/questions/38142623/how-to-convert-a-xml-into-jsonb-within-postgres
* https://news.ycombinator.com/item?id=12408634
* https://community.cloudera.com/t5/Support-Questions/How-to-put-Json-data-as-a-Json-format-in-HBase/td-p/196339
* https://www.citusdata.com/blog/2016/07/14/choosing-nosql-hstore-json-jsonb/
### Reliability
* https://aws.amazon.com/blogs/database/determining-the-optimal-value-for-shared_buffers-using-the-pg_buffercache-extension-in-postgresql/
* https://www.postgresql.org/docs/current/wal-reliability.html
* https://wiki.postgresql.org/wiki/Operations_cheat_sheet
### Password Encryption
* https://www.postgresql.org/docs/current/pgcrypto.html
* https://aws.amazon.com/blogs/database/scram-authentication-in-rds-for-postgresql-13/
* https://www.percona.com/blog/postgresql-14-and-recent-scram-authentication-changes-should-i-migrate-to-scram/
### testgres
* https://postgrespro.github.io/testgres/
* https://pypi.org/project/testgres/
### Backup Verification
* https://www.postgresql.org/docs/current/app-pgverifybackup.html
* https://www.dbi-services.com/blog/postgresql-18-verify-tar-format-and-compressed-backups/
### Psql
* https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html
* https://docs.digitalocean.com/products/databases/postgresql/how-to/migrate/
* https://www.pgadmin.org/docs/pgadmin4/development/psql_tool.html
* https://www.manniwood.com/2005_01_01/best_way_to_execute_sql_scripts_using_psql.html
* https://www.postgresql.org/docs/current/backup-dump.html
* https://www.postgresql.org/docs/current/app-psql.html
* https://cloud.ibm.com/docs/databases-for-postgresql?topic=databases-for-postgresql-connecting-psql
* https://severalnines.com/blog/backup-postgresql-using-pgdump-and-pgdumpall/

### pgModeler
* https://pgmodeler.io
* https://github.com/pgmodeler/pgmodeler
* https://severalnines.com/blog/overview-pgmodeler-postgresql/

### Migration and Restoring
* https://github.com/dolthub/pg2mysql
* https://www.convert-in.com/docs/misc/best_practices
* https://www.thenile.dev/blog/drop-column
* https://stackoverflow.com/questions/23693873/how-to-copy-structure-of-one-table-to-another-with-foreign-key-constraints-in-ps
* https://news.ycombinator.com/item?id=41877487
* https://repost.aws/knowledge-center/dms-migrate-database-objects
* https://deepbluecap.com/postgresql-logical-replication-and-foreign-key-constraints/
* https://airbyte.com/data-engineering-resources/postgres-import-dump
* https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Troubleshooting.html
* https://dba.stackexchange.com/questions/118117/restoring-from-pg-dump-with-foreign-key-constraints
* https://www.linkedin.com/pulse/how-use-pgrestore-nikolay-samokhvalov-ruzec/


### pg_dump / pg_restore

#### Change Data Capture
* Manually replicate schema: Use SCT, pg_dump --schema-only, or equivalent.
* Copy procedural code (if needed): Functions, triggers, SPs via separate scripting.
* Use DMS to migrate data: Configure endpoints, replication task, mapping rules.

#### Table of Contents Creation, Editing, and Reuse
```
import re
import subprocess

class PgRestoreManager:
    def __init__(self, dump_file, database, regex_pattern):
        self.dump_file = dump_file
        self.database = database
        self.regex_pattern = re.compile(regex_pattern, re.IGNORECASE)
        self.toc_file = "toc.txt"
        self.filtered_toc_file = "filtered_toc.txt"

    def generate_toc(self):
        """Creates a table of contents from the dump file."""
        subprocess.run(["pg_restore", "-l", self.dump_file], stdout=open(self.toc_file, "w"))

    def filter_toc(self):
        """Edits the TOC file, removing lines matching the regex pattern."""
        with open(self.toc_file, "r") as infile, open(self.filtered_toc_file, "w") as outfile:
            for line in infile:
                if not self.regex_pattern.search(line):
                    outfile.write(line)

    def restore_filtered(self):
        """Restores only the remaining tables from the modified TOC file."""
        subprocess.run(["pg_restore", "-L", self.filtered_toc_file, "-d", self.database, self.dump_file])

    def execute(self):
        """Runs all steps sequentially."""
        self.generate_toc()
        self.filter_toc()
        self.restore_filtered()

# Example Usage
if __name__ == "__main__":
    manager = PgRestoreManager(
        dump_file="my_dump_file.dump",
        database="my_database",
        regex_pattern=r"unwanted_table_name"
    )
    manager.execute()
```

#### Decoupling from RDS
```
pg_dump_exclusion:
  methods:
    - name: "Exclude Event Triggers"
      command: "pg_dump --no-event-triggers -U postgres -d mydb > dump.sql"
      description: "Prevents event triggers from being included in the dump."
      postgres_version: "PostgreSQL 17+"
    
    - name: "Exclude RDSAdmin Schema"
      command: "pg_dump --exclude-schema=rdsadmin -U postgres -d mydb > dump.sql"
      description: "Excludes objects within the Amazon RDS-managed 'rdsadmin' schema."
    
    - name: "Filter TOC Entries During Restore"
      command: "pg_restore -L <(pg_restore -l dump.sql | grep -v 'EVENT TRIGGER' | grep -v 'rdsadmin') -U postgres -d newdb"
      description: "Filters out event triggers and 'rdsadmin' schema references during restoration."
    
  additional_resources:
    - name: "PostgreSQL pg_dump Documentation"
      url: "https://www.postgresql.org/docs/current/app-pgdump.html"
```
#### Best Practices
```
Safe Subsetting Strategies:
  1. Use `pg_dump` with selective table exports:
     - `pg_dump -d originaldb -t table1 -t table2 -f subset.dump`
     - Dumps only specified tables instead of the full database.

  2. Restore only selected tables:
     - `pg_restore -d newdb --data-only subset.dump`
     - Ensures only data is restored without modifying schema.

  3. Use `pgsubset` for controlled subsetting:
     - A tool designed for making a consistent copy of a subset of a database.
     - Supports row filtering and data transformation to redact sensitive data.
     - More details [here](https://github.com/jackc/pgsubset).

  4. Create a new database using a template:
     - `createdb newdb -T originaldb`
     - Copies the structure but requires ensuring the original database is idle.

  5. Use `COPY` for manual extraction:
     - `COPY table1 TO 'table1.csv' WITH CSV HEADER;`
     - Allows exporting specific tables and re-importing them selectively.

  6. Apply row-level filtering:
     - `pg_dump -d originaldb --where="created_at > '2024-01-01'" -f filtered.dump`
     - Ensures only relevant rows are included in the subset.
```

#### Process
```
migration_workflow:
  - step: "Perform Initial Migration"
    actions:
      - name: "Export Schema and Data"
        tool: "pg_dump"
        command: "pg_dump -h source-db.example.com -U source_user -d source_db > dump.sql"
        description: "Use pg_dump to export schema and data from the source database."
      - name: "Import Schema and Data"
        tool: "pg_restore"
        command: "pg_restore -h target-db.example.com -U target_user -d target_db < dump.sql"
        description: "Use pg_restore to import the dump into the target database."

  - step: "Set Up AWS DMS for Continuous Replication"
    actions:
      - name: "Create Replication Instance"
        tool: "AWS DMS"
        api_call: "create_replication_instance"
        description: "Set up a replication instance using AWS DMS."
      - name: "Create Source Endpoint"
        tool: "AWS DMS"
        api_call: "create_endpoint"
        description: "Define the source database endpoint in AWS DMS."
      - name: "Create Target Endpoint"
        tool: "AWS DMS"
        api_call: "create_endpoint"
        description: "Define the target database endpoint in AWS DMS."
      - name: "Configure Replication Task"
        tool: "AWS DMS"
        api_call: "create_replication_task"
        description: "Set up a replication task in AWS DMS for Change Data Capture (CDC)."
      - name: "Start Replication Task"
        tool: "AWS DMS"
        api_call: "start_replication_task"
        description: "Start the DMS task to replicate changes continuously."

  - step: "Monitor and Validate Migration"
    actions:
      - name: "Monitor Task Progress"
        tool: "AWS DMS"
        api_call: "describe_replication_tasks"
        description: "Use AWS DMS to monitor the status of the migration task."
      - name: "Validate Target Database"
        tool: "Manual Testing"
        description: "Ensure data and schema consistency in the target database."
```

* https://gist.github.com/valferon/4d6ebfa8a7f3d4e84085183609d10f14?permalink_comment_id=3939020
* https://www.postgresqltutorial.com/postgresql-administration/postgresql-backup-database/
* https://severalnines.com/blog/backup-postgresql-using-pgdump-and-pgdumpall/
* https://linux.die.net/man/1/pg_dump
* https://www.postgresql.org/docs/current/app-pgrestore.html
* https://guillaume-martin.github.io/postgresql-backup.html
* https://simplebackups.com/blog/postgresql-pgdump-and-pgrestore-guide-examples/
* https://mr-khan.gitlab.io/postgresql/2018/05/02/database-backup-restore-postgresql.html
### Host-Based Authentication (hba)
* https://www.postgresql.org/docs/current/auth-pg-hba-conf.html
* https://www.postgresql.org/docs/9.1/auth-methods.html
* https://docs.digitalocean.com/products/databases/postgresql/how-to/migrate/
* https://stackoverflow.com/questions/18664074/getting-error-peer-authentication-failed-for-user-postgres-when-trying-to-ge
* https://stackoverflow.com/questions/10845998/i-forgot-the-password-i-entered-during-postgresql-installation
### postgresql.conf
* https://wiki.postgresql.org/images/5/59/FlexiblePostgreSQLConfiguration.pdf
* https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server
### PostGIS
* http://www.postgis.us/chapters
* https://www.youtube.com/watch?v=xnF0PqMB3cI
### GUIs
* https://hasura.io/blog/building-a-ui-for-postgresql-database-migrations/
* https://spin.atomicobject.com/2019/03/26/postgresql-database-client/
### RegExp
<pre>
# UUID4 RegExp: wrap with paren on the outside to deferences the first index. Indices start at one

(REGEXP_MATCH(foo, '[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}'))[1] 
</pre>

### Copying tables from one database to another
```
import os

# Define the table name to be copied and the source/target databases
table_name = 'your_table_name'
source_db = 'foo'
target_db = 'bar'

# Define the SQL commands
sql_commands = f"""
\\c {source_db}
COPY {table_name} TO STDOUT WITH CSV HEADER;

\\c {target_db}
COPY {table_name} FROM STDIN WITH CSV HEADER;
"""

# Write the SQL commands to a file
with open('pgplsql.sql', 'w') as file:
    file.write(sql_commands)

# Execute the SQL file as a separate process
os.system('psql -f pgplsql.sql')
```

### Splitting DataBase Tables
```
steps:
  - step: Create a Partitioned Table
    details: >
      First, create a partitioned table that will be split by month. 
      You can use **range partitioning** based on a date column.
    code: |
      CREATE TABLE sales (
          id SERIAL PRIMARY KEY,
          sale_date DATE NOT NULL,
          amount NUMERIC(10, 2) NOT NULL
      ) PARTITION BY RANGE (sale_date);
  - step: Create Partitions for Each Month
    details: >
      Next, create partitions for each month. You can automate this process using a function.
    code: |
      CREATE OR REPLACE FUNCTION create_monthly_partitions() RETURNS VOID AS $$
      DECLARE
          month_start DATE;
          month_end DATE;
      BEGIN
          month_start := DATE_TRUNC('month', CURRENT_DATE);
          month_end := month_start + INTERVAL '1 MONTH' - INTERVAL '1 DAY';

          EXECUTE 'CREATE TABLE sales_' || TO_CHAR(month_start, 'YYYY_MM') || ' PARTITION OF sales FOR VALUES FROM (''' || month_start || ''') TO (''' || month_end || ''')';
      END;
      $$ LANGUAGE plpgsql;
  - step: Schedule the Function to Run Monthly
    details: >
      You can use a **cron job** or a **scheduler** like pg_cron to run this function at the start of each month.
  - step: Create a New Database at the Start of Each Month
    details: >
      To create a new database at the start of each month, you can use a similar approach with a function and a trigger.
    code: |
      CREATE OR REPLACE FUNCTION create_new_database() RETURNS VOID AS $$
      BEGIN
          EXECUTE 'CREATE DATABASE db_' || TO_CHAR(CURRENT_DATE, 'YYYY_MM');
      END;
      $$ LANGUAGE plpgsql;

      CREATE OR REPLACE FUNCTION create_database_trigger() RETURNS TRIGGER AS $$
      BEGIN
          IF (NEW.sale_date IS NOT NULL) THEN
              PERFORM create_new_database();
          END IF;
          RETURN NEW;
      END;
      $$ LANGUAGE plpgsql;

      CREATE TRIGGER create_database_trigger
      AFTER INSERT ON sales
      FOR EACH ROW EXECUTE FUNCTION create_database_trigger();
  - step: Schedule the Trigger Function
    details: >
      You can also schedule the trigger function to run at the start of each month using a scheduler.
  - summary: >
      By following these steps, you can automate the process of splitting your table into monthly partitions and creating a new database at the start of each month. This approach ensures that your data is organized efficiently and that new databases are created regularly.
```

## ANSI SQL
* https://www.oreilly.com/library/view/sql-in-a/9780596155322/ch04s01s01.html
* https://modern-sql.com/blog/2017-06/whats-new-in-sql-2016
* https://cs.ulb.ac.be/public/_media/teaching/infoh415/tempfeaturessql2011.pdf
* https://www.oracle.com/technetwork/database/database-technologies/rdb/0307-sql1999-130211.pdf
* https://crate.io/docs/sql-99/en/latest/chapters/01.html
* https://stackoverflow.com/questions/1599050/will-ansi-join-vs-non-ansi-join-queries-perform-differently
* https://www.databasejournal.com/features/mysql/querying-multiple-mysql-tables.html
* https://dba.stackexchange.com/questions/212200/how-do-i-do-a-join-in-ansi-sql-89-syntax
* https://en.wikibooks.org/wiki/SQL_Dialects_Reference/Print_version
* https://dveeden.github.io/modern-sql-in-mysql/
* http://metadata-standards.org/Document-library/Documents-by-number/WG2-N1501-N1550/WG2_N1536_koa046-Temporal-features-in-SQL-standard.pdf
* http://www.redbooks.ibm.com/redbooks/pdfs/sg247847.pdf
* https://archive.org/stream/DiscoveringSQLAHandsOnGuideForBeginners/Kriegel_Alex_-_Discovering_SQL_A_Hands-On_Guide_for_Beginners_djvu.txt


## Triggers

### Pros and Cons
```
validation_methods:
  postgres_trigger:
    description: "Enforces JSON schema validation via a PostgreSQL trigger function before INSERT/UPDATE operations at the database level."
    pros:
      - "Centralized Data Integrity: All data, regardless of the source, is uniformly validated."
      - "Last Line of Defense: Prevents invalid data from ever being stored in the database."
      - "Uniform Enforcement: Every application or interface writing to the database is subject to the same validation rules."
    cons:
      - "Maintenance Overhead: Changing validation rules requires modifying database trigger code, which can be less accessible."
      - "Limited Flexibility: Hard to implement complex, context-dependent business logic directly in SQL/PLpgSQL."
      - "User Experience: Errors raised by triggers often result in technical error messages that are not user-friendly."
      - "Debugging Complexity: Triggers can obscure the source of errors, making troubleshooting more challenging."

  middleware_pydantic:
    description: "Uses middleware (e.g., with Pydantic) to validate data before it reaches the database."
    pros:
      - "Developer-Friendly: Provides clear, human-readable error messages and leverages type annotations."
      - "Early Error Catching: Data is validated before any database transaction, reducing unnecessary database operations."
      - "Flexibility and Context: Allows for dynamic, complex validation logic based on context and business rules."
      - "Integration with Business Logic: Validation is integrated with other application processes in one place."
    cons:
      - "Not Foolproof: If data bypasses the middleware (e.g., via direct database access), invalid data might get stored."
      - "Duplication Risk: Maintaining synchronization between middleware and database validations can be challenging."
      - "Single Point of Entry: Only effective if every write operation is funneled through the middleware."

  client_side_vue:
    description: "Performs validation on the client side using a Vue mixin to provide real-time feedback and improve the user experience."
    pros:
      - "Immediate Feedback: Users receive direct, on-the-fly notifications for errors, which enhances usability."
      - "Reduced Server Load: Filters out obvious invalid data before sending requests to the server."
      - "Seamless Integration: Easily tied into UI components to enforce aesthetic and interaction standards."
    cons:
      - "Security Limitations: Client-side code can be bypassed or manipulated; it should never be the sole layer of validation."
      - "Duplication of Logic: Maintaining consistent validation rules across client, server, and database can be complex."
      - "Inconsistency Risks: It is challenging to ensure that client-side validations perfectly mirror backend logic."
      - "Limited Scope: Focuses on user experience rather than acting as a robust safeguard for data integrity."
```

#### Summary:
* A hybrid approach is often recommended where client-side
* validation improves usability, middleware like Pydantic ensures clarity
* in business logic and early error detection, and database triggers
* act as the ultimate fail-safe for data integrity.

### Comparison

* https://www.codeproject.com/articles/621532/comparison-of-triggers-in-ms-sql-and-oracle
* https://stackoverflow.com/questions/10167346/row-level-trigger-vs-statement-level-trigger

### Caveats
The return value of a row-level trigger fired AFTER or a statement-level trigger fired BEFORE or AFTER is always ignored; it might as well be null. However, any of these types of triggers might still abort the entire operation by raising an error.

<pre>


This example trigger ensures that any time a row is inserted or updated in the table, the current user name and time are stamped into the row. And it checks that an employee's name is given and that the salary is a positive value.

CREATE TABLE emp (
    empname           text,
    salary            integer,
    last_date         timestamp,
    last_user         text
);

CREATE FUNCTION emp_stamp() RETURNS trigger AS $emp_stamp$
    BEGIN
        -- Check that empname and salary are given
        IF NEW.empname IS NULL THEN
            RAISE EXCEPTION 'empname cannot be null';
        END IF;
        IF NEW.salary IS NULL THEN
            RAISE EXCEPTION '% cannot have null salary', NEW.empname;
        END IF;

        -- Who works for us when they must pay for it?
        IF NEW.salary < 0 THEN
            RAISE EXCEPTION '% cannot have a negative salary', NEW.empname;
        END IF;

        -- Remember who changed the payroll when
        NEW.last_date := current_timestamp;
        NEW.last_user := current_user;
        RETURN NEW;
    END;
$emp_stamp$ LANGUAGE plpgsql;

CREATE TRIGGER emp_stamp BEFORE INSERT OR UPDATE ON emp
    FOR EACH ROW EXECUTE FUNCTION emp_stamp();
</pre>

>Statement-level BEFORE triggers naturally fire before the statement starts to do anything, while statement-level AFTER triggers fire at the very end of the statement. These types of triggers may be defined on tables, views, or foreign tables. Row-level BEFORE triggers fire immediately before a particular row is operated on, while row-level AFTER triggers fire at the end of the statement (but before any statement-level AFTER triggers). These types of triggers may only be defined on tables and foreign tables, not views. INSTEAD OF triggers may only be defined on views, and only at row level; they fire immediately as each row in the view is identified as needing to be operated on.

>The execution of an AFTER trigger can be deferred to the end of the transaction, rather than the end of the statement, if it was defined as a constraint trigger. In all cases, a trigger is executed as part of the same transaction as the statement that triggered it, so if either the statement or the trigger causes an error, the effects of both will be rolled back.

## Trigger Code Generation
```
trigger_abstraction_strategy:
  goal: "Cross-database trigger logic using SQL DSL + Adapter Pattern"
  components:
    - TriggerDSL:
        description: >
          A declarative interface to define trigger behavior in a neutral format.
        example:
          on_event: INSERT
          table: users
          condition: "NEW.email IS NOT NULL"
          action:
            - log: "User created with email"
            - call_function: "notify_admin"

    - AdapterPattern:
        description: >
          Each RDBMS (PostgreSQL, MySQL, SQL Server) has its own adapter that translates the DSL into native SQL.
        adapters:
          - PostgresAdapter:
              generates: PL/pgSQL trigger + function
          - MySQLAdapter:
              generates: SQL trigger with BEGIN...END block
          - SQLServerAdapter:
              generates: T-SQL trigger with inserted/deleted pseudo-tables

    - DSL_Engine:
        description: >
          Core engine that parses DSL and delegates to the appropriate adapter based on target DB.
        features:
          - Syntax validation
          - Adapter dispatch
          - Optional dry-run for previewing SQL

  benefits:
    - Write-once trigger logic
    - Centralized business rules
    - Easier testing and CI/CD integration

  tradeoffs:
    - Requires custom tooling or framework
    - Limited to common trigger features across RDBMS
    - May not support advanced DB-specific features (e.g., INSTEAD OF triggers)

  real_world_tools:
    - jOOQ (Java DSL for SQL, can be extended for triggers)
    - Knex.js (JS query builder with plugin potential)
    - SQLAlchemy (Python ORM with event hooks)
    - Prisma (JS/TS ORM with middleware, not native triggers)
```

## Lock Checking Table
```
-- PostgreSQL - Check for blocking queries
SELECT 
    blocked_locks.pid AS blocked_pid,
    blocked_activity.usename AS blocked_user,
    blocking_locks.pid AS blocking_pid,
    blocking_activity.usename AS blocking_user,
    blocked_activity.query AS blocked_statement,
    blocking_activity.query AS blocking_statement
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype
    AND blocking_locks.database IS NOT DISTINCT FROM blocked_locks.database
    AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
    AND blocking_locks.pid != blocked_locks.pid
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted;
```

## Permission Checking Table
### Trigger
```
CREATE TRIGGER authorize_access
BEFORE INSERT OR UPDATE ON sensitive_table
FOR EACH ROW
BEGIN
    IF NOT (SELECT user_id FROM user_permissions WHERE user_id = NEW.user_id AND object_id = NEW.object_id) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Unauthorized access';
    END IF;
END;
```

### Procedure
```
CREATE PROCEDURE authorize_access(IN user_id INT, IN object_id INT)
BEGIN
    IF NOT (SELECT user_id FROM user_permissions WHERE user_id = user_id AND object_id = object_id) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Unauthorized access';
    END IF;
END;
```

## SQLAlchemy
* sqlalchemy limit import offset site:gist.github.com
* https://github.com/search?q=op+%22return_type%3DString%22+language%3APython+path%3Atest+sqlalchemy&type=code
* https://github.com/sqlalchemy/sqlalchemy/wiki/UsageRecipes
* https://github.com/sqlalchemy/sqlalchemy/wiki/Views
* https://docs.sqlalchemy.org/en/13/orm/tutorial.html#common-filter-operators
* https://docs.sqlalchemy.org/en/13/glossary.html
* https://stackoverflow.com/questions/8603088/sqlalchemy-in-clause
* https://stackoverflow.com/questions/29974143/python-sqlalchemy-and-postgres-how-to-query-a-json-element/29975187
* https://kite.com/python/docs/sqlalchemy.engine.ResultProxy.fetchone
* https://hackersandslackers.com/sqlalchemy-data-models/
* https://docs.sqlalchemy.org/en/13/core/connections.html?highlight=dispose#sqlalchemy.engine.Engine.dispose
* https://docs.sqlalchemy.org/en/13/core/events.html?highlight=dispose#sqlalchemy.events.ConnectionEvents.engine_disposed
* https://lucumr.pocoo.org/2011/7/19/sqlachemy-and-you/
* https://overiq.com/sqlalchemy-101/crud-using-sqlalchemy-orm/
* https://stackoverflow.com/questions/43128475/generate-schema-sql-with-sqlalchemy
* https://docs.sqlalchemy.org/en/13/orm/examples.html#extending-the-orm
* https://capnfabs.net/posts/sqlalchemy-connection-management/
* https://docs.sqlalchemy.org/en/13/orm/persistence_techniques.html
* https://dev.to/zchtodd/sqlalchemy-performance-anti-patterns-and-their-fixes-4bmm
* https://stackoverflow.com/questions/15750557/sqlalchemy-why-create-a-sessionmaker-before-assign-it-to-a-session-object
* https://github.com/ChrisCummins/format/blob/master/labm8/py/sqlutil.py
* https://github.com/Luidiblu/stock-api/blob/master/stock_api/database/__init__.py
* https://github.com/ppaskowsky/linuxtorrents/blob/master/main.py
* https://github.com/crazyguitar/pysheeet/blob/master/docs/notes/python-sqlalchemy.rst
* https://www.compose.com/articles/using-postgresql-through-sqlalchemy/
* https://www.tutorialspoint.com/sqlalchemy/sqlalchemy_dialects.htm
* https://docs.sqlalchemy.org/en/13/errors.html
* https://docs.sqlalchemy.org/en/13/orm/session_state_management.html
* https://www.pythoncentral.io/understanding-python-sqlalchemy-session/
* http://newcoder.io/scrape/part-3/
* https://overiq.com/sqlalchemy-101/installing-sqlalchemy-and-connecting-to-database/
* https://blog.theodo.com/2017/03/developping-a-flask-web-app-with-a-postresql-database-making-all-the-possible-errors/
* https://flask-sqlalchemy.palletsprojects.com/en/2.x/config/
* https://www.tutorialspoint.com/sqlalchemy/sqlalchemy_dialects.htm

## Postgres
* https://github.com/citusdata/pg_cron
* https://github.com/search?q=%22func.jsonb_set%22&type=code
* https://www.crunchydata.com/blog/postgresl-unlogged-tables
* https://wiki.postgresql.org/wiki/PostgreSQL_derived_databases
* https://www.postgresql.org/docs/current/information-schema.html
* https://www.postgresql.org/docs/9.1/sql-update.html
* https://www.postgresql.org/docs/12/server-start.html
* https://www.postgresql.org/about/news/postgresql-14-released-2318/
* https://www.postgresql.org/docs/current/auth-password.html
* https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Roles.html
* https://www.postgresonline.com/journal/archives/223-Sweat-the-small-stuff,-it-really-matters.html
* https://github.com/dbcli/pgcli/blob/master/tests/test_sqlcompletion.py
* https://rietta.com/blog/postgresql-currency-types/
* https://severalnines.com/database-blog/understanding-check-constraints-postgresql
* https://github.com/dbcli/pgcli/blob/master/changelog.rst
* https://lerner.co.il/2014/05/22/looking-postgresql-arrays/
* https://stackoverflow.com/questions/28405654/how-to-get-last-24-hrs-data-in-postgresql
* https://www.pgcli.com/commands
* https://x-team.com/blog/automatic-timestamps-with-postgresql/
* https://www.postgresql.org/docs/9.2/plpgsql-trigger.html
* https://postgis.net/workshops/postgis-intro/history_tracking.html
* https://www.postgresql.org/docs/current/libpq-envars.html
* https://tomcam.github.io/postgres/
* https://www.postgresql.org/docs/9.4/functions-json.html
* https://en.wikibooks.org/wiki/PostgreSQL/ClientServerComm_Client
* https://jip.dev/notes/postgresql/
* https://www.slideshare.net/AlexanderKorotkov/oh-that-ubiquitous-json
* https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html
* https://wiki.postgresql.org/wiki/PostgreSQL_Clients#JackDB
* https://wiki.postgresql.org/wiki/Don%27t_Do_This

### Postgres Extensions
* https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-versions.html
* https://www.postgresql.org/download/products/6-postgresql-extensions/

### Profiling
```
import subprocess
import sys

def run_psql_profiler(pgbouncer_instance):
    command = [
        'psql',
        '-h', pgbouncer_instance['host'],
        '-p', str(pgbouncer_instance['port']),
        '-U', pgbouncer_instance['user'],
        '-d', 'pgbouncer',
        '-c', 'SHOW POOLS;'
    ]

    result = subprocess.run(command, capture_output=True, text=True, env={"PGPASSWORD": pgbouncer_instance['password']})

    if result.returncode == 0:
        print("PSQL Profiler Output:")
        print(result.stdout)
    else:
        print("Error running PSQL Profiler:")
        print(result.stderr)

if __name__ == "__main__":
    if len(sys.argv) != 5:
        print("Usage: python script.py <host> <port> <user> <password>")
        sys.exit(1)

    pgbouncer_instance = {
        'host': sys.argv[1],
        'port': int(sys.argv[2]),
        'user': sys.argv[3],
        'password': sys.argv[4]
    }

    run_psql_profiler(pgbouncer_instance)
```

### PGLoader
* https://www.percona.com/blog/migrating-from-mysql-to-postgresql-using-pgloader/
* https://medium.com/@acosetov/migrate-a-mysql-database-to-postgresql-using-pgloader-5d943b9fc51c

### PGBouncer

#### A Tale of Two PgBouncers

Once upon a time, PgBouncer lived a quiet life on traditional Linux systems. It had a cozy home in `/etc/pgbouncer`, where its configuration file (`pgbouncer.ini`) and its list of trusted users (`userlist.txt`) sat side by side like old friends. Logs were tucked away in `/var/log/pgbouncer`, and its heartbeat—the PID file—rested in `/var/run/pgbouncer`, letting the system know it was alive and well.

System administrators would gently edit its config files by hand, restart it with care, and monitor its logs like tending a garden. Everything was predictable, rooted in the filesystem, and guided by systemd or init scripts.

Then came the age of containers.

In this new world, PgBouncer found itself inside a lightweight box—a Docker container. Its home was no longer fixed; sometimes it lived in `/etc/pgbouncer`, other times in `/app/pgbouncer`, depending on who built the box. Instead of handwritten config files, it often received instructions through environment variables like `DB_USER`, `POOL_MODE`, or `MAX_CLIENT_CONN`, whispered to it at startup.

There were no logs in `/var/log`, no PID file to mark its presence. Instead, it relied on entrypoint scripts and ephemeral mounts. Its configuration might be injected from the outside, like a care package delivered at launch. It did not mind—this new life was fast, portable, and easy to replicate.

But it never forgot its roots.

##### Summary of the Journey

- **Traditional PgBouncer** lives in stable directories, with hand-edited configs and system-level logging.
- **Docker PgBouncer** adapts to its container, using environment variables, mounted configs, and minimal footprints.
- One is like a well-tended garden; the other, a nimble traveler with a backpack full of runtime options.

#### Updating PgBouncer After Restoring a PostgreSQL Dump

| Step | Command | Description |
|------|---------|-------------|
| **1. Update Configuration** | `nano /etc/pgbouncer/pgbouncer.ini` | Modify `pgbouncer.ini` to point to the new PostgreSQL instance. |
| **2. Refresh User Authentication** | `echo '"myuser" "newpassword"' > /etc/pgbouncer/userlist.txt` | Ensure authentication matches the new PostgreSQL instance. |
| **3. Reload PgBouncer** | `pgbouncer -R` | Apply changes without restarting. |
| **4. Restart PgBouncer** | `systemctl restart pgbouncer` | Ensures new settings take effect. |
| **5. Verify Connection** | `psql -h pgbouncer_host -p 6432 -U myuser -d mydb` | Confirms PgBouncer is correctly routing connections. |


#### References
* [Can't Start pgbouncer](https://dba.stackexchange.com/questions/261330/why-cant-start-pgbouncer-process-when-setting-logfile-to-var-log-path).
* https://www.pgbouncer.org/config.html
* https://github.com/pgbouncer/pgbouncer/wiki
* https://docs.vmware.com/en/VMware-Greenplum/5/greenplum-database/utility_guide-admin_utilities-pgbouncer-admin.html
* https://tembo.io/blog/postgres-connection-poolers
* https://pypi.org/project/pgbouncer/
* http://www.pgbouncer.org/changelog.html
* https://nvd.nist.gov/vuln/detail/CVE-2021-3935

#### PGBouncer Copy/Paste
```
import psycopg2

# Define the connection parameters
pgbouncer_host = 'localhost'
pgbouncer_port = 6432
pgbouncer_user = 'pgbouncer'
pgbouncer_password = 'your_password'

# Connect to PgBouncer
conn = psycopg2.connect(
    host=pgbouncer_host,
    port=pgbouncer_port,
    user=pgbouncer_user,
    password=pgbouncer_password,
    dbname='pgbouncer'
)

# Create a cursor object
cur = conn.cursor()

# Query the runtime settings
cur.execute("SHOW PGBouncerSettings;")
settings = cur.fetchall()

# Print the settings
for setting in settings:
    print(setting)

# Close the cursor and connection
cur.close()
conn.close()
```

### JSONB
* https://www.postgresql.org/docs/11/release-11.html
* https://www.postgresql.org/docs/11/functions-textsearch.html
* https://compose.com/articles/faster-operations-with-the-jsonb-data-type-in-postgresql/
* https://stackoverflow.com/questions/41922828/filtering-on-postgresql-jsonb-column-doesnt-work
<pre>

## Aliases
Output aliases cannot be used in the WHERE part. You have two choices: subquery or duplicate the definition.
```
select jsonb_array_elements((ARRAY(select jsonb_array_elements(msg->'root') ele ))[2]::jsonb) filterin
from js
where jsonb_array_elements((ARRAY(select jsonb_array_elements(msg->'root') ele ))[2]::jsonb)->>'cid'='CID1';
```
or
```
SELECT filterin FROM 
(select jsonb_array_elements((ARRAY(select jsonb_array_elements(msg->'root') ele ))[2]::jsonb) filterin
from js) data
WHERE filterin->>'cid'='CID1';
```
</pre>

## Malformed JSONB
JSONB columns used to store metadata can be malformed JSON. Use regexp replacements to parse it. For example, this parses any value that begins with a capital letter, such as `"'Foo'"` which regexp_match returns as `"{'Foo'}"`

<pre>
select uuid, id, (regexp_replace( regexp_match(meta::text, '\u0027[A-Z][^\u0027]+.')::text, '[^A-Za-z\s]+', '','g' ) ) as name
from accounts
where uuid = 'fdfdfa-3r3434-sdfaf-334343'
</pre>

## SQLite
### Architecture
* https://medium.com/technology-in-essence/how-sqlite-database-works-b10ac80e4f07
* https://www.reddit.com/r/FlutterDev/comments/1fx6ioo/best_way_to_synchronize_sqlite_drift_between_a/
* https://rxdb.info/

### Flat File Interop
* https://www.pmwiki.org/wiki/Cookbook/SQLite
* https://stackoverflow.com/questions/54229962/how-to-programmatically-convert-multiple-db-files-to-csv-in-python-or-r/54230111
* https://quality.mozilla.org/2013/04/volume-testing-the-import-feature-of-the-firefox-os-contacts-app/

### Restoration
* https://sqlite.org/recovery.html
### Usage
* https://www.twosixlabs.com/sqlite-as-a-shell-script/
* https://aws.amazon.com/blogs/aws/another_databas/
* https://solutions.posit.co/connections/db/r-packages/dbi/

* https://kailaspatil.blogspot.com/2013/07/python-script-to-convert-json-file-into.html
* https://www.phparch.com/2011/11/full-text-search-with-sqlite/
* https://www.tutorialspoint.com/sqlite/sqlite_perl.htm
* http://adamantine.me/2017/05/22/how-to-write-data-to-a-sqlite-database-in-python/
* http://xmodulo.com/access-sqlite-database-perl.html
* https://www.slideshare.net/ldami/sq-lite-virtualtables
* http://adamantine.me/2017/05/22/how-to-write-data-to-a-sqlite-database-in-python/
* https://androidjson.com/save-store-php-mysql-json-parsing-data-sqlite/
* https://coderwall.com/p/byoycg/export-all-tables-in-a-sqlite3-db-to-csv-files
* http://www.seanbehan.com/how-to-import-csv-into-sqlite3/
* https://www.sqlite.org/cvstrac/wiki?p=ImportingFiles
* https://www.sqlitetutorial.net/
* http://proc-x.com/2014/08/translate-sass-sas7bdat-format-to-sqlite-and-pandas/
* https://simply-python.com/2015/03/04/storing-and-retrieving-stock-data-from-sqlite-database/
* https://www.reddit.com/r/Python/comments/6y1ud9/writing_a_sqlite_clone_from_scratch_in_c/
* https://medium.com/@williamkoehrsen/data-wrangling-with-python-and-sqlite-900d21bc5a53
* http://charlesleifer.com/blog/five-reasons-you-should-use-sqlite-in-2016/
* http://www.evanjones.ca/sqlite-for-data-analysis.html
* https://plot.ly/python/big-data-analytics-with-pandas-and-sqlite/
* https://pythonspot.com/sqlite-database-with-pandas/
* https://www.sqlite.org/oldnews.html
* https://www.quackit.com/sqlite/tutorial/backup_a_database_to_file.cfm

### Funding
* http://eprints.whiterose.ac.uk/132551/8/p29_block.pdf
* https://www.oracle.com/technetwork/topics/php/highperf-php-preso-405765.pdf
* https://news.ycombinator.com/item?id=15648280
* https://www.hwaci.com/sw/sqlite/cerod.html
* https://changelog.com/podcast/201
* http://my-symbian.com/main/index.php?m=200804
* https://blog.lizardwrangler.com/2008/02/27/the-sqlite-consortium/
* https://sqlite.org/prosupport.html

### Internals
* https://www.sqlite.org/inmemorydb.html
* https://sqlite.org/deterministic.html

## DB2
* https://www.cdata.com/kb/tech/db2-odbc-mysql-federated-tables.rst
* https://db2onlinehandbook.wordpress.com/

## MySQL
* https://jugad2.blogspot.com/2014/03/database-to-json-in-python.html
* https://www.ibm.com/developerworks/library/ws-simplelogin/
* http://blogs.perl.org/users/joel_berger/2014/09/mojolicious-do-it-for-the-candy.html
* http://www.ruddwire.com/1049/tech/perl-script-make-mysql-query-binds-variables-outputs-json/
* https://www.domoticz.com/wiki/Perl_for_Domoticz
* https://fedora-java.github.io/howto/latest/
* http://www.pererikstrandberg.se/blog/index.cgi?page=DataAnalysisWithPython
* https://www.fullstackpython.com/sqlite.html
* https://news.ycombinator.com/item?id=15605669
* https://www.percona.com/blog/2013/01/16/sphinx-search-performance-optimization-multi-threaded-search/

## MSSQL
* https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/deterministic-and-nondeterministic-functions
* https://www.sqlskills.com/blogs/erin/sql-server-maintenance-plans-and-parallelism-index-rebuild/
* https://sqlperformance.com/2013/08/t-sql-queries/parallel-select-into
* https://www.red-gate.com/simple-talk/sql/learn-sql-server/understanding-and-using-parallelism-in-sql-server/
* https://www.red-gate.com/simple-talk/sql/t-sql-programming/creating-cross-tab-queries-and-pivot-tables-in-sql/

## PostgreSQL

* https://severalnines.com/blog/migrating-mssql-postgresql-what-you-should-know
* https://www.convert-in.com/mysql-to-postgres-types-mapping.htm
* https://www.periscopedata.com/blog/how-to-format-numbers-as-currency-in-postgres-mysql-and-redshift
* https://opensolitude.com/2013/12/26/postgresql-json.html
* https://wiki.postgresql.org/wiki/What%27s_new_in_PostgreSQL_9.2

### Triggers
* https://www.tutorialspoint.com/postgresql/postgresql_triggers.htm
* https://www.enterprisedb.com/postgres-tutorials/everything-you-need-know-about-postgresql-triggers
* https://www.sqltutorial.org/sql-triggers/
* https://www.postgresqltutorial.com/creating-first-trigger-postgresql/
* https://dba.stackexchange.com/questions/95415/how-to-delete-all-rows-with-empty-field-via-function-trigger-combo-in-postgres-v
* https://stackoverflow.com/questions/11001118/postgres-trigger-after-insert-accessing-new

## Abstraction
* https://modern-sql.com/blog/2017-06/whats-new-in-sql-2016
* http://media.datadirect.com/download/docs/ddxquery/allddxq/reference/wwhelp/wwhimpl/common/html/wwhelp.htm?context=reference&file=database_support3.html
* https://www.xaprb.com/blog/2006/08/13/four-types-of-database-abstraction-layers/
* http://www.postgresonline.com/journal/archives/21-SQL-Math-Idiosyncracies.html
* https://www.mediawiki.org/wiki/Manual:Database_access
* https://www.sqlite.org/sqllogictest/wiki?name=Differences+Between+Engines

## Implicit/Explicit Optimization
* https://www.oreilly.com/library/view/high-performance-mysql/9781449332471/ch04.html
* https://hackernoon.com/are-implicit-conversions-killing-your-sql-query-performance-70961e547f11
* https://prestosql.io/blog/2019/05/21/optimizing-the-casts-away.html

## Implementing a Graph Database
* https://www.sqlshack.com/implement-graph-database-sql-server-2017/
* https://news.ycombinator.com/item?id=25544397

## Replication
https://kb.promise.com/thread/what-s-the-difference-between-asynchronous-and-synchronous-mirrors/
https://library.netapp.com/ecmdocs/ECMP12404965/html/GUID-B513B031-D524-4E0D-8FB1-3984C9D9FA20.html
https://www.brianstorti.com/replication/
http://www.cattell.net/datastores/Datastores.pdf
http://www.cs.sjsu.edu/faculty/kim/nosql/contents/presentation/slides/ScalableSQLandNoSQLDataStores.pdf

## Pandas
* https://blog.thedataincubator.com/2018/05/sqlite-vs-pandas-performance-benchmarks/
* https://qoppac.blogspot.com/2014/10/using-sqllite3-to-store-static-and-time.html

## Serverless
* https://www.sqlite.org/serverless.html
* https://blog.zappa.io/posts/s3sqlite-a-serverless-relational-database

## Excel
* https://www.loopandbreak.com/calculate-ratio-from-two-numbers/

## XSLT / XQuery Integration
* https://www.postgresql.org/docs/current/xml2.html
* https://www.postgresql.org/docs/current/docguide-toolsets.html
* https://docs.teradata.com/r/Enterprise_IntelliFlex_VMware/XML-Data-Type/XML-Operations/XML-Type-Usage-Examples/Example-XQuery-Query
* https://documentation.sas.com/doc/en/pgmsascdc/9.4_3.5/proc/p1239s1xykyixpn1hlvlkvlhvl9e.htm

## Write Ahead Log / Change Data Capture
* https://www.postgresql.org/docs/17/wal-intro.html
* https://partnerintelligence.teradata.com/Partner-Intelligence-Assets/General%20Resources/071024%20Critical%20Success%20Factors%20Deploying%20Pervasive%20BI%20EB5408-%20FINAL_3252010132115.pdf

## NoSQL / NewSQL
* http://nosql-database.org/

## Data Seeding
### GitLab Case Study Data

| Aspect                          | Description |
|----------------------------------|-------------|
| **Use Case**                   | Populating GitLab's PostgreSQL database with core data (roles, users, settings) at setup and in CI/CD environments. |
| **Deployment Context**         | Applies to both self-managed installations and GitLab.com cloud deployments; ensures consistency and scalability across environments. |
| **CI/CD Integration**          | Seeded databases are persisted using artifacts; enables reproducible testing and faster pipelines. |
| **Multi-Tenant Strategy**      | During tenant provisioning, baseline data is seeded per namespace, supporting GitLab’s SaaS architecture. |
| **Migration Use**              | Seeding used in post-deployment migrations to safely initialize or backfill new tables and settings. |
| **Scalability Goal**           | Ensures idempotent, environment-agnostic initialization for horizontal scaling and automation. |
| **Implementation Tools**       | Ruby seed files, ActiveRecord (Rails ORM), database tasks via Rake and post-deploy jobs. |
| **Relevant Resources**         | [Database Dev Guidelines](https://docs.gitlab.com/development/database/), [Architecture Handbook](https://handbook.gitlab.com/handbook/engineering/architecture/guidelines/database/), [CI seeding example](https://stackoverflow.com/questions/69668866/persisting-gitlab-ci-service-data-across-jobs-in-a-pipeline-or-how-to-seed-dat) |

## MMA
<pre>
select
    (regexp_replace(regexp_replace('2021-5-9', '(-)([0-9]$)', '\10\2', 'g'), '(-)([0-9]-)', '\10\2', 'g'))
</pre>

## Write Ahead Log
<pre>
+----------------+     +-----------------+     +-----------------+
|                |     |                 |     |                 |
|  Transaction   |     |  Write-Ahead    |     |  Database Disk  |
|    (Begin)     | --> |      Log        | --> |     Storage     |
|                |     |                 |     |                 |
+----------------+     +-----------------+     +-----------------+
       |                     |                       |
       |                     |                       |
+----------------+     +-----------------+     +-----------------+
|                |     |                 |     |                 |
|  Transaction   |     |  Write-Ahead    |     |  Database Disk  |
|    (Commit)    | --> |      Log        | --> |     Storage     |
|                |     |                 |     |                 |
+----------------+     +-----------------+     +-----------------+
</pre>

Process:
* A transaction is first recorded in memory
* Any CRUD mutations are written to the Write-Ahead Log (WAL) from memory next
* Finally, the transaction is committed to the database storage, and the changes are flushed from the WAL

If a crash occurs, all committed transactions can be replayed from the WAL to bring the database back to a consistent state

## Comparison
<pre>
,Teradata,Oracle
Use Case,"Large-scale data warehousing and analytics","Wide range of applications including transaction processing, data warehousing, and enterprise applications"
Architecture,"Massively Parallel Processing (MPP)","Shared-nothing"
</pre>

### Teradata Utilities vs PostgreSQL Equivalents

| Teradata Utility | Purpose in Teradata | PostgreSQL Equivalent / Approach |
|------------------|---------------------|----------------------------------|
| **TPT (Teradata Parallel Transporter)** | High‑performance parallel data loading and extraction framework | **COPY command** for bulk load/unload; combined with **parallelization scripts** (GNU parallel, pgloader, or custom Python with multiprocessing). For ETL pipelines, use **Apache Sqoop**, **Airflow**, or **pg_bulkload**. |
| **BTEQ (Basic Teradata Query)** | Command‑line query tool for running SQL, scripts, and reports | **psql** (PostgreSQL interactive terminal) — supports SQL execution, scripting, and report formatting. |
| **FastLoad** | Optimized utility for quickly loading large volumes of data into empty tables | **COPY FROM** (bulk insert from CSV/text) or **pg_bulkload** extension for faster parallel ingestion. |
| **MultiLoad** | Batch utility for inserting, updating, deleting large volumes of data | **COPY + staging tables + SQL MERGE/UPDATE/DELETE**; or use **pgloader** for multi‑table batch operations. For complex batch ETL, orchestrate with **psql scripts** or external ETL tools (Airflow, Pentaho, etc.). |

## Equivalents
```
PostgreSQL_Tools_to_Oracle_Equivalents:
  - PostgreSQL_Tool: pg_stat
    Oracle_Equivalent: Oracle Enterprise Manager (OEM)
    URL: https://www.oracle.com/enterprise-manager/
  - PostgreSQL_Tool: pg_repack
    Oracle_Equivalent: Oracle Real-Time Database (RTD)
    URL: https://www.oracle.com/database/technologies/
  - PostgreSQL_Tool: Write-ahead Log (WAL)
    Oracle_Equivalent: Redo Logs
    URL: https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-the-redo-log.html
  - PostgreSQL_Tool: psql
    Oracle_Equivalent: SQL*Plus
    URL: https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SQL-Plus-User-s-Guide-and-Reference.html
  - PostgreSQL_Tool: pg_dump
    Oracle_Equivalent: Data Pump Export (expdp)
    URL: https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-data-pump.html
  - PostgreSQL_Tool: pg_restore
    Oracle_Equivalent: Data Pump Import (impdp)
    URL: https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-data-pump.html
  - PostgreSQL_Tool: pgbouncer
    Oracle_Equivalent: Oracle Connection Pooling
    URL: https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/data-sources-and-URLs.html
```

## change data capture
<pre>
Feature,PostgreSQL,Oracle,Teradata,MySQL
WAL Purpose,"Ensures data integrity and durability","Provides atomicity and durability","Ensures data consistency and recovery","Ensures data durability and recovery"
WAL Mechanism,"Records changes before applying them","Logs changes before applying them","Uses a combination of logging and checkpointing","Logs changes before applying them"
Checkpointing,"Periodic checkpoints to flush WAL to disk","Periodic checkpoints to flush WAL to disk","Frequent checkpoints to ensure data consistency","Periodic checkpoints to flush WAL to disk"
Recovery,"Redo and undo operations for crash recovery","Redo and undo operations for crash recovery","Redo operations for crash recovery","Redo operations for crash recovery"
Performance Impact,"Reduced disk writes due to sequential logging","Reduced disk writes due to sequential logging","Optimized for large-scale data warehousing","Reduced disk writes due to sequential logging"
Archiving,"Supports continuous archiving and point-in-time recovery","Supports continuous archiving and point-in-time recovery","Supports data replication and recovery","Supports point-in-time recovery"
Configurability,"Various WAL levels (minimal, replica, logical)","Configurable logging levels and checkpoint intervals","Configurable logging and checkpoint settings","Configurable logging and checkpoint settings"
</pre>

## Database Schema Documentation
```
SchemaSpyWrapper:
  GUI:
    - Primarily CLI-based with a wrapper for easier interaction
    - Generates static HTML reports with ER diagrams
    - Requires manual configuration for visual enhancements
  Accessibility:
    - Web-based output for easy sharing
    - Limited interactive features compared to full GUI tools
    - Requires technical knowledge for setup and customization
  URLs:
    Download: [SchemaSpy Download](https://github.com/schemaspy/schemaspy/releases)
    API Docs: [SchemaSpy API Docs](https://github.com/schemaspy/schemaspy)
    User Docs: [SchemaSpy Documentation](https://schemaspy.org/)
  License: LGPL-3.0
  First Release Date: 2010
  Latest Release Date: July 21, 2023

DbSchema:
  GUI:
    - Fully graphical interface with drag-and-drop schema editing
    - Interactive ER diagrams with real-time updates
    - Built-in SQL editor and query builder
  Accessibility:
    - Supports virtual foreign keys for better schema visualization
    - Works across Windows, Mac, and Linux
    - Provides offline schema documentation for portability
  URLs:
    Download: [DbSchema Download](https://bing.com/search?q=DbSchema+open+source+license+first+release+date+latest+release+date)
    API Docs: [DbSchema API Docs](https://dbschema.com/blog/release-notes/release-notes9/)
    User Docs: [DbSchema Documentation](https://github.com/gabfl/dbschema/blob/main/LICENSE)
  License: MIT
  First Release Date: 2017
  Latest Release Date: April 28, 2025
```

### Postgres Administration
```
                 +------------------------------+
                 | PostgreSQL Administrator (Superuser) |
                 +------------------------------+
                           |
                 +-----------------+
                 | PostgreSQL Server Instance |
                 +-----------------+
                           |
      +------------+------------+------------+
      |            |            |            |
+------------+ +------------+ +------------+
| Database A | | Database B | | Database C |
+------------+ +------------+ +------------+
      |            |            |
+------------+ +------------+ +------------+
|   Schemas  | |   Schemas  | |   Schemas  |
+------------+ +------------+ +------------+
      |            |            |
+------------+ +------------+ +------------+
|   Tables   | |   Tables   | |   Tables   |
+------------+ +------------+ +------------+
      |            |            |
+------------+ +------------+ +------------+
|   Columns  | |   Columns  | |   Columns  |
+------------+ +------------+ +------------+
      |            |            |
+------------+ +------------+ +------------+
|   Tuples   | |   Tuples   | |   Tuples   |
+------------+ +------------+ +------------+

Additional Elements:
  - Roles: Manage user permissions across databases.
  - System Catalogs: Store metadata for each database.
  - Extensions: Enhance database functionality.
  - Functions: Define computations and triggers.
  - Indexes: Optimize query performance.

  - **Role Definitions**:
    - Default Roles:
      - `pg_read_all_data`: Can read all database contents.
      - `pg_write_all_data`: Can write to all tables and schemas.
      - `pg_monitor`: Grants monitoring capabilities.
      - `pg_backup`: Provides backup-related privileges.
      - `pg_admin`: Allows administrative actions without being superuser.
  
  - **[System Catalog](https://www.postgresql.org/docs/current/catalogs.html) Definitions**:
    - `pg_database`: Stores information about databases.
    - `pg_namespace`: Manages schemas.
    - `pg_tables`: Lists tables within a database.
    - `pg_roles`: Defines user roles and permissions.
    - `pg_indexes`: Stores index metadata.
    - `pg_proc`: Keeps function definitions.
    - `pg_attribute`: Holds column metadata.
    - `pg_stat_activity`: Monitors active connections.
```

## Database Client Session Information

| What It Shows         | PostgreSQL                          | MySQL / MariaDB                    | SQL Server                                | Oracle                                     |
|-----------------------|--------------------------------------|------------------------------------|-------------------------------------------|--------------------------------------------|
| IP Address            | inet_client_addr()                  | HOST() or processlist              | CONNECTIONPROPERTY('client_net_address')  | SYS_CONTEXT('USERENV', 'IP_ADDRESS')       |
| Computer Name         | inet_client_hostname()              | HOST()                             | HOST_NAME()                                | SYS_CONTEXT('USERENV', 'HOST')             |
| Process ID(s)         | pg_backend_pid() or pg_stat_activity.pid | Id from SHOW PROCESSLIST          | @@SPID or session_id from system views    | V$SESSION.process or V$PROCESS.spid        |
| Session Info          | SET / SHOW / current_setting()      | SET SESSION                        | SESSION_CONTEXT()                          | DBMS_SESSION.SET_CONTEXT                   |
| Length of Session     | now() - backend_start from pg_stat_activity | TIME column from processlist      | DATEDIFF(MINUTE, login_time, GETDATE())   | SYSDATE - LOGON_TIME from V$SESSION        |

### Session Management Lifecycle
- Mutate/Restore session variables or connection state
- Create/Release table locks or advisory locks
- Ensure COMMIT or ROLLBACK after a transaction
- Write to audit or logging tables regardless of outcome
- Reset UI flags or cursor indicators in stored procedures
- Record execution time in a metrics table
- Drop temporary tables or clean staging schemas
- Reset isolation level or session flags before exit

## Idempotency
### psql
#### Idempotent and Non-Idempotent Parts of `psql`

##### Idempotent Parts
- **Schema Creation** (`CREATE TABLE IF NOT EXISTS`, `CREATE SCHEMA IF NOT EXISTS`)  
  - Ensures tables and schemas exist without duplication.  

- **Index Creation** (`CREATE INDEX IF NOT EXISTS`)  
  - Prevents duplicate index errors when re-executed.  

- **Constraints** (`ALTER TABLE ADD CONSTRAINT IF NOT EXISTS`)  
  - Avoids redundant constraint creation.  

- **Role Management** (`CREATE ROLE IF NOT EXISTS`)  
  - Ensures roles exist without overwriting existing ones.  

- **Privileges (`GRANT`, `REVOKE`)**  
  - Permissions remain consistent across multiple executions.  

##### Non-Idempotent Parts
- **Data Manipulation (`INSERT INTO`, `COPY`)**  
  - Running multiple times **without checks** may cause duplicates.  
  - Use `ON CONFLICT DO NOTHING` to prevent unintended inserts.  

- **Sequence Updates (`ALTER SEQUENCE RESTART`)**  
  - Can reset sequences incorrectly when re-executed.  

- **Object Deletion (`DROP TABLE`, `DROP SCHEMA`)**  
  - Using `DROP` without `IF EXISTS` makes it **non-idempotent**.  


### pgrestore
#### Idempotent and Non-Idempotent Parts of `pg_restore`

##### Idempotent Parts
- **Schema Creation** (`CREATE TABLE`, `CREATE SCHEMA`)  
  - Safe to reapply; existing structures remain unchanged.  
  - Use `--if-exists` to avoid errors.

- **Index Creation** (`CREATE INDEX`)  
  - Avoids duplication if the index already exists.  
  - Ensure unique index names.

- **Constraints** (`ALTER TABLE ADD CONSTRAINT`)  
  - Foreign keys and other constraints do not duplicate when reapplied.

- **Ownership and Privileges** (`GRANT`, `REVOKE`)  
  - Permissions remain consistent upon multiple executions.  
  - Use `--no-owner` to prevent conflicts.

##### Non-Idempotent Parts
- **Data Restoration** (`INSERT INTO`, `COPY`)  
  - Reapplying `pg_restore` **without cleanup** may cause duplicates.  
  - Use `--clean` cautiously.

- **Sequence Values** (`ALTER SEQUENCE RESTART`)  
  - Can reset sequences incorrectly.  
  - Use `--disable-triggers` when restoring dependent sequences.

- **Object Recreation** (`DROP TABLE`, `DROP SCHEMA`)  
  - Using `--clean` makes these commands **non-idempotent**.  
  - Use `--if-exists` to prevent errors.

## Backup File Formats
### Comparison of Backup Formats in `pg_verifybackup`

| Format  | Created By | Characteristics | Compatibility with `pg_verifybackup` | Compatibility with `pg_restore` | Compatibility with `psql` |
|---------|-----------|----------------|--------------------------------------|---------------------------------|--------------------------|
| **Dump File (`.dump`)** | `pg_dump -Fc` | Custom-format archive of structured database objects and data | ❌ Not directly verifiable | ✅ Can be restored using `pg_restore` | ❌ Cannot use `psql`; requires conversion to SQL format |
| **Text File (`.sql`)** | `pg_dump -Fp` | Human-readable SQL containing `CREATE TABLE`, `INSERT` statements | ❌ Not directly verifiable | ❌ Cannot use `pg_restore`; must be loaded with `psql` | ✅ Can be executed with `psql -f backup.sql` |
| **Tar File (`.tar`)** | `pg_basebackup --format=t` | Contains raw database files, including WAL logs | ✅ Must be extracted before verification | ❌ Cannot use `pg_restore`; requires direct file restoration | ❌ Cannot use `psql`; raw database files must be handled manually |
| **Base Backup (Raw Files)** | `pg_basebackup` | Full database backup, including WAL and configuration files | ✅ Fully supported by `pg_verifybackup` | ❌ Cannot use `pg_restore`; must be restored manually | ❌ Cannot use `psql`; files must be copied into the PostgreSQL data directory |

#### Key Points
- **Base backups (`pg_basebackup`) are fully compatible with `pg_verifybackup`**.
- **Dump files (`.dump`) require `pg_restore`** for structured restoration.
- **SQL backups (`.sql`) can be directly loaded with `psql -f`**.
- **Tar backups (`.tar`) and raw base backups require manual restoration**.
- Custom backups for granular restoration.
Get the table of contents using -l. Edit the table of contents. Restore the edited table list using -L ( https://dba.stackexchange.com/questions/90574/pg-restore-certain-tables-only)

### Programmatic Login
```
comparison:
  method_1: "Using pyperclip to store password"
  description_1: "Transfers the password via clipboard for execution."
  steps_1:
    - "Store the password in clipboard using `pyperclip.copy(password)`."
    - "Use Python's subprocess module to call `psql`, retrieving the password from clipboard."
  pros_1:
    - "Avoids storing the password in environment variables."
    - "Quick method for one-off authentication."
  cons_1:
    - "Security risk: clipboard contents can be accessed by other applications."
    - "Not suitable for automated scripts."
  
  method_2: "Using PGPASSWORD environment variable"
  description_2: "Sets the database password as an environment variable."
  steps_2:
    - "Define `PGPASSWORD=password` in Python’s subprocess call."
    - "Execute `psql` without prompting for credentials."
  pros_2:
    - "More secure than clipboard storage."
    - "Ideal for automation and scripting."
  cons_2:
    - "Exposes password temporarily in process environment."
    - "Not recommended for production use; better alternatives include `.pgpass` files or `PGSSLMODE` settings."
```

## Depth vs Breadth
### Comprehensive List of SQL-Focused Technical Roles

#### General SQL Roles
- Database Engineer
  - Designs and maintains SQL-based database schemas
  - Implements indexing, partitioning, and replication strategies
  - Optimizes SQL queries for efficient performance

- SQL Developer
  - Writes complex SQL queries, stored procedures, and triggers
  - Develops database logic for applications using SQL
  - Enhances transactional efficiency through SQL optimization

- Data Engineer (SQL-Focused)
  - Builds ETL/ELT pipelines using SQL transformations
  - Works with SQL-based data warehouses and lakehouses
  - Implements SQL-driven data integrations and migrations

- Database Administrator (DBA)
  - Manages SQL server infrastructure, security, and performance tuning
  - Writes SQL scripts for automation and database maintenance
  - Ensures SQL database integrity, backups, and recovery strategies

#### Commercial RDBMS-Specific Roles
- Database Engineer (PostgreSQL, Oracle, SQL Server, etc.)
  - Designs and optimizes database schemas for commercial RDBMS platforms
  - Implements vendor-specific indexing, partitioning, and replication techniques
  - Works on high availability (HA) and disaster recovery (DR) strategies

- SQL Developer (Oracle PL/SQL, T-SQL, etc.)
  - Develops platform-specific stored procedures, triggers, and functions
  - Optimizes queries using vendor-specific techniques (e.g., Oracle optimizer hints, SQL Server query tuning)
  - Implements transaction management tailored to commercial RDBMS requirements

- Data Engineer (ETL/ELT with Commercial RDBMS)
  - Builds RDBMS-specific ETL workflows for structured data transformation
  - Works with Oracle SQL Loader, PostgreSQL COPY, SQL Server SSIS, or equivalent tools
  - Manages integrations using proprietary RDBMS extensions (e.g., SQL Server XML functions, Oracle JSON operators)

- Database Administrator (DBA - PostgreSQL, Oracle, SQL Server, etc.)
  - Manages commercial RDBMS infrastructure, tuning, and licensing constraints
  - Oversees database upgrades, migration strategies, and vendor best practices
  - Ensures compliance with platform-specific security models, such as SQL Server Authentication or Oracle TDE

#### Cloud-Native RDBMS-Specific Roles
- Cloud Database Engineer
  - Designs and optimizes SQL schemas for cloud-managed databases
  - Implements cloud-specific scaling strategies, such as auto-scaling storage or read replicas
  - Works with managed database services (AWS RDS, Azure SQL, Cloud SQL)

- Cloud Data Engineer (SQL-Focused)
  - Builds ETL/ELT pipelines utilizing cloud-based storage (S3, BigQuery, Snowflake)
  - Implements SQL transformations optimized for distributed compute
  - Works with serverless query execution (AWS Athena, Azure Synapse, Google BigQuery SQL)

- Cloud Database Administrator (Cloud DBA)
  - Manages SQL databases deployed in cloud environments
  - Optimizes query performance using cloud-specific tuning tools (e.g., AWS Performance Insights, Azure Query Store)
  - Implements security controls (IAM, encryption, VPC networking) for cloud databases

- Cloud SQL Developer
  - Writes cloud-optimized SQL queries, leveraging serverless execution
  - Develops stored procedures tailored for multi-region cloud databases
  - Works with distributed database architectures (e.g., Spanner, YugabyteDB, CockroachDB)

#### Commercial SQL Products (MIT, Apache, GPL Licensed)
- PostgreSQL (PostgreSQL License, similar to BSD)
  - Open-source, widely used in commercial applications
  - Supports advanced SQL features, extensions, and replication

- MySQL (GPL License)
  - Popular open-source RDBMS with commercial support from Oracle
  - Offers transactional and analytical capabilities

- MariaDB (GPL License)
  - Fork of MySQL with enhanced performance and scalability
  - Used in enterprise applications with commercial support

- CockroachDB (Apache License 2.0)
  - Distributed SQL database designed for cloud-native applications
  - Provides high availability and horizontal scalability

- YugabyteDB (Apache License 2.0)
  - Distributed SQL database optimized for transactional workloads
  - Supports PostgreSQL compatibility

- TiDB (Apache License 2.0)
  - Hybrid transactional/analytical processing (HTAP) database
  - Designed for large-scale distributed SQL workloads

- SQLite (Public Domain, some GPL-licensed extensions)
  - Lightweight SQL database used in embedded applications
  - Supports ACID transactions with minimal overhead


### Uncle Bob style SQL Trigger / Constraint Check

> "Sometimes you cannot avoid the low‑level:
  
     CREATE TRIGGER enforce_policy  
     BEFORE INSERT ON Orders  
     FOR EACH ROW  
     BEGIN  
         IF NEW.amount < 0 THEN  
             RAISE_APPLICATION_ERROR('Negative amounts not allowed');  
         END IF;  
     END;  
  
The high‑level policy here is simple: 'No negative orders.' But the enforcement lives in the low‑level schema.  
  
The low‑level is unavoidable; keep the policy and the enforcement practice documented, even if the wiring happens in the schema

## Deterministic vs Non‑Deterministic Causes in Zero‑Downtime RDBMS Upgrade Automation

### Deterministic Causes

- https://en.wikipedia.org/wiki/Database_schema  
  Schema drift patterns can be enumerated, validated, and rejected by rules.

- https://en.wikipedia.org/wiki/Online_analytical_processing  
  Online schema/DDL changes follow strict ordering and compatibility constraints.

- https://en.wikipedia.org/wiki/Replication_(computing)  
  Cross‑version replication behavior can be validated deterministically.

- https://en.wikipedia.org/wiki/Data_type  
  Type incompatibility rules are deterministic and discoverable.

- https://en.wikipedia.org/wiki/Plug-in_(computing)  
  Extension/plugin version requirements are static and machine‑checkable.

- https://en.wikipedia.org/wiki/Backup  
  Backup/restore fallback paths can be encoded as deterministic state transitions.

- https://en.wikipedia.org/wiki/Computer_cluster  
  Cluster topology (replicas, shards, failover rules) is known and enumerable.

- https://en.wikipedia.org/wiki/Blue-green_deployment  
  Zero‑downtime migration choreography (dual‑write, cutover) follows deterministic sequences.

- https://en.wikipedia.org/wiki/Finite-state_machine  
  All upgrade states can be represented in a finite deterministic automaton.

### Non‑Deterministic Causes (Automation cannot fully encode these)

- https://en.wikipedia.org/wiki/Load_balancing_(computing)  
  Real‑time traffic patterns fluctuate unpredictably; draining is not fully predictable.

- https://en.wikipedia.org/wiki/Transaction_processing  
  Long‑running transaction duration depends on user behavior and workload spikes.

- https://en.wikipedia.org/wiki/Lock_(computer_science)  
  Lock contention chains emerge from unpredictable concurrency patterns.

- https://en.wikipedia.org/wiki/Software_bug#Heisenbugs  
  Version‑specific edge cases appear only under specific runtime conditions.

- https://en.wikipedia.org/wiki/Exception_handling  
  Transient network failures, partial writes, and retry storms are emergent.

- https://en.wikipedia.org/wiki/Observability  
  Missing metrics or misleading telemetry create unpredictable blind spots.


### Summary Table

| Category               | Deterministic | Non‑Deterministic |
|------------------------|---------------|-------------------|
| Schema drift           | Yes           | No                |
| Online DDL             | Yes           | No                |
| Replication            | Yes           | No                |
| Traffic routing        | No            | Yes               |
| Long transactions      | No            | Yes               |
| Lock contention        | No            | Yes               |
| Version quirks         | No            | Yes               |
| Data‑type issues       | Yes           | No                |
| Extensions/plugins     | Yes           | No                |
| Fallback logic         | Yes           | No                |
| Topology               | Yes           | No                |
| Migration choreography | Yes           | No                |
| Error handling         | No            | Yes               |
| Observability          | No            | Yes               |


## Locking
```
import sqlite3
import threading
import os

# Database file path
DB_FILE = "example.db"

# Ensure database exists with a sample table
def init_db():
    conn = sqlite3.connect(DB_FILE, check_same_thread=False)  # Allow usage across threads
    try:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS messages (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                thread_name TEXT NOT NULL,
                content TEXT NOT NULL
            )
        """)
        conn.commit()
    finally:
        conn.close()

# Function to insert data from a thread
def insert_message(thread_name, content):
    # Each thread gets its own connection
    conn = sqlite3.connect(DB_FILE, check_same_thread=False)
    try:
        conn.execute("INSERT INTO messages (thread_name, content) VALUES (?, ?)", (thread_name, content))
        conn.commit()
    finally:
        conn.close()

# Function to read all messages
def read_messages():
    conn = sqlite3.connect(DB_FILE, check_same_thread=False)
    try:
        cursor = conn.execute("SELECT id, thread_name, content FROM messages")
        return cursor.fetchall()
    finally:
        conn.close()

# Worker thread function
def worker(thread_id):
    thread_name = threading.current_thread().name
    insert_message(thread_name, f"Hello from thread {thread_id}")

# Initialize DB
init_db()

# Create multiple threads
threads = []
for i in range(5):
    t = threading.Thread(target=worker, args=(i,), name=f"Thread-{i}")
    threads.append(t)
    t.start()

# Wait for all threads to finish
for t in threads:
    t.join()

# Read and display messages
messages = read_messages()
print("Messages in DB:")
for msg in messages:
    print(msg)
```

## Local SQLite Mirrors

### Core Idea

Traditional architectures often place a cache between applications and PostgreSQL:

```text
                +------------+
                | PostgreSQL |
                +------------+
                      ^
                      |
                +-----------+
                |   Cache   |
                | Redis/etc |
                +-----------+
                      ^
                      |
                +------------+
                | Application|
                +------------+
```

The cache stores derived state and usually has no direct participation in transaction ordering or consistency guarantees.

A mirror architecture instead treats SQLite as a local replica of PostgreSQL state:

```text
                +------------+
                | PostgreSQL |
                +------------+
                 /    |    \
                /     |     \
               v      v      v
        +--------+ +--------+ +--------+
        | SQLite | | SQLite | | SQLite |
        | Node A | | Node B | | Node C |
        +--------+ +--------+ +--------+
```

The SQLite databases are not caches. They are locally queryable replicas with known replication state.

---

### Cache Consistency Problem

Consider two simultaneous requests:

```text
Initial balance = 100

Node A:
    read balance=100

Node B:
    read balance=100

Node A:
    withdraw 10

Node B:
    withdraw 20
```

Both nodes make decisions based on the same stale state.

Possible outcomes:

```text
Expected:
    100 - 10 - 20 = 70

Actual:
    80
    90
```

depending on update ordering and race conditions.

A cache cannot generally explain:

```text
Which transaction produced this value?
How old is this value?
What ordering guarantees exist?
```

---

### Mirror Consistency Model

Instead of replicating values, replicate ordered changes.

```text
PostgreSQL
     |
     v
Transaction Log
     |
     v
SQLite Replicas
```

Example event stream:

```sql
event_id | operation
---------+-----------
1001     | deposit
1002     | deposit
1003     | withdraw
```

Each SQLite replica receives the same ordered event sequence.

A node can determine its consistency state:

```sql
SELECT max(event_id)
FROM replication_state;
```

Result:

```text
Node A:
    state=1003
```

Every decision becomes tied to a known database version.

---

### Deterministic Reads

Cache read:

```text
Read balance
Unknown freshness
Unknown ordering
```

Mirror read:

```text
Read balance
Version = 1003
Transaction lineage known
```

The important difference is not speed.

The important difference is version awareness.

---

### Read-After-Write Consistency

A common distributed systems issue:

```text
Request 1:
    update address

Request 2:
    immediately read address
```

Cache model:

```text
Request 1:
    commit succeeded

Cache invalidation:
    delayed or failed

Request 2:
    stale result
```

Mirror model:

```text
Request 1:
    commit version=5001

Request 2:
    local replica version=5001
```

Check:

```text
local_version >= required_version
```

If true:

```text
Read from SQLite
```

Otherwise:

```text
Read from PostgreSQL
```

Consistency becomes measurable rather than assumed.

---

### Cache Invalidation vs Replication Progress

Classic cache flow:

```text
Write PostgreSQL
Invalidate cache
```

Failure scenario:

```text
Write succeeded
Cache invalidation failed
```

Result:

```text
Stale cache
```

Mirror flow:

```text
Write PostgreSQL
Generate replication event
Apply event to SQLite
```

Known state:

```text
PostgreSQL version = 5001
SQLite version    = 4998
Lag               = 3 events
```

The system can quantify inconsistency.

---

### Detecting Replica Divergence

SQLite mirrors can maintain a replication ledger.

```sql
CREATE TABLE replication_log (
    seq INTEGER PRIMARY KEY,
    checksum TEXT
);
```

Node A:

```text
seq=5000
checksum=abcd
```

Node B:

```text
seq=5000
checksum=abcd
```

Consistent.

Node C:

```text
seq=5000
checksum=efgh
```

Divergence immediately detected.

Caches generally provide no equivalent lineage tracking.

---

### Preventing RPC Ordering Errors

Consider two RPC requests:

```text
Request A
    correlation=123

Request B
    correlation=456
```

Bug:

```text
Response A applied to Request B

Response B applied to Request A
```

Store responses as durable events:

```sql
event_id
correlation_id
payload
```

Validation:

```sql
SELECT *
FROM events
WHERE correlation_id = ?;
```

Before applying state, each node verifies the expected correlation identifier.

Network ordering mistakes become durable consistency checks.

---

### Event-Sourced Replication

Traditional cache storage:

```text
inventory = 104
```

Mirror storage:

```text
+5 inventory
-2 inventory
+1 inventory
```

SQLite replays operations:

```text
100
+5
-2
+1
----
104
```

Benefits:

```text
Deterministic replay
Auditability
Verification
Recovery
Rebuildability
```

The mirror contains history rather than only current state.

---

### Healthcare Example

Architecture:

```text
IRIS
  |
PostgreSQL
  |
Event Stream
  |
SQLite Edge Replicas
```

Events:

```text
PatientCreated
PatientUpdated
AddressChanged
InsuranceChanged
```

Each site tracks replication progress:

```text
last_applied_event = 81234567
```

Query logic:

```text
if local_event >= required_event:
    read SQLite
else:
    read PostgreSQL
```

Benefits:

```text
Reduced central database load
Known consistency boundaries
Offline query capability
Auditable synchronization
```

---

### Comparison

| Property | Cache | SQLite Mirror |
|-----------|--------|--------------|
| Local reads | Yes | Yes |
| Transaction lineage | No | Yes |
| Version tracking | Usually no | Yes |
| Deterministic replay | No | Yes |
| Audit trail | No | Yes |
| Divergence detection | Weak | Strong |
| Read-after-write verification | Difficult | Straightforward |
| Offline operation | Limited | Strong |
| Event ordering validation | Weak | Strong |

---

## Key Insight

A cache answers:

```text
What is the value?
```

A SQLite mirror answers:

```text
What is the value?
Which transaction produced it?
Which event sequence produced it?
How far behind the source am I?
Can another node independently verify it?
Can the state be reconstructed from history?
```

For distributed systems, those additional properties are often more valuable than the latency benefits traditionally associated with caching. SQLite functioning as a PostgreSQL mirror shifts the architecture from "trust the cache" to "verify against a known replication state," making race conditions, stale reads, response-ordering issues, and replica divergence significantly easier to detect and reason about.
