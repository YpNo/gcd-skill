# Spanner in Cloud de Confiance versus Google Cloud

Source: https://documentation.s3ns.fr/spanner/docs/tpc-differences
Last updated: 2026-12-03

- 





[

Home

](https://documentation.s3ns.fr/)






- 








[

Documentation

](https://documentation.s3ns.fr/docs)






- 








[

Databases

](https://documentation.s3ns.fr/docs/databases)






- 








[

Spanner

](https://documentation.s3ns.fr/spanner/docs)






- 








[

Guides

](https://documentation.s3ns.fr/spanner/docs/create-query-database-console)












# Spanner in Cloud de Confiance versus Google Cloud 

















Spanner is a fully managed, mission-critical database service that
brings together relational, graph, key-value, and search. It offers
transactional consistency at global scale, automatic, synchronous replication
for high availability, and support for two SQL dialects: GoogleSQL
(ANSI 2011 with extensions) and PostgreSQL.
This page describes the differences between the
Cloud de Confiance and Google Cloud versions of Spanner.



For more detailed information about Spanner, see the
[Spanner overview](/spanner/docs) and the rest of the
Spanner documentation.




## Key differences



There are some differences between the Cloud de Confiance version of Spanner and
the Google Cloud version.
Some notable differences include the following:






- Spanner only supports single region, multi-zone setups in
Cloud de Confiance. Therefore, multi-region
features are unavailable, including cross-region backup and restore,
custom instance configurations with optional read-only replicas, moving
instances, asymmetric autoscaling, and the Enterprise Plus edition.

- The following integrations with other Cloud de Confiance by S3NS services are
unavailable in Cloud de Confiance:
Knowledge Catalog, Datastream, Database Migration Service, and
Gemini Enterprise Agent Platform.




A more detailed list of differences is provided in the rest of this section.
If you are already familiar with Google Cloud, we recommend that you review these
differences carefully, particularly before designing an application to run on
Cloud de Confiance. We also recommend reviewing the [
general differences between Cloud de Confiance and Google Cloud](/docs/overview/tpc-key-differences).




If you would like to use a particular Spanner feature that isn't currently
available in Cloud de Confiance, contact
[Cloud de Confiance support](https://support.s3ns.fr).
To be notified when new features roll out in Cloud de Confiance, subscribe to the
[release notes](/release-notes). Unless otherwise specified, features that are in preview are not available in
Cloud de Confiance.




### Availability and disaster recovery



| 
**Regional disaster recovery**
| 
Spanner only supports single
region, multi-zone setups in
Cloud de Confiance. Cross-region backup and
restore isn't available.
| 
|

| 
**Multi-region replication**
| 
Spanner doesn't support
multi-region configurations in Cloud de Confiance.
| 
|

| 
**Move instance**
| 
Spanner doesn't support moving instances in
Cloud de Confiance.
| 
|


### Cost management



| 
**Cost saving features**
| 
Committed use discounts (CUDs) aren't available in
Cloud de Confiance. | 
|


### Editions



| 
**Spanner editions**
| 
Spanner only supports Standard and Enterprise editions
in Cloud de Confiance. The Enterprise Plus
edition isn't available. For more information, see
[Spanner editions](/spanner/docs/editions-overview).
| 
|


### Integrations



| 
**Knowledge Catalog**
| 
Spanner doesn't support Knowledge Catalog
integration in Cloud de Confiance.
| 
|

| 
**Datastream**
| 
Spanner doesn't support Datastream
integration in Cloud de Confiance.
| 
|

| 
**Database Migration Service**
| 
Spanner doesn't support the Database Migration Service
integration in Cloud de Confiance.
| 
|

| 
**Full-text search**
| 
The enhanced query mode for full-text search isn't available in
Cloud de Confiance.
| 
|

| 
**Agent Platform**
| 
Agent Platform isn't available in
Cloud de Confiance.
| 
|

| 
**Managed autoscaler**
| 
Spanner doesn't support asymmetric autoscaling in
Cloud de Confiance.
| 
|


### Security and access control



| 
**Key Access Justifications**
| 
Key Access Justifications aren't available in
Cloud de Confiance.
| 
|

| 
**Cloud HSM**
| 
Cloud HSM isn't available in
Cloud de Confiance.
| 
|





## Related guides



The following information might also affect how you use and design for Spanner
in Cloud de Confiance by S3NS. These guides include general information about working in Cloud de Confiance,
including documentation, security and access control, billing, tooling, and service usage.



For details about other services and features in Cloud de Confiance and their differences from
their Google Cloud counterparts, see the [product list.](https://documentation.s3ns.fr/products)





- 


[Cloud de Confiance by S3NS overview](/docs/overview/tpc-overview)




- 


[Key differences between Cloud de Confiance by S3NS and Google Cloud](/docs/overview/tpc-key-differences)