# Cloud Spanner API

Source: https://berlin.devsitetest.how/spanner/docs/reference/rest
Last updated: 2026-11-13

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

Reference

](https://berlin.devsitetest.how/spanner/docs/apis)












# Cloud Spanner API 




















Cloud Spanner is a managed, mission-critical, globally consistent and scalable relational database service.




- [REST Resource: v1.projects.instanceConfigOperations](#v1.projects.instanceConfigOperations)

- [REST Resource: v1.projects.instanceConfigs](#v1.projects.instanceConfigs)

- [REST Resource: v1.projects.instanceConfigs.operations](#v1.projects.instanceConfigs.operations)

- [REST Resource: v1.projects.instanceConfigs.ssdCaches.operations](#v1.projects.instanceConfigs.ssdCaches.operations)

- [REST Resource: v1.projects.instances](#v1.projects.instances)

- [REST Resource: v1.projects.instances.backupOperations](#v1.projects.instances.backupOperations)

- [REST Resource: v1.projects.instances.backups](#v1.projects.instances.backups)

- [REST Resource: v1.projects.instances.backups.operations](#v1.projects.instances.backups.operations)

- [REST Resource: v1.projects.instances.databaseOperations](#v1.projects.instances.databaseOperations)

- [REST Resource: v1.projects.instances.databases](#v1.projects.instances.databases)

- [REST Resource: v1.projects.instances.databases.backupSchedules](#v1.projects.instances.databases.backupSchedules)

- [REST Resource: v1.projects.instances.databases.databaseRoles](#v1.projects.instances.databases.databaseRoles)

- [REST Resource: v1.projects.instances.databases.operations](#v1.projects.instances.databases.operations)

- [REST Resource: v1.projects.instances.databases.sessions](#v1.projects.instances.databases.sessions)

- [REST Resource: v1.projects.instances.instancePartitionOperations](#v1.projects.instances.instancePartitionOperations)

- [REST Resource: v1.projects.instances.instancePartitions](#v1.projects.instances.instancePartitions)

- [REST Resource: v1.projects.instances.instancePartitions.operations](#v1.projects.instances.instancePartitions.operations)

- [REST Resource: v1.projects.instances.operations](#v1.projects.instances.operations)

- [REST Resource: v1.scans](#v1.scans)





## Service: spanner.googleapis.com



To call this service, we recommend that you use the Google-provided [client libraries](https://berlin.devsitetest.how/apis/docs/client-libraries-explained). If your application needs to use your own libraries to call this service, use the following information when you make the API requests.



### Discovery document



A [Discovery Document](https://apis-berlin-build0.goog/discovery/v1/reference/apis) is a machine-readable specification for describing and consuming REST APIs. It is used to build client libraries, IDE plugins, and other tools that interact with Google APIs. One service may provide multiple discovery documents. This service provides the following discovery document:




- [https://spanner.apis-berlin-build0.goog/$discovery/rest?version=v1](https://spanner.apis-berlin-build0.goog/$discovery/rest?version=v1)





### Service endpoint



A [service endpoint](https://berlin.devsitetest.how/apis/design/glossary#api_service_endpoint) is a base URL that specifies the network address of an API service. One service might have multiple service endpoints. This service has the following service endpoint and all URIs below are relative to this service endpoint:




- `https://spanner.apis-berlin-build0.goog`






## REST Resource: [v1.projects.instanceConfigOperations](/spanner/docs/reference/rest/v1/projects.instanceConfigOperations)









| 
Methods | 
|



| 

`[list](/spanner/docs/reference/rest/v1/projects.instanceConfigOperations/list)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.ListInstanceConfigOperations` is not available in Google Cloud Dedicated in Germany. | 
|






## REST Resource: [v1.projects.instanceConfigs](/spanner/docs/reference/rest/v1/projects.instanceConfigs)









| 
Methods | 
|



| 

`[get](/spanner/docs/reference/rest/v1/projects.instanceConfigs/get)` | 

`GET /v1/{name=projects/*/instanceConfigs/*}` 

Gets information about a particular instance configuration. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instanceConfigs/list)` | 

`GET /v1/{parent=projects/*}/instanceConfigs` 

Lists the supported instance configurations for a given project. | 
|

| 

`[create](/spanner/docs/reference/rest/v1/projects.instanceConfigs/create)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.CreateInstanceConfig` is not available in Google Cloud Dedicated in Germany. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instanceConfigs/delete)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.DeleteInstanceConfig` is not available in Google Cloud Dedicated in Germany. | 
|

| 

`[patch](/spanner/docs/reference/rest/v1/projects.instanceConfigs/patch)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.UpdateInstanceConfig` is not available in Google Cloud Dedicated in Germany. | 
|






## REST Resource: [v1.projects.instanceConfigs.operations](/spanner/docs/reference/rest/v1/projects.instanceConfigs.operations)









| 
Methods | 
|



| 

`[cancel](/spanner/docs/reference/rest/v1/projects.instanceConfigs.operations/cancel)` | 

`POST /v1/{name=projects/*/instanceConfigs/*/operations/*}:cancel` 

Starts asynchronous cancellation on a long-running operation. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instanceConfigs.operations/delete)` | 

`DELETE /v1/{name=projects/*/instanceConfigs/*/operations/*}` 

Deletes a long-running operation. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instanceConfigs.operations/get)` | 

`GET /v1/{name=projects/*/instanceConfigs/*/operations/*}` 

Gets the latest state of a long-running operation. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instanceConfigs.operations/list)` | 

`GET /v1/{name=projects/*/instanceConfigs/*/operations}` 

Lists operations that match the specified filter in the request. | 
|






## REST Resource: [v1.projects.instanceConfigs.ssdCaches.operations](/spanner/docs/reference/rest/v1/projects.instanceConfigs.ssdCaches.operations)









| 
Methods | 
|



| 

`[cancel](/spanner/docs/reference/rest/v1/projects.instanceConfigs.ssdCaches.operations/cancel)` | 

`POST /v1/{name=projects/*/instanceConfigs/*/ssdCaches/*/operations/*}:cancel` 

Starts asynchronous cancellation on a long-running operation. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instanceConfigs.ssdCaches.operations/delete)` | 

`DELETE /v1/{name=projects/*/instanceConfigs/*/ssdCaches/*/operations/*}` 

Deletes a long-running operation. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instanceConfigs.ssdCaches.operations/get)` | 

`GET /v1/{name=projects/*/instanceConfigs/*/ssdCaches/*/operations/*}` 

Gets the latest state of a long-running operation. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instanceConfigs.ssdCaches.operations/list)` | 

`GET /v1/{name=projects/*/instanceConfigs/*/ssdCaches/*/operations}` 

Lists operations that match the specified filter in the request. | 
|






## REST Resource: [v1.projects.instances](/spanner/docs/reference/rest/v1/projects.instances)









| 
Methods | 
|



| 

`[create](/spanner/docs/reference/rest/v1/projects.instances/create)` | 

`POST /v1/{parent=projects/*}/instances` 

Creates an instance and begins preparing it to begin serving. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances/delete)` | 

`DELETE /v1/{name=projects/*/instances/*}` 

Deletes an instance. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances/get)` | 

`GET /v1/{name=projects/*/instances/*}` 

Gets information about a particular instance. | 
|

| 

`[getIamPolicy](/spanner/docs/reference/rest/v1/projects.instances/getIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*}:getIamPolicy` 

Gets the access control policy for an instance resource. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances/list)` | 

`GET /v1/{parent=projects/*}/instances` 

Lists all instances in the given project. | 
|

| 

`[patch](/spanner/docs/reference/rest/v1/projects.instances/patch)` | 

`PATCH /v1/{instance.name=projects/*/instances/*}` 

Updates an instance, and begins allocating or releasing resources as requested. | 
|

| 

`[setIamPolicy](/spanner/docs/reference/rest/v1/projects.instances/setIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*}:setIamPolicy` 

Sets the access control policy on an instance resource. | 
|

| 

`[testIamPermissions](/spanner/docs/reference/rest/v1/projects.instances/testIamPermissions)` | 

`POST /v1/{resource=projects/*/instances/*}:testIamPermissions` 

Returns permissions that the caller has on the specified instance resource. | 
|

| 

`[move](/spanner/docs/reference/rest/v1/projects.instances/move)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.MoveInstance` is not available in Google Cloud Dedicated in Germany. | 
|






## REST Resource: [v1.projects.instances.backupOperations](/spanner/docs/reference/rest/v1/projects.instances.backupOperations)









| 
Methods | 
|



| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.backupOperations/list)` | 

`GET /v1/{parent=projects/*/instances/*}/backupOperations` 

Lists the backup long-running operations in the given instance. | 
|






## REST Resource: [v1.projects.instances.backups](/spanner/docs/reference/rest/v1/projects.instances.backups)









| 
Methods | 
|



| 

`[copy](/spanner/docs/reference/rest/v1/projects.instances.backups/copy)` | 

`POST /v1/{parent=projects/*/instances/*}/backups:copy` 

Starts copying a Cloud Spanner Backup. | 
|

| 

`[create](/spanner/docs/reference/rest/v1/projects.instances.backups/create)` | 

`POST /v1/{parent=projects/*/instances/*}/backups` 

Starts creating a new Cloud Spanner Backup. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.backups/delete)` | 

`DELETE /v1/{name=projects/*/instances/*/backups/*}` 

Deletes a pending or completed `[Backup](/spanner/docs/reference/rest/v1/projects.instances.backups#Backup)`. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.backups/get)` | 

`GET /v1/{name=projects/*/instances/*/backups/*}` 

Gets metadata on a pending or completed `[Backup](/spanner/docs/reference/rest/v1/projects.instances.backups#Backup)`. | 
|

| 

`[getIamPolicy](/spanner/docs/reference/rest/v1/projects.instances.backups/getIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*/backups/*}:getIamPolicy` 

Gets the access control policy for a database or backup resource. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.backups/list)` | 

`GET /v1/{parent=projects/*/instances/*}/backups` 

Lists completed and pending backups. | 
|

| 

`[patch](/spanner/docs/reference/rest/v1/projects.instances.backups/patch)` | 

`PATCH /v1/{backup.name=projects/*/instances/*/backups/*}` 

Updates a pending or completed `[Backup](/spanner/docs/reference/rest/v1/projects.instances.backups#Backup)`. | 
|

| 

`[setIamPolicy](/spanner/docs/reference/rest/v1/projects.instances.backups/setIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*/backups/*}:setIamPolicy` 

Sets the access control policy on a database or backup resource. | 
|

| 

`[testIamPermissions](/spanner/docs/reference/rest/v1/projects.instances.backups/testIamPermissions)` | 

`POST /v1/{resource=projects/*/instances/*/backups/*}:testIamPermissions` 

Returns permissions that the caller has on the specified database or backup resource. | 
|






## REST Resource: [v1.projects.instances.backups.operations](/spanner/docs/reference/rest/v1/projects.instances.backups.operations)









| 
Methods | 
|



| 

`[cancel](/spanner/docs/reference/rest/v1/projects.instances.backups.operations/cancel)` | 

`POST /v1/{name=projects/*/instances/*/backups/*/operations/*}:cancel` 

Starts asynchronous cancellation on a long-running operation. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.backups.operations/delete)` | 

`DELETE /v1/{name=projects/*/instances/*/backups/*/operations/*}` 

Deletes a long-running operation. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.backups.operations/get)` | 

`GET /v1/{name=projects/*/instances/*/backups/*/operations/*}` 

Gets the latest state of a long-running operation. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.backups.operations/list)` | 

`GET /v1/{name=projects/*/instances/*/backups/*/operations}` 

Lists operations that match the specified filter in the request. | 
|






## REST Resource: [v1.projects.instances.databaseOperations](/spanner/docs/reference/rest/v1/projects.instances.databaseOperations)









| 
Methods | 
|



| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.databaseOperations/list)` | 

`GET /v1/{parent=projects/*/instances/*}/databaseOperations` 

Lists database longrunning-operations. | 
|






## REST Resource: [v1.projects.instances.databases](/spanner/docs/reference/rest/v1/projects.instances.databases)









| 
Methods | 
|



| 

`[addSplitPoints](/spanner/docs/reference/rest/v1/projects.instances.databases/addSplitPoints)` | 

`POST /v1/{database=projects/*/instances/*/databases/*}:addSplitPoints` 

Adds split points to specified tables and indexes of a database. | 
|

| 

`[create](/spanner/docs/reference/rest/v1/projects.instances.databases/create)` | 

`POST /v1/{parent=projects/*/instances/*}/databases` 

Creates a new Spanner database and starts to prepare it for serving. | 
|

| 

`[dropDatabase](/spanner/docs/reference/rest/v1/projects.instances.databases/dropDatabase)` | 

`DELETE /v1/{database=projects/*/instances/*/databases/*}` 

Drops (aka deletes) a Cloud Spanner database. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.databases/get)` | 

`GET /v1/{name=projects/*/instances/*/databases/*}` 

Gets the state of a Cloud Spanner database. | 
|

| 

`[getDdl](/spanner/docs/reference/rest/v1/projects.instances.databases/getDdl)` | 

`GET /v1/{database=projects/*/instances/*/databases/*}/ddl` 

Returns the schema of a Cloud Spanner database as a list of formatted DDL statements. | 
|

| 

`[getIamPolicy](/spanner/docs/reference/rest/v1/projects.instances.databases/getIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*/databases/*}:getIamPolicy` 

Gets the access control policy for a database or backup resource. | 
|

| 

`[getScans](/spanner/docs/reference/rest/v1/projects.instances.databases/getScans)` | 

`GET /v1/{name=projects/*/instances/*/databases/*}/scans` 

Request a specific scan with Database-specific data for Cloud Key Visualizer. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.databases/list)` | 

`GET /v1/{parent=projects/*/instances/*}/databases` 

Lists Cloud Spanner databases. | 
|

| 

`[patch](/spanner/docs/reference/rest/v1/projects.instances.databases/patch)` | 

`PATCH /v1/{database.name=projects/*/instances/*/databases/*}` 

Updates a Cloud Spanner database. | 
|

| 

`[restore](/spanner/docs/reference/rest/v1/projects.instances.databases/restore)` | 

`POST /v1/{parent=projects/*/instances/*}/databases:restore` 

Create a new database by restoring from a completed backup. | 
|

| 

`[setIamPolicy](/spanner/docs/reference/rest/v1/projects.instances.databases/setIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*/databases/*}:setIamPolicy` 

Sets the access control policy on a database or backup resource. | 
|

| 

`[testIamPermissions](/spanner/docs/reference/rest/v1/projects.instances.databases/testIamPermissions)` | 

`POST /v1/{resource=projects/*/instances/*/databases/*}:testIamPermissions` 

Returns permissions that the caller has on the specified database or backup resource. | 
|

| 

`[updateDdl](/spanner/docs/reference/rest/v1/projects.instances.databases/updateDdl)` | 

`PATCH /v1/{database=projects/*/instances/*/databases/*}/ddl` 

Updates the schema of a Cloud Spanner database by creating/altering/dropping tables, columns, indexes, etc. | 
|

| 

`[changequorum](/spanner/docs/reference/rest/v1/projects.instances.databases/changequorum)` | 

The method `google.spanner.admin.database.v1.DatabaseAdmin.ChangeQuorum` is not available in Google Cloud Dedicated in Germany. | 
|






## REST Resource: [v1.projects.instances.databases.backupSchedules](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules)









| 
Methods | 
|



| 

`[create](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/create)` | 

`POST /v1/{parent=projects/*/instances/*/databases/*}/backupSchedules` 

Creates a new backup schedule. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/delete)` | 

`DELETE /v1/{name=projects/*/instances/*/databases/*/backupSchedules/*}` 

Deletes a backup schedule. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/get)` | 

`GET /v1/{name=projects/*/instances/*/databases/*/backupSchedules/*}` 

Gets backup schedule for the input schedule name. | 
|

| 

`[getIamPolicy](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/getIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*/databases/*/backupSchedules/*}:getIamPolicy` 

Gets the access control policy for a database or backup resource. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/list)` | 

`GET /v1/{parent=projects/*/instances/*/databases/*}/backupSchedules` 

Lists all the backup schedules for the database. | 
|

| 

`[patch](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/patch)` | 

`PATCH /v1/{backupSchedule.name=projects/*/instances/*/databases/*/backupSchedules/*}` 

Updates a backup schedule. | 
|

| 

`[setIamPolicy](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/setIamPolicy)` | 

`POST /v1/{resource=projects/*/instances/*/databases/*/backupSchedules/*}:setIamPolicy` 

Sets the access control policy on a database or backup resource. | 
|

| 

`[testIamPermissions](/spanner/docs/reference/rest/v1/projects.instances.databases.backupSchedules/testIamPermissions)` | 

`POST /v1/{resource=projects/*/instances/*/databases/*/backupSchedules/*}:testIamPermissions` 

Returns permissions that the caller has on the specified database or backup resource. | 
|






## REST Resource: [v1.projects.instances.databases.databaseRoles](/spanner/docs/reference/rest/v1/projects.instances.databases.databaseRoles)









| 
Methods | 
|



| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.databases.databaseRoles/list)` | 

`GET /v1/{parent=projects/*/instances/*/databases/*}/databaseRoles` 

Lists Cloud Spanner database roles. | 
|

| 

`[testIamPermissions](/spanner/docs/reference/rest/v1/projects.instances.databases.databaseRoles/testIamPermissions)` | 

`POST /v1/{resource=projects/*/instances/*/databases/*/databaseRoles/*}:testIamPermissions` 

Returns permissions that the caller has on the specified database or backup resource. | 
|






## REST Resource: [v1.projects.instances.databases.operations](/spanner/docs/reference/rest/v1/projects.instances.databases.operations)









| 
Methods | 
|



| 

`[cancel](/spanner/docs/reference/rest/v1/projects.instances.databases.operations/cancel)` | 

`POST /v1/{name=projects/*/instances/*/databases/*/operations/*}:cancel` 

Starts asynchronous cancellation on a long-running operation. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.databases.operations/delete)` | 

`DELETE /v1/{name=projects/*/instances/*/databases/*/operations/*}` 

Deletes a long-running operation. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.databases.operations/get)` | 

`GET /v1/{name=projects/*/instances/*/databases/*/operations/*}` 

Gets the latest state of a long-running operation. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.databases.operations/list)` | 

`GET /v1/{name=projects/*/instances/*/databases/*/operations}` 

Lists operations that match the specified filter in the request. | 
|






## REST Resource: [v1.projects.instances.databases.sessions](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions)









| 
Methods | 
|



| 

`[adaptMessage](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/adaptMessage)` | 

`POST /v1/{name=projects/*/instances/*/databases/*/sessions/*}:adaptMessage` 

Handles a single message from the client and returns the result as a stream. | 
|

| 

`[adapter](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/adapter)` | 

`POST /v1/{parent=projects/*/instances/*/databases/*}/sessions:adapter` 

Creates a new session to be used for requests made by the adapter. | 
|

| 

`[batchCreate](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/batchCreate)` | 

`POST /v1/{database=projects/*/instances/*/databases/*}/sessions:batchCreate` 

Creates multiple new sessions. | 
|

| 

`[batchWrite](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/batchWrite)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:batchWrite` 

Batches the supplied mutation groups in a collection of efficient transactions. | 
|

| 

`[beginTransaction](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/beginTransaction)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:beginTransaction` 

Begins a new transaction. | 
|

| 

`[commit](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/commit)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:commit` 

Commits a transaction. | 
|

| 

`[create](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/create)` | 

`POST /v1/{database=projects/*/instances/*/databases/*}/sessions` 

Creates a new session. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/delete)` | 

`DELETE /v1/{name=projects/*/instances/*/databases/*/sessions/*}` 

Ends a session, releasing server resources associated with it. | 
|

| 

`[executeBatchDml](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/executeBatchDml)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:executeBatchDml` 

Executes a batch of SQL DML statements. | 
|

| 

`[executeSql](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/executeSql)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:executeSql` 

Executes an SQL statement, returning all results in a single reply. | 
|

| 

`[executeStreamingSql](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/executeStreamingSql)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:executeStreamingSql` 

Like `[ExecuteSql](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/executeSql#google.spanner.v1.Spanner.ExecuteSql)`, except returns the result set as a stream. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/get)` | 

`GET /v1/{name=projects/*/instances/*/databases/*/sessions/*}` 

Gets a session. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/list)` | 

`GET /v1/{database=projects/*/instances/*/databases/*}/sessions` 

Lists all sessions in a given database. | 
|

| 

`[partitionQuery](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/partitionQuery)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:partitionQuery` 

Creates a set of partition tokens that can be used to execute a query operation in parallel. | 
|

| 

`[partitionRead](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/partitionRead)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:partitionRead` 

Creates a set of partition tokens that can be used to execute a read operation in parallel. | 
|

| 

`[read](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/read)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:read` 

Reads rows from the database using key lookups and scans, as a simple key/value style alternative to `[ExecuteSql](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/executeSql#google.spanner.v1.Spanner.ExecuteSql)`. | 
|

| 

`[rollback](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/rollback)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:rollback` 

Rolls back a transaction, releasing any locks it holds. | 
|

| 

`[streamingRead](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/streamingRead)` | 

`POST /v1/{session=projects/*/instances/*/databases/*/sessions/*}:streamingRead` 

Like `[Read](/spanner/docs/reference/rest/v1/projects.instances.databases.sessions/read#google.spanner.v1.Spanner.Read)`, except returns the result set as a stream. | 
|






## REST Resource: [v1.projects.instances.instancePartitionOperations](/spanner/docs/reference/rest/v1/projects.instances.instancePartitionOperations)









| 
Methods | 
|



| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.instancePartitionOperations/list)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.ListInstancePartitionOperations` is not available in Google Cloud Dedicated in Germany. | 
|






## REST Resource: [v1.projects.instances.instancePartitions](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions)









| 
Methods | 
|



| 

`[create](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions/create)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.CreateInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions/delete)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.DeleteInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions/get)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.GetInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions/list)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.ListInstancePartitions` is not available in Google Cloud Dedicated in Germany. | 
|

| 

`[patch](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions/patch)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.UpdateInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|






## REST Resource: [v1.projects.instances.instancePartitions.operations](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions.operations)









| 
Methods | 
|



| 

`[cancel](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions.operations/cancel)` | 

`POST /v1/{name=projects/*/instances/*/instancePartitions/*/operations/*}:cancel` 

Starts asynchronous cancellation on a long-running operation. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions.operations/delete)` | 

`DELETE /v1/{name=projects/*/instances/*/instancePartitions/*/operations/*}` 

Deletes a long-running operation. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions.operations/get)` | 

`GET /v1/{name=projects/*/instances/*/instancePartitions/*/operations/*}` 

Gets the latest state of a long-running operation. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.instancePartitions.operations/list)` | 

`GET /v1/{name=projects/*/instances/*/instancePartitions/*/operations}` 

Lists operations that match the specified filter in the request. | 
|






## REST Resource: [v1.projects.instances.operations](/spanner/docs/reference/rest/v1/projects.instances.operations)









| 
Methods | 
|



| 

`[cancel](/spanner/docs/reference/rest/v1/projects.instances.operations/cancel)` | 

`POST /v1/{name=projects/*/instances/*/operations/*}:cancel` 

Starts asynchronous cancellation on a long-running operation. | 
|

| 

`[delete](/spanner/docs/reference/rest/v1/projects.instances.operations/delete)` | 

`DELETE /v1/{name=projects/*/instances/*/operations/*}` 

Deletes a long-running operation. | 
|

| 

`[get](/spanner/docs/reference/rest/v1/projects.instances.operations/get)` | 

`GET /v1/{name=projects/*/instances/*/operations/*}` 

Gets the latest state of a long-running operation. | 
|

| 

`[list](/spanner/docs/reference/rest/v1/projects.instances.operations/list)` | 

`GET /v1/{name=projects/*/instances/*/operations}` 

Lists operations that match the specified filter in the request. | 
|






## REST Resource: [v1.scans](/spanner/docs/reference/rest/v1/scans)









| 
Methods | 
|



| 

`[list](/spanner/docs/reference/rest/v1/scans/list)` | 

`GET /v1/{parent=scans}` 

Return available scans given a Database-specific resource name. | 
|