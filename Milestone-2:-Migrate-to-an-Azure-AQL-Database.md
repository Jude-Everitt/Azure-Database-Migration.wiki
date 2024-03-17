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

<img width="1440" alt="Screenshot 2024-03-17 at 11 59 59" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/028c89aa-b66a-4ab5-aef1-9a653c7b0877">

Click Migrate to Azure SQL to start migration. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 00 09" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8ec2acd4-6d91-4f7d-a65f-f9bd273db817">

Select the database you want to migrate and click next. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 01 52" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/5746bbd2-d0c3-4289-add9-fd9c879d1e3f">

Click next on assessment page. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 02 57" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/fe653e13-babe-4e48-9045-a7b8f071267d">

Choose Azure SQL Database as the target and click next.  

<img width="1440" alt="Screenshot 2024-03-17 at 12 03 40" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/17e10a22-f20c-4fc0-bca9-d40ab4fc9898">

For step four, choose which Azure account you'd like to use. For the first time, youll have to link an account. Create a link and log in with you Portal credentials. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 21 59" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/29274447-4ef4-4222-a9a5-95bf9e0ce64c">

<img width="1440" alt="Screenshot 2024-03-17 at 12 22 06" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c2d9ae2a-0256-46eb-80b0-5e3fb399244d">

Now let's select the Azure SQL target, we need the location, resource group, DB Server & our login credentials.

<img width="1440" alt="Screenshot 2024-03-17 at 12 25 22" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d18796a3-ae8d-4468-86c4-69cc84f94392">

Once we connect we can select the SQL Database target.

<img width="1440" alt="Screenshot 2024-03-17 at 12 27 44" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d18b617f-1d40-4868-9c8d-ed822a564414">

Before continuing! We need to add Azure Database Migration Services onto our resource group. So go to your Azure Portal. Search Azure Database Migration Services. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 31 50" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f2a407fe-4ef0-4747-9831-6974ba75d28c">

Select database source and target type and service. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 32 48" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a650145b-6823-4fdf-8314-8411690e1d58">

Select the subscription and resource group youd like to work in. We will use the same resource as created earlier. Select your region and give the service a name. Review and Create.

<img width="1440" alt="Screenshot 2024-03-17 at 12 35 33" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/fcab4f23-73f9-465c-85bc-02da8b3cb281">

Create and wait for a successful deployment. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 38 33" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/95b81bca-404c-4f0a-bff5-b270009eeefb">

Now that's all setup, we can refresh the setup wizards & our DB Migration Service on Azure Data Studio.

Select the resource group and migration service you would like to work with. For our first time, this message will pop up as we have not installed an integration runtime yet. Click on configure integration runtime. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 41 18" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4c65100e-0e70-45d8-804d-6c6787b9cb63">

Select the option to set up self-hosted integration runtime on another Windows Virtual Machine. Click to configure manually. To open the shown tab. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 49 59" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c7205f12-5987-4024-bd84-d1afb801e3c4">

Follow the steps shown. Step one click the link to download integration runtime. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 52 58" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/35d89541-9806-491f-914a-fc70c2db9abb">

<img width="1440" alt="Screenshot 2024-03-17 at 12 53 06" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/621b8994-7c23-4233-b3f2-21fa71b4165b">

<img width="1440" alt="Screenshot 2024-03-17 at 12 54 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/294751a8-c4d6-4df1-a6ec-f55a472b8687">

Select the latest release. Or which ever latest version is compatible with your machine. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 55 06" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/5acfdfbf-e8a0-4a66-96b8-70290aa256a4">

Open downloaded file. 

<img width="1440" alt="Screenshot 2024-03-17 at 12 56 29" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/030c6875-c838-4e40-8054-274bbba529b7">

<img width="1440" alt="Screenshot 2024-03-17 at 12 57 43" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/472641ac-1794-4530-8a7c-3e5d76e01310">

<img width="1440" alt="Screenshot 2024-03-17 at 12 57 48" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e160d95b-9131-409b-97d1-e07ba885f142">

<img width="1440" alt="Screenshot 2024-03-17 at 12 57 51" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/92a4516a-5482-4b9e-9a58-74a637f03bd5">

<img width="1440" alt="Screenshot 2024-03-17 at 12 57 54" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/399e6bf2-f675-4145-a22a-401f6457d6e1">

<img width="1440" alt="Screenshot 2024-03-17 at 12 59 44" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f0ef245d-5b82-4131-bef4-02337b7083ec">

<img width="1440" alt="Screenshot 2024-03-17 at 13 01 46" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b6c78a7a-1cf4-4fe0-8154-79c527558cfd">

Then go back to the configuration options page and copy one of the keys. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 02 05" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/56bfde33-0d72-44cc-9324-25247a56a3db">

Copy the key into the register integration runtime box. Click register. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 03 31" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f281745c-bb82-4b1e-96fc-6906d52e1969">

When register successfully click finish on the next page. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 02 42" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/81301e2c-3644-406f-b17d-af5a3f0188df">

Taken back to the previous page after successfully registering, click launch configuration manager. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 03 31" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/dcb6f5ed-de29-4b9d-8872-df5fb0775835">

When successful this page will pop up to confirm status. Then we can move back onto Azure Data Studio.

<img width="1440" alt="Screenshot 2024-03-17 at 13 03 36" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4799ba18-8636-493a-8383-3a8d5b1b1739">

Click refresh to refresh the connection status. Should now be connected. Click next.

<img width="1440" alt="Screenshot 2024-03-17 at 13 10 18" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a755b9be-98f4-4f72-9550-404c2c3d93f1">

Enter source credentials. Click "edit" on select tables. To choose which tables of data to transfer. We will select all the tables. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 12 25" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/359bc631-9969-47b5-8fa7-36cc43b542f1">

Update.

<img width="1440" alt="Screenshot 2024-03-17 at 13 13 21" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4dd6357f-c837-495f-b01a-95d921b74e01">

Run validation! before pressing next. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 13 29" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/2f7896f4-1e2f-4706-92a4-868f3363a8d2">

<img width="1440" alt="Screenshot 2024-03-17 at 13 18 47" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d2fd4fd4-066c-4c1f-86ee-2f698978a135">

<img width="1440" alt="Screenshot 2024-03-17 at 13 18 59" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f09f85d4-6842-46f9-815d-543f6f9eb2fb">

When successful click next. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 19 15" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/fa9c8266-96ed-4051-90dc-cf3653458ac5">

Start Migration.

<img width="1440" alt="Screenshot 2024-03-17 at 13 19 20" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d72fe42e-fe23-4811-a3bc-08432b93ae6a">

Can check the progress of the migration here on Azure Data Studio. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 22 01" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/ce674304-0397-4231-9922-8b11168a357a">

# Task 6: Validate Migration. 

Once migration is completed it should show you the job is done. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 43 44" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/848bee17-2ec5-4d5c-96e2-6941f7c13a2c">

To validate the migration, check the migration status. It should say succeeded. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 44 27" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/dc79ddfe-25c2-48e1-bec7-07aebff59c0a">

Another way to validate the migration is to run a query. Go onto you production database. Go into tables, select a table, right click and select "Select top 1000". If successful the tables should now be filled with data. 

<img width="1440" alt="Screenshot 2024-03-17 at 13 44 38" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/1f7cd97e-9202-4a70-8ef3-e7d15382b9d7">

<img width="1440" alt="Screenshot 2024-03-17 at 13 44 56" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/bc01fcd6-1604-424c-ac4b-3e77dc756dfe">



