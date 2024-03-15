# Objectives

* Mimic data loss and data corruption scenario by deliberately removing critical data from the production database to replicate a scenario where data integrity is compromised.
* Restore the database from a point in time where no corruption has taken place.

-- Working with Person.EmailAddress table through this solution. 
-- Intentionally deleting data within Azure Data Studio on our Production Virtual Machine.

# Task 1: Mimic Data Loss in Production Environment

## Data Deletion

* Count the initial number of rows before deletion with the following SQL Querys. Person.EmailAddress has 19,972 rows. 

SELECT COUNT(*)
FROM [Person].[EmailAddress];

* Delete some data,

DELETE TOP(100)
FROM [Person].[EmailAddress];

* Confirm data has been deleted. Person.EmailAddress now has 19,872 rows

SELECT COUNT(*)
FROM [Person].[EmailAddress];

## Data Corruption

-- Turning some values into NULL values with SQL Querys. 

* Select some data

SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

* Corrupt values 

UPDATE TOP(100) [Person].[EmailAddress]
SET EmailAddress = NULL; 

* Confirm corruption 

SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

# Task 2: Restore Database from Azure SQL Database Backup

On Azure. Go to the production database and select restore.

Restore the database withe a point-in-time restoration. This restores the database from a selected point in time, taking advantage of Azures automated backup feature. 

Select a point in time to before the time of the dataloss/corruption, and after the initial time a creation of the database. Review and create.

Restoration deployment may take a while. 

<img width="1440" alt="Screenshot 2024-03-13 at 16 39 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d1700232-03c9-47cf-9143-fd9172725cbf">


<img width="1440" alt="Screenshot 2024-03-13 at 16 41 26" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3ea4f99b-834c-476a-bfcc-97e8f01118be">

After the deployment of the newly created restored database, navigate to inside the resource, connect to Azure Data Studio. Run SQL Queries to confirm the data is restored. 

<img width="1440" alt="Screenshot 2024-03-13 at 22 03 23" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/fa24e2cf-2378-47c3-98ae-98b6a023bdd4">

<img width="1440" alt="Screenshot 2024-03-13 at 22 03 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/88a4a6f0-3a5e-4ed4-928b-55bbda19ba36">

<img width="1440" alt="Screenshot 2024-03-13 at 22 04 42" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/45a894fb-d62d-4b43-97c6-942672a03b18">

<img width="1440" alt="Screenshot 2024-03-13 at 22 09 50" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/6569b5c4-9935-467b-90ca-f65401559050">

Once confirmed to have restored the data. On Azure, delete the old database containing the lost/corrupted data. 

Rename the restored database on SQL Server Management Studio (SSMS). Log into corresponding server, right click on the restored database and select rename. Rename accordingly. 

