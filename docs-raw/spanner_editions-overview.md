# Spanner editions overview

Source: https://berlin.devsitetest.how/spanner/docs/editions-overview
Last updated: 2026-12-09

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

Guides

](https://berlin.devsitetest.how/spanner/docs/create-query-database-console)












# Spanner editions overview 
















This page describes Spanner editions and its key features.

Spanner editions is a tier-based pricing model that provides different
capabilities at different price points. Spanner offers the
following editions to support your various business and
application needs:

- 

**Standard edition**: provides a comprehensive suite of established
capabilities that include all of the features that are Generally Available
(GA) prior to September 24, 2024 along with selected additional
capabilities, such as reverse ETL from BigQuery and scheduled
backups, in single-region (regional) instance configurations.

- 

**Enterprise edition**: builds on the Standard edition and
offers multi-model capabilities including Spanner Graph, full-text
search, and Vector Search. It also offers enhanced operational
simplicity and data protection using managed autoscaling and incremental
backups.

- 

**Enterprise Plus edition**: designed for the most demanding
workloads that require 99.999% availability with multi-region instance
configurations and geo-partitioning support. This tier includes all
Standard edition and Enterprise edition features.

## Editions features

The following table lists the features available for each edition.




| 
| 
Standard | 
Enterprise | 
Enterprise Plus | 
|




| 

[Configurations](/spanner/docs/instance-configurations)
| 
Regional | 
Regional 
Optional custom read-only replicas | 
Regional, dual-region, and multi-region 
Optional custom read-only replicas | 
|

| 
Multi-model capabilities | 

Relational ([GoogleSQL](/spanner/docs/reference/standard-sql/overview), [PostgreSQL](/spanner/docs/reference/postgresql/overview)) 

[Key-value](/spanner/docs/non-relational/overview)
| 

Relational ([GoogleSQL](/spanner/docs/reference/standard-sql/overview), [PostgreSQL](/spanner/docs/reference/postgresql/overview)) 

[Key-value](/spanner/docs/non-relational/overview) 

[Spanner Graph](/spanner/docs/graph/overview)
| 

Relational ([GoogleSQL](/spanner/docs/reference/standard-sql/overview), [PostgreSQL](/spanner/docs/reference/postgresql/overview)) 

[Key-value](/spanner/docs/non-relational/overview) 

[Spanner Graph](/spanner/docs/graph/overview)
| 
|

| 
Search capabilities | 
— | 

[Full-text search](/spanner/docs/full-text-search) 

Vector search ([KNN](/spanner/docs/find-k-nearest-neighbors), [ANN](/spanner/docs/find-approximate-nearest-neighbors))
| 

[Full-text search](/spanner/docs/full-text-search) 

Vector search ([KNN](/spanner/docs/find-k-nearest-neighbors), [ANN](/spanner/docs/find-approximate-nearest-neighbors))
| 
|

| 
Resource management | 

[Open source Autoscaler](/spanner/docs/autoscaler-tool-overview)
| 

[Open source Autoscaler](/spanner/docs/autoscaler-tool-overview) 

[Managed autoscaler](/spanner/docs/managed-autoscaler) 

[Asymmetric read-only autoscaling](/spanner/docs/managed-autoscaler#asymmetric-read-only-autoscaling) 

[Locality groups](/spanner/docs/create-manage-locality-groups) 

[Tiered storage](/spanner/docs/tiered-storage)
| 

[Open source Autoscaler](/spanner/docs/autoscaler-tool-overview) 

[Managed autoscaler](/spanner/docs/managed-autoscaler) 

[Asymmetric read-only autoscaling](/spanner/docs/managed-autoscaler#asymmetric-read-only-autoscaling) 

[Locality groups](/spanner/docs/create-manage-locality-groups) 

[Tiered storage](/spanner/docs/tiered-storage) 

[Geo-partitioning](/spanner/docs/geo-partitioning)
| 
|

| 
Analytics | 

[BigQuery federation](/bigquery/docs/spanner-federated-queries) 

[Spanner Data Boost](/spanner/docs/databoost/databoost-overview) 

[Reverse ETL (BigQuery to Spanner)](/bigquery/docs/export-to-spanner)
| 

[Columnar engine](/spanner/docs/columnar-engine) 

[BigQuery federation](/bigquery/docs/spanner-federated-queries) 

[Data Boost](/spanner/docs/databoost/databoost-overview) 

[Reverse ETL (BigQuery to Spanner)](/bigquery/docs/export-to-spanner)
| 

[Columnar engine](/spanner/docs/columnar-engine) 

[BigQuery federation](/bigquery/docs/spanner-federated-queries) 

[Data Boost](/spanner/docs/databoost/databoost-overview) 

[Reverse ETL (BigQuery to Spanner)](/bigquery/docs/export-to-spanner)
| 
|

| 
Messaging | 
— | 

[Spanner queues](/spanner/docs/queues/queues-overview)
| 

[Spanner queues](/spanner/docs/queues/queues-overview)
| 
|

| 
Data protection | 

[Standard backups](/spanner/docs/backup) 

[7-day PITR](/spanner/docs/pitr) 

[Scheduled backups](/spanner/docs/backup#backup-schedules)
| 

[Standard backups](/spanner/docs/backup) 

[7-day PITR](/spanner/docs/pitr) 

[Scheduled backups](/spanner/docs/backup#backup-schedules) 

[Incremental backups](/spanner/docs/backup#incremental-backups)
| 

[Standard backups](/spanner/docs/backup) 

[7-day PITR](/spanner/docs/pitr) 

[Scheduled backups](/spanner/docs/backup#backup-schedules) 

[Incremental backups](/spanner/docs/backup#incremental-backups)
| 
|




## What you need to do

If you haven't selected an edition for your legacy Spanner
instance, it has automatically upgraded to the lowest edition that matches your
usage pattern to avoid workload disruption.

In general:

- Regional instances upgraded to the Standard edition.

- Regional instances with additional configurable read-only replicas or
those using Enterprise edition features upgraded to the
Enterprise edition.

- Dual-region and multi-region instances, or those using
Enterprise Plus edition features, upgraded to the
Enterprise Plus edition.

If you are a Spanner customer under Google Cloud Dedicated in Germany commitments
with discounts on legacy SKUs, **no action is required on your part.** You can
continue to use legacy SKUs until the expiration of your contract. You also have
the option to upgrade to Spanner editions. We recommend contacting your
sales team to understand your existing contractual obligation and renew your
contracts to include the new editions SKUs, so you can
optimize your total cost of ownership and get access to new capabilities that
are only offered in editions.

## Monitor edition feature usage

You can monitor the usage of Enterprise edition and
Enterprise Plus edition edition features in your instance. To
do so, use the
[Feature usage](/monitoring/api/metrics_gcp_p_z#gcp-spanner)
(`instance/edition/feature_usage`) monitoring metric. The following features are
shown in this metric when you use them in your instance.

- Asymmetric autoscaling

- Columnar engine

- Full-text search

- Geo-partitioning

- Incremental backups: includes backup schedules that create incremental
backups

- KNN vector search: includes use of the KNN vector distance functions

- Managed autoscaler

- Spanner Graph

- Spanner queues

- Tiered storage: includes use of locality groups, including locality groups
that only use SSD storage, and changes to the `default` locality group

- Vector search: includes vector indexes, which ANN vector distance functions
use

To view the edition feature usage metric in the Google Cloud Dedicated console, follow these
steps:

- 

In the Google Cloud Dedicated console, go to **Monitoring**:

[Go to Monitoring](https://console.cloud.berlin-build0.goog/monitoring) 

- 

In the navigation menu, select **Metrics explorer**.

- 

In the **Metric** field, click the **Select a metric** drop-down.

- 

In the **Filter by resource or metric name** field, select
**Cloud Spanner Instance > Instance > Feature usage**, and
then click **Apply**.

- 

In the **Aggregation** field, select **Unaggregated**.

- 

Select **Table** or **Both** as the table type instead of Chart.

The table lists each higher-tier edition feature that is being used by your
instance and database.

Optionally, you can click view_column 
**Column display options** to display or hide columns to display in the
table. The `name` column should generally be ignored in favor of
`instance_id`, `instance_config`, `database` and `feature`.

To see a full list of Google Cloud Dedicated metrics, see
[Google Cloud Dedicated metrics](/monitoring/api/metrics_gcp).

## Frequently asked questions


**Can I upgrade my instance?** 
Yes, you can [upgrade your instance](/spanner/docs/create-manage-instances#upgrade-edition)
to the Enterprise edition or Enterprise Plus edition.
There is no data migration involved when you change the edition of your
instance. The edition upgrade takes approximately 10 minutes to complete
with zero downtime. 
**Can I downgrade my instance?** 
Yes, you can [downgrade your instance](/spanner/docs/create-manage-instances#downgrade-edition)
to a lower-tier edition. You must stop using the higher-tier edition
features in order to downgrade. There is no data migration involved when you
change the edition of your instance. The edition downgrade takes
approximately 10 minutes to complete with zero downtime. 
**Will granular instances continue to be supported with editions?** 
Yes, granular instances are supported in all Spanner editions. The
minimum compute capacity you can set for an instance is 100 processing
units. Some features, such as the
[managed autoscaler](/spanner/docs/managed-autoscaler), require at least
1 node (1,000 processing units). 
**Will my instance undergo data migration when it upgrades to editions?** 
No, your instance doesn't undergo data migration when it upgrades to
editions. This is a configuration change. 


**How do I stop using Enterprise edition or
Enterprise Plus edition features in order to downgrade my instance's
edition?**

- 

Enterprise edition and Enterprise Plus edition features:

- Custom read-only replicas: [Move your instance](/spanner/docs/move-instance)
to a regional instance configuration or [delete your instance](/spanner/docs/create-manage-instances#delete-instance).

- Spanner Graph: [Delete all property graph schemas](/spanner/docs/graph/create-update-drop-schema#drop-property-graph-schema)
in your instance.

- Full-text search: [Delete all search indexes](/spanner/docs/reference/standard-sql/data-definition-language#drop-search-index)
in your instance.

- Vector search: Stop using all [KNN](/spanner/docs/find-k-nearest-neighbors)
and [ANN](/spanner/docs/find-approximate-nearest-neighbors) distance
functions, and [delete all vector indexes](/spanner/docs/reference/standard-sql/data-definition-language#drop-vector-index)
in your instance. Schema objects that use KNN distance functions, such
as views, generated columns, column default values, and check
constraints block the downgrade, so you must alter or drop them. KNN
distance functions in queries don't block the downgrade, but those
queries fail after the downgrade.

- Managed autoscaler: Change your instance from using the managed autoscaler
to [use manual scaling](/spanner/docs/create-manage-instances#remove-managed-autoscaler).

- Spanner queues: [Delete all queues](/spanner/docs/reference/standard-sql/data-definition-language#drop-queue)
in your instance. Deleting a queue also deletes any messages in the
queue, so have your receivers process all pending messages first.

- Tiered storage and locality groups: Remove locality group assignments
from your tables, columns, and indexes,
[delete all locality groups](/spanner/docs/create-manage-locality-groups#delete-locality-group)
other than `default`, and reset any changes to the `default` locality
group. This applies to all locality groups, including locality groups
that only use SSD storage.

- Incremental backups: [Delete all backup schedules](/spanner/docs/backup/create-manage-backup-schedules#delete-backup-schedule)
that create incremental backups. Existing incremental backups don't block
the downgrade.

- Columnar engine: Clear the `columnar_policy` option on all databases,
tables, and indexes in your instance by setting the option to `NULL`.
Setting the option to `'disabled'` doesn't clear it. For more
information, see
[Configure Spanner columnar engine](/spanner/docs/configure-columnar-engine).

- 

Enterprise Plus edition only features:

- Dual-region and multi-region instance configurations: [Move your instance](/spanner/docs/move-instance)
to a regional instance configuration or [delete your instance](/spanner/docs/create-manage-instances#delete-instance).

- Geo-partitioning: [Delete all partitions](/spanner/docs/create-manage-partitions#delete-partition)
in your instance.

## What's next

- Learn how to [create and manage your instances](/spanner/docs/create-manage-instances).