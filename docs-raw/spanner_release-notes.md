# Spanner release notes

Source: https://berlin.devsitetest.how/spanner/docs/release-notes
Last updated: 2026-12-03

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/spanner/docs/tpc-differences) for more details.














- 





[

Home

](https://berlin.devsitetest.how/)






- 








[

Documentation

](https://berlin.devsitetest.how/docs)






- 








[

Databases

](https://berlin.devsitetest.how/docs/databases)






- 








[

Spanner

](https://berlin.devsitetest.how/spanner/docs)






- 








[

Resources

](https://berlin.devsitetest.how/spanner/docs/resources)












# Spanner release notes 




















This page documents production updates to Spanner. You
can periodically check this page for announcements about new or updated features,
bug fixes, known issues, and deprecated functionality.







You can see the latest product updates for all of Google Cloud Dedicated in Germany on the
[
Google Cloud Dedicated](/release-notes) page, browse and filter all release notes in the
[Google Cloud Dedicated console](https://console.cloud.berlin-build0.goog/release-notes),
or programmatically access release notes in
[BigQuery](https://console.cloud.berlin-build0.goog/bigquery?p=bigquery-public-data&d=google_cloud_release_notes&t=release_notes&page=table).













To get the latest product updates delivered to you, add the URL of this page to your
[feed
reader](https://wikipedia.org/wiki/Comparison_of_feed_aggregators), or add the
[feed URL](https://berlin.devsitetest.how/feeds/spanner-release-notes.xml) directly.









## December 02, 2026


Feature 


Spanner is available in your Google Cloud Dedicated universe. For more
information, see
[Spanner differences in the Google Cloud Dedicated universe versus Google Cloud](/spanner/docs/tpc-differences).



## April 04, 2025


Feature 


Spanner includes the [`PARAMETER_DEFAULT` column](/spanner/docs/information-schema#parameters) in the `INFORMATION_SCHEMA.PARAMETERS` table. This column returns the default value of change stream read functions parameters.



## March 10, 2025


Feature 


Tiered storage is Generally Available in Spanner. Tiered storage is a fully-managed feature that lets you store your data across solid-state drives (SSD) or hard disk drives (HDD). Using tiered storage lets you take advantage of both SSD storage, which supports the high performance of active data, and HDD storage, which supports infrequent data access at a lower cost. For more information, see [Tiered storage](/spanner/docs/tiered-storage).



## March 04, 2025


Feature 


You can create Spanner [regional instance configurations](https://berlin.devsitetest.how/spanner/docs/instance-configurations#available-configurations-regional) in Stockholm, Sweden (`europe-north2`). For more information, see [Google Cloud Dedicated locations](https://berlin.devsitetest.how/about/locations) and [Spanner pricing](/spanner/pricing).



Feature 


The following [multi-region instance configuration](/spanner/docs/instance-configurations#available-configurations-multi-region) is available in Europe - `eur7` (Milan/Frankfurt/Turin).



## February 28, 2025


Feature 


[Full-text search](/spanner/docs/full-text-search) is generally available for PostgreSQL-dialect databases.



## February 20, 2025


Feature 


The Java and Go clients for Spanner implement multiplexed sessions. This allows all requests to be concurrently sent over a single session, thus eliminating the requirement that you define the minimum and maximum session count. Instead, you can use any number of requests to the configured gRPC channels. This approach eliminates the possibility of session leaks and reduces the occurrences of `Transaction outcome unknown` errors. You must set an environment variable in your client to opt in to this feature. For more information, see [Multiplexed sessions](/spanner/docs/sessions#multiplexed_sessions).



## February 10, 2025


Feature 


Custom organization policies are generally available for Spanner. For more information, see [Add a custom organization policy](/spanner/docs/spanner-custom-constraints).



## February 05, 2025


Feature 


Informational foreign keys are available in Spanner. Informational foreign keys don't enforce referential integrity and are used to declare the intended logical data model for query optimization. Enforced foreign keys, which enforce referential integrity, are also available.

Informational foreign keys are supported by GoogleSQL only. Enforced foreign keys are supported by GoogleSQL and PostgreSQL.

For more information, see the following:

- [Types of foreign keys](/spanner/docs/foreign-keys/overview#types-of-foreign-keys)

- [Comparison of foreign key types](/spanner/docs/foreign-keys/overview#comparison-of-foreign-keys-types)

- [Choose which foreign key type to use](/spanner/docs/foreign-keys/overview#choose-foreign-key-type)

- [Use informational foreign keys](/spanner/docs/foreign-keys/overview#use-informational-foreign-keys)




## January 30, 2025


Feature 


The Spanner index advisor is Generally Available in GoogleSQL and PostgreSQL-dialect databases. The index advisor analyzes your queries to recommend new indexes or changes to existing indexes to improve the performance of your queries. For more information, see [Use the Spanner index advisor](/spanner/docs/index-advisor).



Feature 


Spanner supports [`SERIAL`](/spanner/docs/reference/postgresql/data-types#serial-types) and [`AUTO_INCREMENT`](/spanner/docs/reference/standard-sql/data-definition-language#table_statements) DDL syntax. `SERIAL` is available in PostgreSQL-dialect databases and `AUTO_INCREMENT` is available in GoogleSQL. They streamline the ability to generate `IDENTITY` columns as primary keys. For more information, see [`SERIAL` and `AUTO_INCREMENT`](/spanner/docs/primary-key-default-value#serial-auto-increment).



## January 28, 2025


Feature 


You can downgrade your Spanner instance to a lower-tier [edition](/spanner/docs/editions-overview). For more information, see [Downgrade the edition](/spanner/docs/create-manage-instances#downgrade-edition).



## January 27, 2025


Feature 


Spanner supports the `SELECT…FOR UPDATE` query syntax in GoogleSQL and PostgreSQL-dialect databases. When you use the `SELECT` query to scan a table, add a `FOR UPDATE` clause to enable exclusive locks on the scanned data in order to reduce aborts for workloads that operate on the same data concurrently. This is similar to the `LOCK_SCANNED_RANGES` hint ([GoogleSQL](/spanner/docs/reference/standard-sql/query-syntax#statement_hints) and [PostgreSQL](/spanner/docs/reference/postgresql/query-syntax#statement-hints)). For more information, see [Use `SELECT…FOR UPDATE`](/spanner/docs/use-select-for-update).



## January 15, 2025


Feature 


Spanner supports query statistics for previously executed partitioned data manipulation language ([partitioned DML](/spanner/docs/dml-partitioned)) statements. For more information, see [Query statistics](/spanner/docs/introspection/query-statistics).



## January 10, 2025


Feature 


Monitor and troubleshoot queries that are running in your Spanner instance. Active queries are long-running queries that might affect the performance of your instance. Monitoring these queries can help you identify causes of instance latency and high CPU usage. For more information, see [Monitor active queries](/spanner/docs/monitor-active-queries).



## December 12, 2024


Feature 


Spanner supports `IDENTITY` columns. `IDENTITY` columns lets you generate unique integer values for key and non-key columns, and aligns with the ANSI standard. For more information, see [`IDENTITY` columns](/spanner/docs/primary-key-default-value#identity-columns).



## December 02, 2024


Announcement 


- 

[Spanner Graph](/spanner/docs/graph/overview) is Generally Available ([GA](https://berlin.devsitetest.how/products#product-launch-stages)). For more information, see
[Spanner Graph overview](/spanner/docs/graph/overview).

- 

[Spanner Graph](/spanner/docs/graph/overview) supports defining path variables and using path functions. For more information, see [Work with paths](/spanner/docs/graph/work-with-paths).

- 

Information about how Spanner Graph supports the ISO international standard query language for graph databases is available. For more information, see [Spanner Graph and ISO standards](/spanner/docs/graph/iso-standards).

- 

[Spanner Graph](/spanner/docs/graph/overview) supports vector similarity search to find K-nearest neighbors (KNN) and approximate nearest neighbors (ANN). For more information, see [Perform vector similarity search in Spanner Graph](/spanner/docs/graph/perform-vector-similarity-search).

- 

[Full-text search](/spanner/docs/full-text-search) is available in Spanner Graph. For more information, see [Use full-text search with Spanner Graph](/spanner/docs/graph/full-text-search-and-graph).




Feature 


A predefined Identity and Access Management (IAM) role is available that lets you query a Spanner database using Data Boost. For more information, see details about the [Spanner Database Reader with Data Boost IAM role](/spanner/docs/iam#spanner.databaseReaderWithDataBoost) and [Run federated queries with Data Boost](/spanner/docs/databoost/databoost-run-queries).



## November 25, 2024


Feature 


Default backup schedules are available and automatically enabled for all new instances. You can enable or disable default backup schedules in an instance when creating the instance or by editing the instance later. You can also let default backup schedules for new databases in existing instances. You can edit or delete the default backup schedule once it's created.

When enabled, Spanner creates a default backup schedule for every new database created in the instance. The default backup schedule creates a full backup every 24 hours. These backups have a retention period of 7 days.

For more information, see [Default backup schedules](/spanner/docs/backup#default-backup-schedules).



## November 19, 2024


Feature 


Spanner supports the [`ALL_DIFFERENT`](/spanner/docs/reference/standard-sql/graph-operators#all_different_predicate) graph predicate in GoogleSQL-dialect databases. You can use this predicate to see if the graph elements in a list are mutually distinct.



## November 18, 2024


Feature 


You can create Spanner [regional instance configurations](https://berlin.devsitetest.how/spanner/docs/instance-configurations#available-configurations-regional) in Querétaro, Mexico (`northamerica-south1`). For more information, see [Google Cloud locations](https://berlin.devsitetest.how/about/locations) and [Spanner pricing](/spanner/pricing).



## November 05, 2024


Feature 


Spanner supports client-side metrics for Java and Go applications. These metrics can be used with server-side metrics for faster troubleshooting of performance and latency issues.

These metrics are included in the latest Spanner client libraries for the following languages:

- Java in version 6.81.0 and later

- Go in version 1.71.0 and later

For more information, see [View and manage client-side metrics](/spanner/docs/view-manage-client-side-metrics).



## October 28, 2024


Feature 


[Query Optimizer version 8](/spanner/docs/query-optimizer/versions#version-8) is available. Version 7 remains the default optimizer version.



## October 18, 2024


Feature 


Spanner Graph supports the following functions:

- [`DESTINATION_NODE_ID()`](/spanner/docs/reference/standard-sql/graph-gql-functions#destination_node_id): gets a unique identifier for a graph edge's destination node.

- [`ELEMENT_ID()`](/spanner/docs/reference/standard-sql/graph-gql-functions#element_id): gets a unique identifier for a graph element.

- [`SOURCE_NODE_ID()`](/spanner/docs/reference/standard-sql/graph-gql-functions#source_node_id): gets a unique identifier for a graph edge's source node.




Feature 


Spanner supports customer-managed encryption keys (CMEK) to protect databases in custom, dual-region, and multi-region instance configurations. For more information, see [Customer-managed encryption keys (CMEK) overview](/spanner/docs/cmek).



## October 17, 2024


Feature 


Spanner offers [usage statistics](/spanner/docs/introspection/hot-split-statistics) for [database splits](/spanner/docs/schema-and-data-model#database-splits) along with the associated [System insights](/spanner/docs/find-hotspots-in-database) dashboard to help you identify hotspots on affected rows in your database.



Feature 


Directed reads are Generally Available. This feature provides the flexibility to route read-only transactions and single reads to a specific replica type or region in a multi-region instance configuration. For more information, see [Directed reads](/spanner/docs/directed-reads).



## October 10, 2024


Feature 


Spanner lets you create incremental backups through a backup schedule. You can specify when and how often backups are created, and how long they're retained.

An incremental backup contains only the data that has changed since the previous backup. Incremental backups typically consume less storage, and can help reduce your storage costs.

Incremental backups are available on the Enterprise and Enterprise Plus editions.

For more information about incremental backups, see [Backups overview](/spanner/docs/backup#incremental-backups).



Feature 


[Spanner](/spanner/docs) is available on [Database Center](/database-center/docs/overview) in
[Preview](https://berlin.devsitetest.how/products#product-launch-stages). You can track your Spanner resources in the fleet inventory section and the resource table in the Database Center. You can also use Database Center to monitor the following health issues for your Spanner resources:

- Short backup retention 

- Last backup older than 24h

- Not replicating across regions 

For more information about Database Center, see [Database Center overview](/database-center/docs/overview). For more information about health issues supported for Spanner, see [Supported health issues](/database-center/docs/database-health-issues#supported-health-issues).



Feature 


An open source Cassandra to Spanner proxy adapter is available. You can use it to migrate workloads from Cassandra to Spanner without making any changes to your application logic. For more information, see [Cassandra to Spanner proxy adapter](https://github.com/cloudspannerecosystem/cassandra-to-spanner-proxy).



## October 09, 2024


Feature 


Spanner supports a subset of `pg_system_catalog` tables and views. For more information, see [pg_system_catalog tables](/spanner/docs/reference/postgresql/pg-system-catalog-tables) and [pg_system_catalog views](/spanner/docs/reference/postgresql/pg-system-catalog-views).



## October 07, 2024


Feature 


[Full-text search overview](/spanner/docs/full-text-search) is generally available.



Feature 


Spanner lets you create and manage backup schedules. You can use backup schedules to meet your organization's data protection and compliance needs. You can specify the following when creating a backup schedule:

- When and how often your databases are backed up.

- The retention duration of the backups created.

- The encryption type of the backups created.

For more information about backup schedules, see 
[Backups overview](/spanner/docs/backup#backup-schedules).



## October 04, 2024


Feature 


Spanner supports the [`SAFE_TO_JSON`](/spanner/docs/reference/standard-sql/json_functions#safe_to_json) function in GoogleSQL-dialect databases. You can use this function to convert SQL objects to JSON objects. Unlike [`TO_JSON`](/spanner/docs/reference/standard-sql/json_functions#to_json), this function converts invalid JSON types to JSON null values, rather than errors.



## October 03, 2024


Feature 


You can create an [external dataset](/bigquery/docs/spanner-external-datasets) in BigQuery that links to an existing database in Spanner. This feature is in [Preview](https://berlin.devsitetest.how/products/#product-launch-stages).



## October 02, 2024


Feature 


You can perform vector similarity search using the Generally Available K-nearest neighbors (KNN) vector distance functions: 

- `COSINE_DISTANCE()`

- `EUCLIDEAN_DISTANCE()`

- `DOT_PRODUCT()`

For more information, see [Perform vector similarity search in Spanner by finding the K-nearest neighbors](/spanner/docs/find-k-nearest-neighbors).



Feature 


The `FLOAT32` ([GoogleSQL](/spanner/docs/reference/standard-sql/data-types#floating_point_types)) and `float4/real` ([PostgreSQL](/spanner/docs/reference/postgresql/data-types#supported)) data types are Generally Available.



## October 01, 2024


Feature 


Spanner supports end-to-end tracing in preview, along with client-side tracing in the Java and Go client libraries. You can opt-in for end-to-end traces to have more visibility into the application to Spanner latencies.
For more information, see [Trace collection overview](/spanner/docs/tracing-overview).



## September 25, 2024


Feature 


Spanner supports the [`spanner.farm_fingerprint()`](/spanner/docs/reference/postgresql/functions-and-operators#hash-functions) hash function in PostgreSQL-dialect databases.



## September 24, 2024


Feature 


Spanner offers editions, a tier-based pricing model that provides greater flexibility, better cost transparency, and opportunities for cost savings. You can choose between the *Standard*, *Enterprise*, and *Enterprise Plus* editions, letting you pick the right set of capabilities to fit your needs and budget. To learn more, see [Spanner editions overview](/spanner/docs/editions-overview) and this [blog](https://berlin.devsitetest.how/blog/products/databases/announcing-spanner-editions?e=48754805) post.



Feature 


Spanner is enabled for use with Cloud KMS Autokey.

Using keys generated by Autokey can help you consistently align with industry
standards and recommended practices for data security, including the HSM
protection level, separation of duties, key rotation, location, and key
specificity. Keys requested using Autokey function identically to other
Cloud HSM keys with the same settings.

For more information, see [Customer-managed encryption keys (CMEK) overview](/spanner/docs/cmek). To learn more
about Cloud KMS Autokey, see the
[Autokey overview](/kms/docs/autokey-overview).



## August 13, 2024


Feature 


The following [multi-region instance configuration](/spanner/docs/instance-configurations#available-configurations-multi-region) is available in North America - `nam16` (Iowa/Northern Virginia/Columbus).



## August 01, 2024


Feature 


Spanner offers Spanner Graph in [Preview](https://berlin.devsitetest.how/products#product-launch-stages), which unites purpose-built graph database capabilities with Spanner. Spanner Graph includes a graph query interface compatible with the ISO Spanner Graph Language (GQL) standards, and interoperability between relational and graph models. For more information, see the following:

- [Set up and query Spanner Graph using the Google Cloud Dedicated console](/spanner/docs/graph/set-up)

- [Spanner Graph overview](/spanner/docs/graph/overview)

- [Spanner Graph Language reference](/spanner/docs/reference/standard-sql/graph-intro)




Feature 


Spanner full-text search ([Preview](https://berlin.devsitetest.how/products#product-launch-stages)) lets you search a table to find words, phrases, or integers, instead of just searching for exact matches in structured fields. Spanner full-text search capabilities also include making spelling corrections, automating language detection of search input, and ranking search results. To learn more, see the [Full-text search overview](/spanner/docs/full-text-search).



## July 18, 2024


Feature 


Spanner includes the `JSON_ARRAY()` and `JSON_OBJECT()` functions for building JSON types in GoogleSQL. For more information, see [JSON functions in GoogleSQL](/spanner/docs/reference/standard-sql/json_functions).



## July 16, 2024


Feature 


Spanner supports the following GoogleSQL JSON functions:

- [`BOOL_ARRAY`](/spanner/docs/reference/standard-sql/json_functions#bool_array_for_json): Converts a JSON array of booleans to a SQL `ARRAY ` value.

- [`FLOAT32`](/spanner/docs/reference/standard-sql/json_functions#float_for_json): Converts a JSON number to a SQL `FLOAT32` value.

- [`FLOAT32_ARRAY`](/spanner/docs/reference/standard-sql/json_functions#float_array_for_json): Converts a JSON array of numbers to a SQL `ARRAY ` value.

- [`FLOAT64_ARRAY`](/spanner/docs/reference/standard-sql/json_functions#double_array_for_json): Converts a JSON array of numbers to a SQL `ARRAY ` value.

- [`INT64_ARRAY`](/spanner/docs/reference/standard-sql/json_functions#int64_array_for_json): Converts a JSON array of numbers to a SQL `INT64_ARRAY` value.

- [`STRING_ARRAY`](/spanner/docs/reference/standard-sql/json_functions#string_array_for_json): Converts a JSON array of strings to a SQL `ARRAY ` value.




Feature 


Spanner supports the following PostgreSQL JSONB functions:

- `jsonb_array_elements()` 

- `spanner.bool_array()`

- `spanner.float32_array()`

- `spanner.float64_array()`

- `spanner.int64_array()`

- `spanner.string_array()`

For more information, see [JSONB functions](/spanner/docs/reference/postgresql/functions-and-operators#jsonb_functions) and [Spanner specific JSONB functions](/spanner/docs/reference/postgresql/functions-and-operators#spanner-jsonb-functions).



Feature 


Spanner supports the GoogleSQL `PDML_MAX_PARALLELISM` statement-level hint. For more information, see [Statement hints](/spanner/docs/reference/standard-sql/dml-syntax#statement_hints).



Feature 


The following are supported for the `INSERT` statement:

- [`INSERT OR UPDATE`](/spanner/docs/reference/standard-sql/dml-syntax#insert-or-update) and [`INSERT OR IGNORE`](/spanner/docs/reference/standard-sql/dml-syntax#insert-ignore) DML statements support the [`THEN RETURN`](/spanner/docs/reference/standard-sql/dml-syntax#insert-and-then-return) clause in GoogleSQL.

- [`INSERT…ON CONFLICT`](/spanner/docs/reference/postgresql/dml-syntax#on_conflict_clause) DML statement supports the [`RETURNING`](/spanner/docs/reference/postgresql/dml-syntax#insert-returning) clause in PostgreSQL.

- [`THEN RETURN`](/spanner/docs/reference/standard-sql/dml-syntax#insert-and-then-return) supports the `WITH ACTION` clause in GoogleSQL.




Feature 


Spanner supports geo-partitioning (in Preview). You can use geo-partitioning to segment and store rows in your database table across different configurations. For more information, see the [Geo-partitioning overview](/spanner/docs/geo-partitioning).



## July 12, 2024


Feature 


Spanner supports dual-region instance configurations in Australia, Germany, India, and Japan. Dual-region configurations let you replicate data in multiple zones across two regions in a single country. This helps you meet your data residency requirements, while taking advantage of 99.999% availability. For more information, see [Dual-region configurations](/spanner/docs/instance-configurations#dual-region-configurations).



Feature 


Spanner supports the approximate nearest neighbor (ANN) distance functions (`APPROX_COSINE_DISTANCE()`, `APPROX_EUCLIDEAN_DISTANCE()`, and `APPROX_DOT_PRODUCT()`) in the GoogleSQL dialect (in Preview). For tables with a lot of vector data, you can create a vector index using DDL
statements. This accelerates similarity searches and nearest neighbor queries
using these functions in standard SQL, without copying the data to a separate
system. For more information, see [Find approximate nearest neighbors to index and query vector embeddings in Spanner](/spanner/docs/find-approximate-nearest-neighbors).



## July 11, 2024


Feature 


You can use [`EXPORT DATA`](/bigquery/docs/reference/standard-sql/other-statements) statements to [reverse ETL BigQuery data to Spanner](/bigquery/docs/export-to-spanner). This feature is in [Preview](https://berlin.devsitetest.how/products/#product-launch-stages).



## July 03, 2024


Feature 


Multiplexed sessions are generally available. Multiplexed session is a new session management model which simplifies the pool management in clients. For more information, see [Multiplexed sessions](/spanner/docs/sessions#multiplexed_sessions).



## June 20, 2024


Feature 


Named schemas is generally available. With named schemas, you can group database objects in a namespace to avoid naming conflicts and collectively manage their fine-grained access control permissions, see [Named schemas](/spanner/docs/schema-and-data-model#named-schemas).



## June 17, 2024


Feature 


Generated columns don't require the `STORED` attribute. Without this attribute, the generated column is evaluated at query or index time and doesn't require additional storage or write overhead. For more information, see [Create and manage generated columns](/spanner/docs/generated-column/how-to).



## May 31, 2024


Feature 


Spanner supports the protocol buffer data type in GoogleSQL. For more information, see [Work with protocol buffers in GoogleSQL](/spanner/docs/reference/standard-sql/protocol-buffers).