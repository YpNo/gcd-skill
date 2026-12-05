# Create and query a database in the Google Cloud Dedicated console

Source: https://berlin.devsitetest.how/spanner/docs/create-query-database-console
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

Guides

](https://berlin.devsitetest.how/spanner/docs/create-query-database-console)












# Create and query a database in the Google Cloud Dedicated console 
















This quickstart is for developers and database administrators new to
Spanner. In the Google Cloud Dedicated console, you provision an instance and create
a GoogleSQL-dialect or PostgreSQL-dialect database. You then
use **Spanner Studio**, the query editor in the Google Cloud Dedicated console, to
define a schema, insert and modify data, and run a SQL query. Because
Spanner Studio runs in your browser, you don't need to install or configure
local client tools.

## Before you begin

















- 




In the Google Cloud Dedicated console, on the project selector page,
select or create a Google Cloud Dedicated project.





**Roles required to select or create a project**




- 
**Select a project**: Selecting a project doesn't require a specific
IAM role—you can select any project that you've been
granted a role on.


- 
**Create a project**: To create a project, you need the Project Creator role
(`roles/resourcemanager.projectCreator`), which contains the
`resourcemanager.projects.create` permission. [Learn how to grant
roles](/iam/docs/granting-changing-revoking-access).












[Go to project selector](https://console.cloud.berlin-build0.goog/projectselector2/home/dashboard)














- 



Verify that
[billing is enabled](/billing/docs/how-to/verify-billing-enabled#confirm_billing_is_enabled_on_a_project) for your Google Cloud Dedicated project.


















- Optional: The Cloud Spanner API is enabled automatically when you create a
Spanner instance. If it isn't, enable it manually:



[Enable Cloud Spanner API](https://console.cloud.berlin-build0.goog/apis/enableflow?apiid=spanner.googleapis.com)

- 







































To get the permissions that
you need to create instances and databases,

ask your administrator to grant you the
Cloud Spanner Admin (roles/spanner.admin)
IAM role on your project.


















## Create an instance with the Google Cloud Dedicated console

When you first use Spanner, you must create an instance, which is
an allocation of resources that Spanner databases use in that
instance.

- 

In the Google Cloud Dedicated console, go to the **Spanner** page.

[Go to Spanner](https://console.cloud.berlin-build0.goog/spanner) 

- 

On the **Spanner** page, click **Create a provisioned
instance**.

If you've used Spanner before, you see the
Spanner **Instances** page instead of the product page. Click
**Create instance**.

- 

In the **Select an edition** section, select **Standard**, and then click
**Continue**.

- 

In the **Name your instance** section, enter an **Instance name**, such as
`Test Instance`.

Spanner populates the **Instance ID** based on the instance
name, for example, `test-instance`. Change the **Instance ID** if required,
and then click **Continue**.

- 

In the **Configure your instance** section, for **Choose a configuration**,
retain the default option **Regional** and select a configuration location
from the drop-down menu.

Your instance configuration determines the geographic location where
Spanner stores and replicates your instances.

- 

Click **Continue**.

- 

In the **Configure compute capacity** section, for **Select unit**, select
**Processing units (PUs)**. For **Choose a scaling mode**, retain
**Manual allocation** and the default **Quantity** of `1000` processing
units.

- 

Optional: In the **Backups** section, clear the
**Enable default backup schedules** checkbox if you don't want default backup
schedules created for this test instance.

- 

Click **Create**.

The Google Cloud Dedicated console displays the **Overview** page for the instance
that you created.

## Create a database

- 

In the Google Cloud Dedicated console, go to the **Spanner
Instances** page.

[Go to Spanner instances](https://console.cloud.berlin-build0.goog/spanner/instances) 

- 

Click the instance you created, for example **Test Instance**.

- 

On the instance **Overview** page that opens, click **Create database**.

- 

For the database name, enter a name, such as `example-db`.

- 

Select a database dialect.

For information about support for PostgreSQL and for guidance for
choosing a dialect, see
[PostgreSQL interface](/spanner/docs/postgresql-interface).
Leave the **Define your schema (optional)** section blank. You define the
schema in **Spanner Studio** in the next section of this quickstart.

- 

Click **Create**.

The Google Cloud Dedicated console displays the **Overview** page for the database
you created.

## Create a schema for your database

- 

In the navigation menu, click **Spanner Studio**.

- 

On the **Spanner Studio** page, click
add **New tab** or use the
**Untitled query** tab, and then enter one of the following queries,
depending on the dialect of your database:



### GoogleSQL

```
CREATE TABLE Singers ( 
SingerId INT64 NOT NULL , 
FirstName STRING ( 1024 ), 
LastName STRING ( 1024 ), 
BirthDate DATE 
) PRIMARY KEY ( SingerId ); 
```


### PostgreSQL

```
CREATE TABLE Singers ( 
SingerId BIGINT PRIMARY KEY , 
FirstName VARCHAR ( 1024 ), 
LastName VARCHAR ( 1024 ), 
BirthDate TIMESTAMPTZ 
); 
```



- 

Click play_circle 
**Run**.

After Spanner runs the statement, the **Results** tab displays
**Update completed**.

## Insert and modify data

The Google Cloud Dedicated console provides an interface for inserting, editing, and
deleting data.

### Insert data

Insert three rows into the `Singers` table, one `INSERT` statement at a time.
Each statement ends with a GoogleSQL `THEN RETURN` clause or a
PostgreSQL `RETURNING` clause, so the **Results** tab displays each
row as soon as you insert it. After you insert all three rows, preview the
table to see them together.

- 

To insert the first row, in the **Explorer** pane, click
more_vert **View actions** for the
**Singers** table, and then click **Insert data**.

Spanner opens a new query tab in **Spanner Studio** that
contains a template `INSERT` statement.

- 

In the new query tab, edit the `VALUES` clause in the template `INSERT`
statement:



### GoogleSQL

```
-- Add new values in the VALUES clause in order of the column list. 
-- Each value must be type compatible with its associated column. 
INSERT INTO 
Singers ( SingerId , 
FirstName , 
LastName , 
BirthDate ) 
VALUES 
( 1 , -- type: INT64 
'Marc' , -- type: STRING(1024) 
'Richards' , -- type: STRING(1024) 
NULL -- type: DATE 
) 
THEN RETURN 
SingerId , 
FirstName , 
LastName , 
BirthDate ; 
```


### PostgreSQL

```
-- Add new values in the VALUES clause in order of the column list. 
-- Each value must be type compatible with its associated column. 
INSERT INTO 
singers ( singerid , 
firstname , 
lastname , 
birthdate ) 
VALUES 
( 1 , -- type: bigint 
'Marc' , -- type: character varying 
'Richards' , -- type: character varying 
NULL -- type: timestamp with time zone 
) 
RETURNING 
singerid , 
firstname , 
lastname , 
birthdate ; 
```


Notice that PostgreSQL converts the column names to all
lowercase.



- 

Click play_circle 
**Run**.

After Spanner runs the statement, the **Results** tab displays
**1 row inserted** and the data of the inserted row.

- 

To insert the second row, in the **Explorer** pane, click
more_vert **View actions** for the
**Singers** table, and then click **Insert data**.

- 

In the new query tab, edit the `VALUES` clause in the template `INSERT`
statement:



### GoogleSQL

```
-- Add new values in the VALUES clause in order of the column list. 
-- Each value must be type compatible with its associated column. 
INSERT INTO 
Singers ( SingerId , 
FirstName , 
LastName , 
BirthDate ) 
VALUES 
( 2 , -- type: INT64 
'Catalina' , -- type: STRING(1024) 
'Smith' , -- type: STRING(1024) 
NULL -- type: DATE 
) 
THEN RETURN 
SingerId , 
FirstName , 
LastName , 
BirthDate ; 
```


### PostgreSQL

```
-- Add new values in the VALUES clause in order of the column list. 
-- Each value must be type compatible with its associated column. 
INSERT INTO 
singers ( singerid , 
firstname , 
lastname , 
birthdate ) 
VALUES 
( 2 , -- type: bigint 
'Catalina' , -- type: character varying 
'Smith' , -- type: character varying 
NULL -- type: timestamp with time zone 
) 
RETURNING 
singerid , 
firstname , 
lastname , 
birthdate ; 
```



- 

Click play_circle 
**Run**.

After Spanner runs the statement, the **Results** tab displays
**1 row inserted** and the data of the inserted row.

- 

To insert the third row, in the **Explorer** pane, click
more_vert **View actions** for the
**Singers** table, and then click **Insert data**.

- 

In the new query tab, edit the `VALUES` clause in the template `INSERT`
statement. This row contains an empty string for the last name:



### GoogleSQL

```
-- Add new values in the VALUES clause in order of the column list. 
-- Each value must be type compatible with its associated column. 
INSERT INTO 
Singers ( SingerId , 
FirstName , 
LastName , 
BirthDate ) 
VALUES 
( 3 , -- type: INT64 
'Kena' , -- type: STRING(1024) 
'' , -- type: STRING(1024) 
NULL -- type: DATE 
) 
THEN RETURN 
SingerId , 
FirstName , 
LastName , 
BirthDate ; 
```


### PostgreSQL

```
-- Add new values in the VALUES clause in order of the column list. 
-- Each value must be type compatible with its associated column. 
INSERT INTO 
singers ( singerid , 
firstname , 
lastname , 
birthdate ) 
VALUES 
( 3 , -- type: bigint 
'Kena' , -- type: character varying 
'' , -- type: character varying 
NULL -- type: timestamp with time zone 
) 
RETURNING 
singerid , 
firstname , 
lastname , 
birthdate ; 
```



- 

Click play_circle 
**Run**.

After Spanner runs the statement, the **Results** tab displays
**1 row inserted** and the data of the inserted row.

Notice that the value provided for the `LastName` column is an empty string,
`''`, not a `NULL` value.

- 

To preview all three rows in the table, in the **Explorer** pane, click
more_vert **View actions** for the
**Singers** table, and then click **Preview data**.

- 

Click play_circle **Run**.

The **Results** tab displays the three rows in the `Singers` table. The row
with the primary key value of `3` contains an empty string in the `LastName`
column.

### Edit data

- 

To update the birth date for the row with the primary key value of `3`,
click add **New tab**, and then enter the
following `UPDATE` statement:



### GoogleSQL

```
UPDATE 
Singers 
SET 
BirthDate = '1961-04-01' 
WHERE 
SingerId = 3 
THEN RETURN 
SingerId , 
FirstName , 
LastName , 
BirthDate ; 
```


### PostgreSQL

```
UPDATE 
singers 
SET 
birthdate = '1961-04-01 00:00:00 -8:00' 
WHERE 
singerid = 3 
RETURNING 
singerid , 
firstname , 
lastname , 
birthdate ; 
```



- 

Click play_circle **Run**.

After Spanner runs the statement, the **Results** tab displays
**1 row updated** and the data of the updated row.

- 

In the **Explorer** pane, click more_vert 
**View actions** for the **Singers** table, and then click **Preview data**.

- 

Click play_circle **Run**.

The **Results** tab displays the rows in the `Singers` table, showing the
updated birth date for singer `3`.

### Delete data

- 

To delete the row with the primary key value of `2`, click
add **New tab**, and then enter the
following `DELETE` statement:



### GoogleSQL

```
DELETE FROM Singers 
WHERE SingerId = 2 ; 
```


### PostgreSQL

```
DELETE FROM singers 
WHERE singerid = 2 ; 
```



- 

Click play_circle **Run**.

After Spanner runs the statement, the **Results** tab displays
**1 row deleted**. The `Singers` table contains two rows.

## Run a query in the Google Cloud Dedicated console

- 

Click add **New tab** to open a new
query tab, and then enter the following query in the query editor:



### GoogleSQL

```
SELECT * FROM Singers ; 
```


### PostgreSQL

```
SELECT * FROM singers ; 
```



- 

Click play_circle 
**Run**.

After Spanner runs the query, the **Results** tab displays
the query results.

Congratulations. You successfully created a new database, defined a schema,
inserted data, and ran a query in the Spanner query editor.

## Clean up

To avoid incurring additional charges to your Google Cloud Dedicated in Germany
account, delete the instance that you created for this quickstart, for example,
`Test Instance`. When you delete an instance, Spanner also
deletes all databases in that instance, including the `example-db` database.

### Delete the instance

- 

In the Google Cloud Dedicated console, go to the **Spanner
Instances** page.

[Go to Spanner instances](https://console.cloud.berlin-build0.goog/spanner/instances) 

- 

Click the name of the instance that you want to delete, for example,
**Test Instance**.

- 

Click delete **Delete instance**.

- 

Confirm that you want to delete the instance by entering the instance ID,
for example, `test-instance`, and clicking **Delete**.

### Delete the database

If you created the database in an existing instance that you want to keep,
then delete only the database:

- 

In the Google Cloud Dedicated console, go to the **Spanner
Instances** page.

[Go to Spanner instances](https://console.cloud.berlin-build0.goog/spanner/instances) 

- 

Click the name of the instance that has the database that you want to delete.

- 

Click the name of the database that you want to delete, for example,
**example-db**.

- 

On the database **Overview** page, click
delete **Delete database**.

- 

Confirm that you want to delete the database by entering the database name
and clicking **Delete**.

## What's next

- Learn about [instances](/spanner/docs/instances).

- Understand the Spanner [schema and data model](/spanner/docs/schema-and-data-model).

- Learn more about [GoogleSQL data definition language (DDL)](/spanner/docs/reference/standard-sql/data-definition-language)
and [PostgreSQL DDL](/spanner/docs/reference/postgresql/data-definition-language).

- Learn more about [query execution plans](/spanner/docs/query-execution-plans).

- Learn how to use Spanner with [C++](/spanner/docs/getting-started/cpp), [C#](/spanner/docs/getting-started/csharp), [Go](/spanner/docs/getting-started/go),
[Java](/spanner/docs/getting-started/java), [Node.js](/spanner/docs/getting-started/nodejs), [PHP](/spanner/docs/getting-started/php), [Python](/spanner/docs/getting-started/python), [Ruby](/spanner/docs/getting-started/ruby), [REST](/spanner/docs/getting-started/rest), or
[the Google Cloud CLI](/spanner/docs/getting-started/gcloud).