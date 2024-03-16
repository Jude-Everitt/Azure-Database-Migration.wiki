# Objectives

* Create, deploy and connect to a Virtual Machine (VM) on Azure
* Install SQL Server and SQL Server Management Studio (SSMS)
* Use SSMS restore to create the projects production database. 

# Task 1:Provision a Windows Virtual Machine

On Azure portal search for and create a virtual machine.

<img width="1440" alt="Screenshot 2024-03-16 at 17 39 57" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8ef88ce5-30de-4690-a596-469777b5e690">

On the basics tab, create a new resource group for the project with your own subscription.

<img width="1440" alt="Screenshot 2024-03-16 at 17 42 12" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b66af1a2-9a01-46d1-93d3-2b4d3f529235">

Choose a Windows 10 or 11 image. 

<img width="1440" alt="Screenshot 2024-03-16 at 17 46 19" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4f7224c9-8096-4336-a3c8-0cb0d5340b9d">

Select a username and password. Confirm licensing before pressing review and create.

<img width="1440" alt="Screenshot 2024-03-16 at 17 48 43" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/57825199-d3b2-4e6a-a999-17939db24729">

Check initial validation has passed. Once passed click create.

<img width="1440" alt="Screenshot 2024-03-16 at 17 51 21" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3343e6c9-1bd6-42f0-8d4e-9866074026ca">

Wait for deployment to complete and then go to the resource. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 00 32" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/87397253-4696-4e01-b04d-bf9b575362fd">

# Task 2: Connecting to the Windows Virtual Machine

On the virtual machine resource click connect. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 04 43" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/66e28bf0-8d69-41ac-9bca-817015818d1f">

Download RDP file.

<img width="1440" alt="Screenshot 2024-03-16 at 18 08 00" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/07c54826-053f-4ba0-b752-a51be2b132ef">

On your device download Microsoft Remote Desktop. Drag the downloaded RDP file into the Microsoft Remote Desktop. Sign into the Virtual Machine with previously created username and password credentials. Click continue. 

When signing in, click no to each of these options, then accept. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 19 54" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d775cadf-2504-4d48-985c-aa1c5a5938a9">

Then click no to discovering networks. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 20 09" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/6ce4a9a5-626f-4249-abb8-86e0f043019d">

Now you are on your VM

![Screenshot 2024-03-16 at 18 20 16](https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/763f89a5-eb8b-41d9-84a7-c7545a2209ea)

# Task 3: Installing SQl Server and SSMS

IN(!) your virtual machine (not your local device), open an internet browser, and use this link to download the Developer Edition of SQL Server.

https://go.microsoft.com/fwlink/p/?linkid=2215158&clcid=0x809&culture=en-gb&country=gb

Once completed, click on Open file to open the installer.

Pick the basic option, agree to terms and install.

<img width="1440" alt="Screenshot 2024-03-16 at 18 25 17" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a1ae4de9-23e4-4c57-8759-e2f26fce3ef0">

<img width="1440" alt="Screenshot 2024-03-16 at 18 25 34" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8f5174db-6d7b-4c4d-8443-97d9599357ba">

<img width="1440" alt="Screenshot 2024-03-16 at 18 25 41" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/11902250-2bbd-441c-bd46-bd5389695f63">

Once installed, keep the window open, it will be needed to install SSMS. Validate the installation by pressing connect, close the window that pops up.

<img width="1440" alt="Screenshot 2024-03-16 at 18 30 50" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/80225ed7-75e2-496b-994f-6f66d4f57f36">

<img width="1440" alt="Screenshot 2024-03-16 at 18 30 54" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/1fc55185-e188-4144-87e3-91f0970f7b00">

Install SSMS

<img width="1440" alt="Screenshot 2024-03-16 at 18 33 02" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e72f2e05-541f-44a1-99b3-75826e7cb697">

A window will be popped up, press the link to download SSMS, Azure Data Studio is also included so will not need to be downloaded separately. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 33 10" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d96994b2-8dc5-46bc-a175-c46fe2d9b805">

Once downloaded, open the file and press install. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 34 14" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/1d053a16-8f26-4843-b26e-b12425cf6acd">

Once installed, click close. Then click close on the installer. You should now be able to open SSMS and Azure Data Studio. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 38 00" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3383d296-058e-43be-994d-0a75b05a0ff5">

<img width="1440" alt="Screenshot 2024-03-16 at 18 38 06" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/de55468f-19ad-4d08-b0c4-353688182faa">

# Task 4: Create the production database.

Within the virtual machine, open SSMS. When opening check the authentication is Windows Authentication and click connect with the default server name. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 41 58" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/867547fb-bf0c-433b-abb5-351bff944082">

On the virtual machine, open a browser and download the database .bak file via this link. 

https://aicore-portal-public-prod-307050600709.s3.eu-west-1.amazonaws.com/project-files/93dd5a0c-212d-48eb-ad51-df521a9b4e9c/AdventureWorks2022.bak

Once downloaded, move the file into the following directory in the virtual machine. 

C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup

The .bak file should now be here. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 55 23" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/05c7f524-96c1-4ee0-813b-ccfbce01a1e0">

On SSMS, go to database, right click and click restore database. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 56 22" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b30c5b09-c4a6-48d6-b0d7-961ae10a7c90">

On the pop up follow select device as the source and click on the "..." to find the file. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 57 51" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/3317db7b-de11-4e21-b508-90814c827f97">

Make sure backup media type is file then click Add.

<img width="1440" alt="Screenshot 2024-03-16 at 18 57 56" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/094403cc-147b-49d0-ab9d-2e837fbf4e0d">

Select the downloaded AdventureWorks2022.bak file.

<img width="1440" alt="Screenshot 2024-03-16 at 18 58 08" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8c1d2aed-216a-41de-90d4-3a2abc67a082">

<img width="1440" alt="Screenshot 2024-03-16 at 18 58 13" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/734af7f3-87e9-428c-b92a-b81bea102b25">

Verify backup media. Wait for verification to complete and be successful.

<img width="1440" alt="Screenshot 2024-03-16 at 18 58 39" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/529e391c-f95c-4bfd-8b64-5855074d188e">

Confirm. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 59 00" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a6a24190-e1cc-4b93-896e-9d0f91119149">

Should prompt the following window. 

<img width="1440" alt="Screenshot 2024-03-16 at 18 59 13" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c75dadc4-d05a-4297-a526-ad48f7843f0c">

AdventureWorks2022 should now be present. 

<img width="1440" alt="Screenshot 2024-03-16 at 19 16 08" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b8f264d4-32f3-4d41-ab63-14f3c3a5adb3">


