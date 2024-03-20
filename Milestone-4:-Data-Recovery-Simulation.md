# Objectives

* Mimic data loss and data corruption scenario by deliberately removing critical data from the production database to replicate a scenario where data integrity is compromised.

* Restore the database from a point in time where no corruption has taken place.

-- Working with Person.EmailAddress table through this solution. 
-- Intentionally deleting and corrupting data within Azure Data Studio on our Production Virtual Machine.

# Task 1: Mimic Data Loss in Production Environment

Open the production virtual machine. Connect to the SQL Database on Azure Data Studio.

<img width="1440" alt="Screenshot 2024-03-17 at 17 39 22" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d7e617c3-e434-4b20-b340-59bfe3192838">

## Data Deletion

-- Counting the number of rows. The table should have 19,972 rows before deletion. 


 ```

SELECT COUNT(*) 
FROM [Person].[EmailAddress];

 ```


<img width="1440" alt="Screenshot 2024-03-17 at 17 41 09" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/0330879b-822b-4c8b-be07-ce4aed19715d">

-- Applying deletion of data from table

 ```

DELETE TOP (1000) 
FROM [Person].[EmailAddress];

 ```

<img width="1440" alt="Screenshot 2024-03-17 at 17 44 33" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3c6161dc-23b4-45bd-bf85-58b8da5c0342">

-- Table should have 18,972 rows 

 ```

SELECT COUNT(*) 
FROM [Person].[EmailAddress];

 ```

<img width="1440" alt="Screenshot 2024-03-17 at 17 45 27" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b38189ee-bd27-471a-b2b7-94b334a4fad2">

## Data Corruption

-- Before Data Corruption
 
 ```

SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

 ```

<img width="1440" alt="Screenshot 2024-03-17 at 17 49 46" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f82cd53a-2d52-4b9c-aecd-b3cd92ce2acd">

-- Applying Data Corruption 

 ```

UPDATE TOP(100) [Person].[EmailAddress]
SET EmailAddress = NULL; 

 ```

<img width="1440" alt="Screenshot 2024-03-17 at 17 50 28" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d2665cc3-10b7-4557-a972-91a23f6c8a15">

-- After Data Corruption 

 ```

SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

 ```

<img width="1440" alt="Screenshot 2024-03-17 at 17 51 05" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/79da6e28-c5f6-4709-ae61-4c3bdd916f31">

# Task 2: Restore Database from Azure SQL Database Backup

From the Azure Portal, navigate to the production database.

Select restore.

<img width="1440" alt="Screenshot 2024-03-17 at 17 53 46" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/2c07bffd-c087-4205-bf8d-bb3756baf443">

We are going to use a point-in-time method to restore the database. 

This utilizes the automated backups feature of Azure SQL Database, which allows for databases to be restored from a certain point in time.

Set the restore point a few hours, we are going back 6 from the time of deletion. To ensure we restore unaffected data. Keep everything else with its preloaded configuration. 

<img width="1440" alt="Screenshot 2024-03-17 at 17 57 39" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/378cd1da-8ac9-486e-9459-5bcc1fdf4353">

Once completed, click on the Review + Create tab, then click Create to restore the database.

Wait for a successful deployment. May take a while.

<img width="1440" alt="Screenshot 2024-03-17 at 17 59 26" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/dfedf4df-8990-4af6-b11e-f8a3d1a796cd">

<img width="1440" alt="Screenshot 2024-03-17 at 19 13 30" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b648da15-136a-47fc-bc4d-bab8d60ce14f">

Go to resource.

Click connect with Azure Data Studio. 

<img width="1440" alt="Screenshot 2024-03-17 at 19 14 31" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f3fea8f4-b9b1-4ff6-8b05-25d543a568ab">

Connect and log in with credentials. 

<img width="1440" alt="Screenshot 2024-03-17 at 19 14 56" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/44b56976-91d4-4d14-b2d8-7223f18c78c9">

Time to verify backup and check the data has been restored correctly. 

Data Deletion. 

-- Counting the number of rows. The table should have 19,972 rows just as it was before deletion. 

 ```

SELECT COUNT(*) 
FROM [Person].[EmailAddress];

 ```

<img width="1440" alt="Screenshot 2024-03-17 at 20 03 57" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/5a5e15a8-98a1-4975-864f-ce4938f7b166">

-- Data Corruption.

-- Table should be full of values just as it was before Data Corruption 

 ```

SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

 ```

<img width="1440" alt="Screenshot 2024-03-17 at 20 06 37" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/6e41eb4b-1905-4ed4-9c79-903293314fdf">

The data has been validated and restored correctly!

Once the data has been validated within the restored database, the original database can then be dropped.

This is done by deleting the old database within the Azure Portal, Navigate to the desired database and click delete, and confirm decision.

Open SSMS, and connect to the Azure SQL Server using SQL Authentication.

In the Object Explorer, expand the databases section.

Right click onto the Restored AdventureWorks database, then select Rename.

Rename the database accordingly.

