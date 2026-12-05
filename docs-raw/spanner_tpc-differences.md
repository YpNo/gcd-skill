# Spanner in Google Cloud Dedicated versus Google Cloud

Source: https://berlin.devsitetest.how/spanner/docs/tpc-differences
Last updated: 2026-12-03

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












# Spanner in Google Cloud Dedicated versus Google Cloud 

















Spanner is a fully managed, mission-critical database service that
brings together relational, graph, key-value, and search. It offers
transactional consistency at global scale, automatic, synchronous replication
for high availability, and support for two SQL dialects: GoogleSQL
(ANSI 2011 with extensions) and PostgreSQL.
This page describes the differences between the
Google Cloud Dedicated and Google Cloud versions of Spanner.



For more detailed information about Spanner, see the
[Spanner overview](/spanner/docs) and the rest of the
Spanner documentation.




## Key differences



There are some differences between the Google Cloud Dedicated version of Spanner and
the Google Cloud version.
Some notable differences include the following:






- Spanner only supports single region, multi-zone setups in
Google Cloud Dedicated. Therefore, multi-region
features are unavailable, including cross-region backup and restore,
custom instance configurations with optional read-only replicas, moving
instances, asymmetric autoscaling, and the Enterprise Plus edition.

- The following integrations with other Google Cloud Dedicated in Germany services are
unavailable in Google Cloud Dedicated:
Knowledge Catalog, Datastream, Database Migration Service, and
Gemini Enterprise Agent Platform.




A more detailed list of differences is provided in the rest of this section.
If you are already familiar with Google Cloud, we recommend that you review these
differences carefully, particularly before designing an application to run on
Google Cloud Dedicated. We also recommend reviewing the [
general differences between Google Cloud Dedicated and Google Cloud](/docs/overview/tpc-key-differences).




If you would like to use a particular Spanner feature that isn't currently
available in Google Cloud Dedicated, contact
[Google Cloud Dedicated support](/docs/overview/gcd-support).
To be notified when new features roll out in Google Cloud Dedicated, subscribe to the
[release notes](/release-notes). Unless otherwise specified, features that are in preview are not available in
Google Cloud Dedicated.




### Availability and disaster recovery



| 
**Regional disaster recovery**
| 
Spanner only supports single
region, multi-zone setups in
Google Cloud Dedicated. Cross-region backup and
restore isn't available.
| 
|

| 
**Multi-region replication**
| 
Spanner doesn't support
multi-region configurations in Google Cloud Dedicated.
| 
|

| 
**Move instance**
| 
Spanner doesn't support moving instances in
Google Cloud Dedicated.
| 
|


### Cost management



| 
**Cost saving features**
| 
Committed use discounts (CUDs) aren't available in
Google Cloud Dedicated. | 
|


### Editions



| 
**Spanner editions**
| 
Spanner only supports Standard and Enterprise editions
in Google Cloud Dedicated. The Enterprise Plus
edition isn't available. For more information, see
[Spanner editions](/spanner/docs/editions-overview).
| 
|


### Integrations



| 
**Knowledge Catalog**
| 
Spanner doesn't support Knowledge Catalog
integration in Google Cloud Dedicated.
| 
|

| 
**Datastream**
| 
Spanner doesn't support Datastream
integration in Google Cloud Dedicated.
| 
|

| 
**Database Migration Service**
| 
Spanner doesn't support the Database Migration Service
integration in Google Cloud Dedicated.
| 
|

| 
**Full-text search**
| 
The enhanced query mode for full-text search isn't available in
Google Cloud Dedicated.
| 
|

| 
**Agent Platform**
| 
Agent Platform isn't available in
Google Cloud Dedicated.
| 
|

| 
**Managed autoscaler**
| 
Spanner doesn't support asymmetric autoscaling in
Google Cloud Dedicated.
| 
|


### Security and access control



| 
**Key Access Justifications**
| 
Key Access Justifications aren't available in
Google Cloud Dedicated.
| 
|

| 
**Cloud HSM**
| 
Cloud HSM isn't available in
Google Cloud Dedicated.
| 
|





## Related guides



The following information might also affect how you use and design for Spanner
in Google Cloud Dedicated in Germany. These guides include general information about working in Google Cloud Dedicated,
including documentation, security and access control, billing, tooling, and service usage.



For details about other services and features in Google Cloud Dedicated and their differences from
their Google Cloud counterparts, see the [product list.](https://berlin.devsitetest.how/products)





- 


[Google Cloud Dedicated in Germany overview](/docs/overview/tpc-overview)




- 


[Key differences between Google Cloud Dedicated in Germany and Google Cloud](/docs/overview/tpc-key-differences)