# Objectives

* To configure Entra ID authentication for the Azure SQL DB in order to enhance database security, and configure access permissions.

* To create a new user account with read only permissions to the Azure SQL Database.

# Task 1: Configure Microsoft Entra ID for Azure SQL Database

To configure Entra ID for the Azure SQL Database, navigate to the SQL Server, which the database has been restored to on production server.

Under settings, select Microsoft Entra ID then set admin. 

<img width="1440" alt="Screenshot 2024-03-18 at 02 28 00" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/0bfdb306-1b2c-454b-9b94-090da944f582">

Select the user account youd like to set as the admin. Then click Save.

<img width="1440" alt="Screenshot 2024-03-18 at 02 29 07" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b6846dec-1821-4173-a46b-bc9f1b12ec16">

<img width="1440" alt="Screenshot 2024-03-18 at 02 29 45" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4dae904b-b983-42b5-b19b-39bb02819fdb">

# Task 2: Create DB Reader User

On the Azure Portal, search for Microsoft Entra ID service. Click add, user, then create new user. 

<img width="1440" alt="Screenshot 2024-03-18 at 02 33 43" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/2dfc7aa0-818e-4da1-a14b-a60100d3ab4f">

Set the User Principal Name and display name. Review and create. 

<img width="1440" alt="Screenshot 2024-03-18 at 02 36 25" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/29adaeb6-a326-4464-bc15-33d75f424a00">

Create.

<img width="1440" alt="Screenshot 2024-03-18 at 02 36 31" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/dda159b4-6288-439d-8b2c-30f8c41052dd">

Within Azure Data Studio, connect to production database using SQL Authenication.

Run the following query to create a db_datareader user. Assigning read only role. 

CREATE USER [DB_Reader@yourdomain.com] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [DB_Reader@yourdomain.com];

<img width="1440" alt="Screenshot 2024-03-18 at 02 58 06" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/8d56c7cf-c667-457f-99bb-3f78954609e1">

Next disconnect from the database, and attempt to connect to it again using new Entra ID authenication.

This can be done within the connection window by changing the authentication to Entra ID authentication and adding a new account.

<img width="1440" alt="Screenshot 2024-03-18 at 03 00 49" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/16ff7c9e-722b-486a-a2d4-9a17ed3236a6">

Use another account and sign in with the new credentials for the read only account. 

<img width="1440" alt="Screenshot 2024-03-18 at 03 01 55" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/dd143403-30bf-4347-920d-a1d094b00ead">

<img width="1440" alt="Screenshot 2024-03-18 at 03 07 23" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/93ff1451-e174-4fa5-b673-193368e277aa">

<img width="1440" alt="Screenshot 2024-03-18 at 03 11 09" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/ff3ec5d7-e856-4d8c-bc0f-02f14121e055">

Sign in to Azure Data Studio. Make a query to test read only role of account. 

DELETE TOP(20) FROM [Person].[EmailAddress];

This confirms read only access of secondary account.

<img width="1440" alt="Screenshot 2024-03-18 at 03 13 05" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/887bfdb9-b7c8-4467-ac24-c052b22f9d8f">

