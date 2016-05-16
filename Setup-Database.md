# Introduction
## Setup Database
Create a new Database in MS SQL Server 2012 or above or in SQLServer Express with a convenient name (my database is called "DBMana") and run the SQL Script (DBManaSetup.sql in the Data Project) to create tables.

![Run script to create tables](https://github.com/uni1PBN/Mana/blob/master/Docs/DBManaSetup.jpg)

### Workflow Foundation 4.0 Persistence
The next step is setting up the persistence database objects (tables + store procedures + triggers). Go to "C:\Windows\Microsoft.NET\Framework\v4.0.30319\SQL\en" and there you will find two files:

1. SqlWorkflowInstanceStoreSchema.sql 
2. SqlWorkflowInstanceStoreLogic.sql 

In SQL Server (Express or above), use the database created before and run the above scripts to create the required objects.
 
    Caution: these files must be executed in that order!

The persistence model in WF 4 is different than that of WF 3.5. The new model is now called InstanceStore instead of PersistenceProvider. An other difference with 3.5 is that in 4.0, there is no tracking participant that writes to a SQL. 

At the end you must have something like this:

![](https://github.com/uni1PBN/Mana/blob/master/Docs/DBManaTables.jpg)

### Connection String.
When your DB is ready you must change connection string in App.config files of the 3 projects (Data, FlowDesigner and HostApplication) in order to fit your own implementation.

`  <connectionStrings>`
    `<add name="DBManaEntities" connectionString="metadata=res://*/Model1.csdl|res://*/Model1.ssdl|res://*/Model1.msl;provider=System.Data.SqlClient;provider connection string='data source=(LocalDB)\MSSQLLocalDB;attachdbfilename=&quot;C:\Users\uni1lab\OneDrive\Projects\Visual Studio 2013\UNI1 Mana\DBMana.mdf&quot;;integrated security=True;connect timeout=30;MultipleActiveResultSets=True;App=EntityFramework'" providerName="System.Data.EntityClient" />`
  `</connectionStrings>`

In my case, my database is located here: `C:\Users\uni1lab\OneDrive\Projects\Visual Studio 2013\UNI1 Mana\DBMana.mdf`

