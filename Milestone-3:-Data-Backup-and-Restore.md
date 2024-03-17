# Objectives

* Use SSMS to take full backups of databases

* Provision an Azure Storage Account to store database backups.

* To create a development environment, which replicates the production environment

* To automate backups on the Development database using the SQL Server Agent.

# Task 1: Backup the On-Premise Database

On your production virtual machine earlier, open SSMS and connect to the local SQL Server using Windows Authentication. 

Go to the AdventureWorks2022 Database. Right click, go to tasks then click backup. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 17 00" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3caf0cde-19d2-4f33-ad3f-109cbc37bd4a">

Make sure it selects the correct file to backup. Click backup options to change the name of the backup to something descriptive. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 24 14" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8eaba9f1-2102-4a33-9210-2e89028410e6">

Click Ok. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 23 16" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8dec69be-4d0b-4b17-8aec-1475776bd1ea">

<img width="1440" alt="Screenshot 2024-03-17 at 14 23 37" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/7d90f413-c7b4-4117-b489-48899ec5b4f5">

# Task 2: Upload Backup Blob Storage

On your virtual machine. Go to web-browser and log into your Azure Portal. 

Search for Storage Accounts. Click Create. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 28 58" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e7f3a875-4c8f-4437-a4f1-4ba9bdbe29f2">

For this project we will use this in the same resource group as before. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 31 36" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/2010f661-c747-4c32-a2e0-fbac997fee1e">

<img width="1440" alt="Screenshot 2024-03-17 at 14 31 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a9bb1a65-a5b3-4a94-aaae-34eca9561987">

Once complete, click go to resource. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 32 18" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3fabf31e-d9bf-4ed1-b966-8b171d2e4be5">

Within the storage account, click upload. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 33 50" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/2daf61cc-6a07-49b1-8c02-267c9404cce3">

When asked to upload blob, you must select your desired storage container. As this is our first time we will create a new one. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 36 03" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/08d764fa-cc24-4c75-b4f8-68124b811bc1">

Give the container a name and use default, private, access level. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 36 20" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a47f0506-b5c5-4e5f-8c48-aaeb61cdd59c">

Browse for desired backup file to upload. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 39 02" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/efb6144d-b618-4b2d-bc27-eaaff9de83a5">

Our back up file will be down the following path. 

C:/Program Files/Microsoft SQL Server/MSSQL16.MSSQLSERVER/MSQL/Back Up

Select AdventureWorks2022.bak 

Upload into blob storage container. 

<img width="1440" alt="Screenshot 2024-03-17 at 14 43 04" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8c27348e-6552-4556-a746-80a84f13a34c">

<img width="1440" alt="Screenshot 2024-03-17 at 14 43 12" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/6ad0c145-df0c-48dd-8459-544dcc15891b">

# Restore Database on Development Environment

A development Virtual Machine will be created on a separate resource group.

Use past methods to provision a Virtual machine, connecting to the virtual machine and installing SQL Server and SSMS.

To separate the environments, the Virtual Machine will be deployed to a separate resource group.

On your new development virtual machine. On your web-browser open Azure Portal. Search for storage account, storage browser then the container we created previously to access the previously created blob storage. Click on AzureWorks2022 database to access the blobs overview.  

<img width="1440" alt="Screenshot 2024-03-17 at 15 18 08" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a00709c6-a85c-4118-a311-cf60ce346873">

Download the file. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 20 17" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e6499621-f93b-4cbb-81a7-5084584a1778">

Find the file in the machines directory. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 20 42" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/41532734-49d1-4c1d-aae7-b242fcd66210">

Copy the .bak file. To then move into MSQL Backup Folder. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 24 12" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c7011a04-b600-414f-a524-f8d59686ee03">

Paste the file in the directory following this path. 

C:/Program Files/Microsoft SQL Server/MSSQL16.MSSQLSERVER/MSQL/Back Up

<img width="1440" alt="Screenshot 2024-03-17 at 15 25 35" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3774d571-eea3-4dc2-bdff-3faa99e9c76a">

<img width="1440" alt="Screenshot 2024-03-17 at 15 25 38" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/017585b5-52aa-4c28-ac88-2b6658297430">

Open SMSS and connect to the local machine. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 27 30" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/fc5d701c-acc3-4cc8-b03f-009103661131">

Rick click on database the click on restore database. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 27 44" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8e17b37a-a623-4bcd-9332-e34f666dc8fe">

Select device as the database source. Then click the "...".

<img width="1440" alt="Screenshot 2024-03-17 at 15 29 16" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/12cb29a6-cc8b-41e5-a25c-8b631d945e75">

Click Add.

<img width="1440" alt="Screenshot 2024-03-17 at 15 30 57" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/94b1b2d3-11d0-49ed-96e5-a026a94e18a3">

Select the desired backup file. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 31 22" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c4373eea-d7ab-44e0-9706-d1b12a3dc103">

Click OK. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 31 39" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/01924669-98e2-4064-ac1f-d9e3ffdbc820">

Click OK to back up. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 33 47" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/13b7315d-e3c9-4a22-97c4-65728aa1acac">

<img width="1440" alt="Screenshot 2024-03-17 at 15 34 01" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/9c895684-a11c-4782-8a09-ce8927c0495b">

Verify successful backup by examining the database on SMSS and running a query on one of the tables. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 34 27" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/67c4901a-9b5b-41b2-bd1d-8b71ee9fd8b4">

Open Azure Data Studio to validate migration success. Connect to local host and query a table. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 37 53" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a1dc9d71-560c-4685-8a02-b1b3678785ea">

<img width="1440" alt="Screenshot 2024-03-17 at 15 38 15" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3bed2c2d-d97b-4aa2-b5f7-6a6ae4053e49">

<img width="1440" alt="Screenshot 2024-03-17 at 15 38 23" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b02164fe-2a9f-498f-8f0d-ebe6367978c5">

# Task 4: Automate Backups For Development

Back on SMSS, start the SQL Server Agent, we need the Agent in order to automate backups. Right click and then start. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 40 39" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/35dc9cb6-f356-4735-9a3e-7fc1ffeb4450">

<img width="1440" alt="Screenshot 2024-03-17 at 15 40 46" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/9e158107-1b72-4b78-8a36-62f28fe0cd00">

<img width="1440" alt="Screenshot 2024-03-17 at 15 40 51" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a95aabff-de9c-44c2-bc33-851e3f772edd">

On our database, right click and create a new query. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 42 39" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f7c55a62-3484-4521-bfba-b6efdc92c0f8">

Next, create a credential to be used by the SQL Server Agent.

The following T-SQL command creates a credential to be used by the SQL Server Agent.

CREATE CREDENTIAL [YourCredentialName]
WITH IDENTITY = '[Your Azure Storage Account Name]',
SECRET = 'Access Key';

We need to go into our storage account to get both the account name & the key for our credentials

<img width="1440" alt="Screenshot 2024-03-17 at 15 44 27" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/73a432d1-cb14-40cc-86dc-9a2055fbaf05">

Create and run the query on SMSS. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 47 14" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d023f859-cfeb-43d8-bd53-962396661bea">

Then create a maintenance plan by using maintenance plan wizard shown here. Go to management, right click on maintenance plan, select maintenance plan wizard.

<img width="1440" alt="Screenshot 2024-03-17 at 15 50 27" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/62fe90f1-bf14-4412-9e6f-a19165cc0bcb">

Click next. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 51 34" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c0700e4f-e64c-4cd9-83ae-61b1a52be594">

Rename the plan to something descriptive. We wont add a schedule now, that will be done later, for now just click next after renaming. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 51 34" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/788c39b3-b0c1-4f59-8f2f-3b42b38c9b76">

Select Backup Database (Full). Next. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 54 22" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/635aaa25-1fdd-4eca-8e6c-0f670db4b7fb">

Next. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 55 06" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/5595a57e-012c-4324-8574-28c25ddb6308">

On the general tab, click to dropdown to select a specific database to backup. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 55 49" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e5870a72-26fe-48b2-989c-64614608d74d">

Select back up to a URL.

<img width="1440" alt="Screenshot 2024-03-17 at 15 55 57" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f813fd93-3fa0-4492-ab44-798e1203d3d7">

In the Destination tab, fill in the following fields accordingly. The other fields should autofill. then click next. 

<img width="1440" alt="Screenshot 2024-03-17 at 15 59 18" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/cdf1bc5c-8af6-4005-bf9c-058e63136826">

<img width="1440" alt="Screenshot 2024-03-17 at 16 07 04" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/2cac33f8-b9f0-488f-9e25-0f3c4d635f9b">

Click next. 

<img width="1440" alt="Screenshot 2024-03-17 at 16 07 42" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/289d15c4-fafe-4eb3-a258-7e9732b7929e">

Click finish. 

<img width="1440" alt="Screenshot 2024-03-17 at 16 07 47" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d30cf7c5-e2da-4790-be87-da24cb4c18db">

Wait for maintenance plan to be a success before closing. 

<img width="1440" alt="Screenshot 2024-03-17 at 16 07 57" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/bac6edf9-4190-4764-b507-4d0968c54fbb">

Go back onto SMMS and right click on maintenance plans and refresh, newly made maintenance plan should appear. 

<img width="1440" alt="Screenshot 2024-03-17 at 16 09 56" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/57b4f6e5-e9e0-4bf2-9451-b6c2cc6df3f7">

<img width="1440" alt="Screenshot 2024-03-17 at 16 10 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/ab8ab8f4-64ad-4e52-87b0-e40a31c5b4fe">

Right click on the new plan and press execute. 

<img width="1440" alt="Screenshot 2024-03-17 at 16 11 22" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/627ecc06-efb4-4534-80dc-d4e64804ba93">

<img width="1440" alt="Screenshot 2024-03-17 at 16 19 04" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/0c2521b4-1175-4a6b-81c1-93d7ae127276">

Finally, let's modify the maintenance task to occur once a week on a Sunday.

<img width="1440" alt="Screenshot 2024-03-17 at 16 20 19" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/cd34e944-9c74-4ab0-b870-55fd67bdf876">

<img width="1440" alt="Screenshot 2024-03-17 at 16 20 36" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/5fdc7d5f-9856-4326-90e9-a0baeb2af31b">

<img width="1440" alt="Screenshot 2024-03-17 at 16 20 49" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/1f753195-a0bb-4e96-a2c0-af31483d0319">

We can verify the backup by checking in our container.

<img width="1440" alt="Screenshot 2024-03-17 at 16 22 51" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e1e18975-60cf-4c1d-a8d3-1c82ceb0681f">
