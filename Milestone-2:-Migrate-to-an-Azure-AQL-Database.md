# Objectives

* Provision an SQL Database on Azure 

* Migrate an on premise database to an SQL Database using SQL Server Schema compare and Azure SQL Migration on Azure Data Studio. 

* Validate a successful migration 

# Task 1: Set up an Azure SQL Database

In Azure portal search for SQL Database and click create. 

<img width="1440" alt="Screenshot 2024-03-16 at 21 23 29" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/7ed30c04-f701-4c72-b441-369e0763b7f5">

Use the correct subscription and resource group. We will use the resource group created earlier. 

The database will need to be associated with an SQL Server. We will create a new one for this database. So click create new server. 

<img width="1440" alt="Screenshot 2024-03-16 at 21 26 03" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/7a3143c3-cdec-405c-a87c-ba486147cb48">

On the server creation page. Give the server a name. Select the region you are working in. Use SQL authentication and assign username and password. Click OK to create. 

<img width="1440" alt="Screenshot 2024-03-16 at 21 29 24" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e3f5d279-44ec-44aa-b7b1-fc1923088ea0">

Back on the database creation. Selection production as database purpose. Configure the database storage. 

<img width="1440" alt="Screenshot 2024-03-16 at 21 34 07" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/1c696408-2477-4257-b705-ef13d66312b7">

On the storage configuration. Select BASIC! And Apply.

<img width="1440" alt="Screenshot 2024-03-16 at 21 35 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d6253924-3b1d-4917-8552-ec720431a535">

Keep everything else as default and review and create. 

<img width="1440" alt="Screenshot 2024-03-16 at 21 37 42" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c87192d8-6cd9-40d7-82e9-caa4e5243038">

<img width="1440" alt="Screenshot 2024-03-16 at 21 42 01" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c41dfd9b-28eb-4460-a810-74c8190dac89">

Lets add a firewall rule to our database. First get your public-ip address from within the virtual machine resource. Come back to the database, click set server firewall. 

<img width="1440" alt="Screenshot 2024-03-16 at 21 49 46" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/bc80c2d8-3126-4481-a1d8-a60d106af6d0">

Click selected networks. Add firewall rule. Create a name and input your public ip into as the start and end ip. Save. 

<img width="1440" alt="Screenshot 2024-03-16 at 21 51 57" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4c2b6899-327c-4fca-93cc-eb73e2349371">


# Task 2: Preparing for migration 

Download Azure Data Studio on your virtual mmachine. For us it was downloaded along with SMSS. 

If you used a different method use this link. 

https://go.microsoft.com/fwlink/?linkid=2242848

To perform the data migration process, Azure Data Studio will be used.

Azure Data Studio acts as a cross management tool for developing and managing databases.

Login to localhost with windows authentication to connect to the local SSMS Server

<img width="1440" alt="Screenshot 2024-03-16 at 21 56 40" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/9f760e58-3cf4-4c0e-bfdf-948f34bd62a2">

<img width="1440" alt="Screenshot 2024-03-16 at 21 58 52" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/0aa61e17-039a-439e-b6cc-47d4ebfeb072">


# Task 3: Connecting to Azure SQL Database

Connect to SQL database using SQL login details.

<img width="1440" alt="Screenshot 2024-03-16 at 22 01 29" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8ca8ac9f-9cf7-4fa6-852f-b7e298f3c690">

<img width="1440" alt="Screenshot 2024-03-16 at 22 04 30" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/20e0eb7f-72a# a-4690-aacb-066f2e019134">

# Task 4: Schema Migration 

On Azure Data studio install SQL Server Schema Compare as an extension. 

<img width="1440" alt="Screenshot 2024-03-16 at 22 08 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e1f8a7e9-66c0-4807-82ad-1c35d413ef37">

<img width="1440" alt="Screenshot 2024-03-16 at 22 10 18" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4b96936f-f196-4224-83aa-6b38ebdf749f">

Right click on localhost connection, compare scheme to Azure SQL Database, ensure localhost is source & SQL Database is target, also ensure the target database is the SQL Database we have created.

<img width="1440" alt="Screenshot 2024-03-16 at 22 11 28" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/afde8b11-ceaf-4b82-ab66-73cabe2ffa3c">

<img width="1440" alt="Screenshot 2024-03-16 at 22 12 15" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/9bb80f77-7bab-46e7-ad31-fb865ac64b4e">

Then click compare.

<img width="1440" alt="Screenshot 2024-03-16 at 22 12 31" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/1fdee355-9470-4224-bd86-a3a170f6ee50">

Once Compared, click apply. 

<img width="1440" alt="Screenshot 2024-03-16 at 22 17 09" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/1bb0510b-8242-435d-974a-7a485e96cbcf">

<img width="1440" alt="Screenshot 2024-03-16 at 22 17 21" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3fe38b54-48a1-4a87-813d-798850bb0285">

<img width="1440" alt="Screenshot 2024-03-16 at 22 18 38" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3e326f89-b5be-4bac-a9e3-026e57d7b4f6">

We can see all the tables have migrated to the target database, but they don't contain any data yet. 

<img width="1440" alt="Screenshot 2024-03-16 at 22 23 25" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d71d3c36-ee02-4675-bf60-20e00d81288d">

# Task 5: Data Migration

Install Azure SQL Migration Extension

<img width="1440" alt="Screenshot 2024-03-16 at 22 26 48" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a50a7bdf-fa32-4c3c-9400-2f5b30e9d9b9">

Navigate to the active servers.

Right click onto the local SQL Server hosted on the Azure VM and select Manage

<img width="1440" alt="Screenshot 2024-03-16 at 22 44 10" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/57f9f68d-b250-4e3d-8abc-736df8b5d063">

Click Migrate to Azure SQL to start migration. 

<img width="1440" alt="Screenshot 2024-03-16 at 22 50 05" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e57621bf-2cfd-4504-b265-f3993a3a8920">



