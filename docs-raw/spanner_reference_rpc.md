# Cloud Spanner API

Source: https://berlin.devsitetest.how/spanner/docs/reference/rpc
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



## Service: spanner.googleapis.com



The Service name `spanner.googleapis.com` is needed to create RPC client stubs.




## `[google.cloud.keyvisualizer.KeyVisualizer](/spanner/docs/reference/rpc/google.cloud.keyvisualizer#google.cloud.keyvisualizer.KeyVisualizer)`









| 
Methods | 
|



| 

` [GetScan](/spanner/docs/reference/rpc/google.cloud.keyvisualizer#google.cloud.keyvisualizer.KeyVisualizer.GetScan)` | 

Request a specific scan with Database-specific data for Cloud Key Visualizer. | 
|

| 

` [ListScans](/spanner/docs/reference/rpc/google.cloud.keyvisualizer#google.cloud.keyvisualizer.KeyVisualizer.ListScans)` | 

Return available scans given a Database-specific resource name. | 
|






## `[google.longrunning.Operations](/spanner/docs/reference/rpc/google.longrunning#google.longrunning.Operations)`









| 
Methods | 
|



| 

` [CancelOperation](/spanner/docs/reference/rpc/google.longrunning#google.longrunning.Operations.CancelOperation)` | 

Starts asynchronous cancellation on a long-running operation. | 
|

| 

` [DeleteOperation](/spanner/docs/reference/rpc/google.longrunning#google.longrunning.Operations.DeleteOperation)` | 

Deletes a long-running operation. | 
|

| 

` [GetOperation](/spanner/docs/reference/rpc/google.longrunning#google.longrunning.Operations.GetOperation)` | 

Gets the latest state of a long-running operation. | 
|

| 

` [ListOperations](/spanner/docs/reference/rpc/google.longrunning#google.longrunning.Operations.ListOperations)` | 

Lists operations that match the specified filter in the request. | 
|

| 

` [WaitOperation](/spanner/docs/reference/rpc/google.longrunning#google.longrunning.Operations.WaitOperation)` | 

Waits until the specified long-running operation is done or reaches at most a specified timeout, returning the latest state. | 
|






## `[google.spanner.adapter.v1.Adapter](/spanner/docs/reference/rpc/google.spanner.adapter.v1#google.spanner.adapter.v1.Adapter)`









| 
Methods | 
|



| 

` [AdaptMessage](/spanner/docs/reference/rpc/google.spanner.adapter.v1#google.spanner.adapter.v1.Adapter.AdaptMessage)` | 

Handles a single message from the client and returns the result as a stream. | 
|

| 

` [CreateSession](/spanner/docs/reference/rpc/google.spanner.adapter.v1#google.spanner.adapter.v1.Adapter.CreateSession)` | 

Creates a new session to be used for requests made by the adapter. | 
|






## `[google.spanner.admin.database.v1.DatabaseAdmin](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin)`









| 
Methods | 
|



| 

` [AddSplitPoints](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.AddSplitPoints)` | 

Adds split points to specified tables and indexes of a database. | 
|

| 

` [ChangeQuorum](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.ChangeQuorum)` | 

The method `google.spanner.admin.database.v1.DatabaseAdmin.ChangeQuorum` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [CopyBackup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.CopyBackup)` | 

Starts copying a Cloud Spanner Backup. | 
|

| 

` [CreateBackup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.CreateBackup)` | 

Starts creating a new Cloud Spanner Backup. | 
|

| 

` [CreateBackupSchedule](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.CreateBackupSchedule)` | 

Creates a new backup schedule. | 
|

| 

` [CreateDatabase](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.CreateDatabase)` | 

Creates a new Spanner database and starts to prepare it for serving. | 
|

| 

` [DeleteBackup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.DeleteBackup)` | 

Deletes a pending or completed `[Backup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.Backup)`. | 
|

| 

` [DeleteBackupSchedule](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.DeleteBackupSchedule)` | 

Deletes a backup schedule. | 
|

| 

` [DropDatabase](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.DropDatabase)` | 

Drops (aka deletes) a Cloud Spanner database. | 
|

| 

` [GetBackup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.GetBackup)` | 

Gets metadata on a pending or completed `[Backup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.Backup)`. | 
|

| 

` [GetBackupSchedule](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.GetBackupSchedule)` | 

Gets backup schedule for the input schedule name. | 
|

| 

` [GetDatabase](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.GetDatabase)` | 

Gets the state of a Cloud Spanner database. | 
|

| 

` [GetDatabaseDdl](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.GetDatabaseDdl)` | 

Returns the schema of a Cloud Spanner database as a list of formatted DDL statements. | 
|

| 

` [GetIamPolicy](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.GetIamPolicy)` | 

Gets the access control policy for a database or backup resource. | 
|

| 

` [InternalUpdateGraphOperation](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.InternalUpdateGraphOperation)` | 

The method `google.spanner.admin.database.v1.DatabaseAdmin.InternalUpdateGraphOperation` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [ListBackupOperations](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.ListBackupOperations)` | 

Lists the backup long-running operations in the given instance. | 
|

| 

` [ListBackupSchedules](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.ListBackupSchedules)` | 

Lists all the backup schedules for the database. | 
|

| 

` [ListBackups](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.ListBackups)` | 

Lists completed and pending backups. | 
|

| 

` [ListDatabaseOperations](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.ListDatabaseOperations)` | 

Lists database longrunning-operations. | 
|

| 

` [ListDatabaseRoles](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.ListDatabaseRoles)` | 

Lists Cloud Spanner database roles. | 
|

| 

` [ListDatabases](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.ListDatabases)` | 

Lists Cloud Spanner databases. | 
|

| 

` [RestoreDatabase](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.RestoreDatabase)` | 

Create a new database by restoring from a completed backup. | 
|

| 

` [SetIamPolicy](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.SetIamPolicy)` | 

Sets the access control policy on a database or backup resource. | 
|

| 

` [TestIamPermissions](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.TestIamPermissions)` | 

Returns permissions that the caller has on the specified database or backup resource. | 
|

| 

` [UpdateBackup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.UpdateBackup)` | 

Updates a pending or completed `[Backup](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.Backup)`. | 
|

| 

` [UpdateBackupSchedule](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.UpdateBackupSchedule)` | 

Updates a backup schedule. | 
|

| 

` [UpdateDatabase](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.UpdateDatabase)` | 

Updates a Cloud Spanner database. | 
|

| 

` [UpdateDatabaseDdl](/spanner/docs/reference/rpc/google.spanner.admin.database.v1#google.spanner.admin.database.v1.DatabaseAdmin.UpdateDatabaseDdl)` | 

Updates the schema of a Cloud Spanner database by creating/altering/dropping tables, columns, indexes, etc. | 
|






## `[google.spanner.admin.instance.v1.InstanceAdmin](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin)`









| 
Methods | 
|



| 

` [CreateInstance](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.CreateInstance)` | 

Creates an instance and begins preparing it to begin serving. | 
|

| 

` [CreateInstanceConfig](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.CreateInstanceConfig)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.CreateInstanceConfig` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [CreateInstancePartition](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.CreateInstancePartition)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.CreateInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [DeleteInstance](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.DeleteInstance)` | 

Deletes an instance. | 
|

| 

` [DeleteInstanceConfig](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.DeleteInstanceConfig)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.DeleteInstanceConfig` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [DeleteInstancePartition](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.DeleteInstancePartition)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.DeleteInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [GetIamPolicy](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.GetIamPolicy)` | 

Gets the access control policy for an instance resource. | 
|

| 

` [GetInstance](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.GetInstance)` | 

Gets information about a particular instance. | 
|

| 

` [GetInstanceConfig](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.GetInstanceConfig)` | 

Gets information about a particular instance configuration. | 
|

| 

` [GetInstancePartition](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.GetInstancePartition)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.GetInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [ListInstanceConfigOperations](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.ListInstanceConfigOperations)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.ListInstanceConfigOperations` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [ListInstanceConfigs](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.ListInstanceConfigs)` | 

Lists the supported instance configurations for a given project. | 
|

| 

` [ListInstancePartitionOperations](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.ListInstancePartitionOperations)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.ListInstancePartitionOperations` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [ListInstancePartitions](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.ListInstancePartitions)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.ListInstancePartitions` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [ListInstances](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.ListInstances)` | 

Lists all instances in the given project. | 
|

| 

` [MoveInstance](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.MoveInstance)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.MoveInstance` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [SetIamPolicy](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.SetIamPolicy)` | 

Sets the access control policy on an instance resource. | 
|

| 

` [TestIamPermissions](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.TestIamPermissions)` | 

Returns permissions that the caller has on the specified instance resource. | 
|

| 

` [UpdateInstance](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.UpdateInstance)` | 

Updates an instance, and begins allocating or releasing resources as requested. | 
|

| 

` [UpdateInstanceConfig](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.UpdateInstanceConfig)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.UpdateInstanceConfig` is not available in Google Cloud Dedicated in Germany. | 
|

| 

` [UpdateInstancePartition](/spanner/docs/reference/rpc/google.spanner.admin.instance.v1#google.spanner.admin.instance.v1.InstanceAdmin.UpdateInstancePartition)` | 

The method `google.spanner.admin.instance.v1.InstanceAdmin.UpdateInstancePartition` is not available in Google Cloud Dedicated in Germany. | 
|






## `[google.spanner.v1.Spanner](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner)`









| 
Methods | 
|



| 

` [BatchCreateSessions](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.BatchCreateSessions)` | 

Creates multiple new sessions. | 
|

| 

` [BatchWrite](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.BatchWrite)` | 

Batches the supplied mutation groups in a collection of efficient transactions. | 
|

| 

` [BeginTransaction](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.BeginTransaction)` | 

Begins a new transaction. | 
|

| 

` [Commit](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.Commit)` | 

Commits a transaction. | 
|

| 

` [CreateSession](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.CreateSession)` | 

Creates a new session. | 
|

| 

` [DeleteSession](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.DeleteSession)` | 

Ends a session, releasing server resources associated with it. | 
|

| 

` [ExecuteBatchDml](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.ExecuteBatchDml)` | 

Executes a batch of SQL DML statements. | 
|

| 

` [ExecuteSql](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.ExecuteSql)` | 

Executes an SQL statement, returning all results in a single reply. | 
|

| 

` [ExecuteStreamingSql](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.ExecuteStreamingSql)` | 

Like `[ExecuteSql](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.ExecuteSql)`, except returns the result set as a stream. | 
|

| 

` [GetSession](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.GetSession)` | 

Gets a session. | 
|

| 

` [ListSessions](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.ListSessions)` | 

Lists all sessions in a given database. | 
|

| 

` [PartitionQuery](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.PartitionQuery)` | 

Creates a set of partition tokens that can be used to execute a query operation in parallel. | 
|

| 

` [PartitionRead](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.PartitionRead)` | 

Creates a set of partition tokens that can be used to execute a read operation in parallel. | 
|

| 

` [Read](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.Read)` | 

Reads rows from the database using key lookups and scans, as a simple key/value style alternative to `[ExecuteSql](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.ExecuteSql)`. | 
|

| 

` [Rollback](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.Rollback)` | 

Rolls back a transaction, releasing any locks it holds. | 
|

| 

` [StreamingRead](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.StreamingRead)` | 

Like `[Read](/spanner/docs/reference/rpc/google.spanner.v1#google.spanner.v1.Spanner.Read)`, except returns the result set as a stream. | 
|






## `[grpc.lookup.v1.RouteLookupService](/spanner/docs/reference/rpc/grpc.lookup.v1#grpc.lookup.v1.RouteLookupService)`









| 
Methods | 
|