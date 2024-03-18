# Objectives 

* Configure a geo-replication for production database using a failover group.

* Test failover group to demonstrate the cyclical nature of the failover.

# Task 1: Set Up Geo-Replication for Azure SQL Database.

Geo-replication enhances data protection by establishing a synchronised copy of the production database in a secondary region. Ensuring continuous data availability and minimises potential downtime during unforeseen disruptions. This geographical separation is crucial as it bolsters redundancy and resilience, minimising shared risks.

* Move to restored database, select Replicas, select Create Replica.

<img width="1440" alt="Screenshot 2024-03-18 at 01 43 46" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/5c059d96-9e34-459f-a246-7580a0512575">

* Select Create new Server, select a new region for this server to be in. 

* create SQL verification details for the new server. 

<img width="1440" alt="Screenshot 2024-03-18 at 01 45 44" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/c1c82f50-c3d2-4a5a-97b9-2b7c0a13f34d">

<img width="1440" alt="Screenshot 2024-03-18 at 01 47 37" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/12df8d9a-555b-4fb3-9de5-2b5b6ce1461c">

* In the replication, select the new server with a different region and select basic storage. 

<img width="1440" alt="Screenshot 2024-03-18 at 01 50 30" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/455cfc1b-158f-41b7-8218-f4aaab8a6a4d">

* Review and create.

<img width="1440" alt="Screenshot 2024-03-18 at 01 54 18" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/7d651533-5c83-47bb-86ab-75c7f2693e6a">

Replica is Geo

<img width="1440" alt="Screenshot 2024-03-18 at 01 55 11" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/60ee47b9-0ab4-43ce-9404-5295648dc649">


# Task 2: Test Failover and Failback 

Go to the server associated with the restored database, this will be our production server, go to failovers and create a new group or select the new associated automatically made group.

<img width="1440" alt="Screenshot 2024-03-18 at 02 01 51" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/478ac164-9c8c-47a0-a963-0bdbe5741e81">

Select secondary server, assign a group name and configure database. 

<img width="1440" alt="Screenshot 2024-03-18 at 02 04 42" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/fb1d2179-f02a-4726-8a9e-43cdf033a6c9">

<img width="1440" alt="Screenshot 2024-03-18 at 02 04 24" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b1c59e1d-a65b-47fc-83f3-fbd2f561c225">

Select and create. 

<img width="1440" alt="Screenshot 2024-03-18 at 02 07 01" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/f48c918f-ed10-4dd4-a5d1-48ef2f57065d">

Once completed, navigate to the SQL Server hosted within the secondary region created. In this case the US-East region. Select failover groups tab the select the newly created failover group. 

<img width="1440" alt="Screenshot 2024-03-18 at 02 08 46" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/d9e72076-e25d-44bd-82fe-904e019748bb">

Select Failover to perform a planned Failover without losing the data within the database.

<img width="1440" alt="Screenshot 2024-03-18 at 02 10 39" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/69db5faf-e3b8-41f3-8916-3bfb7ad93f56">

Click yes, 

<img width="1440" alt="Screenshot 2024-03-18 at 02 10 54" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/de139ca5-7960-4541-af63-53b86027d054">

Notice the two servers swap roles.

<img width="1440" alt="Screenshot 2024-03-18 at 02 12 23" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/20fbe4d8-288f-421c-9a94-b3a7e774f856">

Select Failover again to fail the servers back to their original roles.

<img width="1440" alt="Screenshot 2024-03-18 at 02 15 13" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e0ce0c08-a016-435a-ab95-da3665ae0fff">

Geo Replication keeps the Azure SQL Database from having a higher levels of availability especially during Planned Maintenance periods.

Pages 7
Find a page…
[Home](https://github.com/WayneRose-95/Azure-Database-Migration/wiki)
[Milestone 1: Setting Up The Production Environment](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-1:-Setting-Up-The-Production-Environment)
[Milestone 2: Migrate to Azure SQL Database](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-2:-Migrate-to-Azure-SQL-Database)
[Milestone 3: Data Back Up and Restore](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-3:-Data-Back-Up-and-Restore)
[Milestone 4: Disaster Recovery Simulation](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-4:-Disaster-Recovery-Simulation)
[Milestone 5: Geo Replication and Failover](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-5:-Geo-Replication-and-Failover)
[Objectives](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-5:-Geo-Replication-and-Failover#objectives)
[Task 1: Set Up Geo-Replication for Azure SQL Database](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-5:-Geo-Replication-and-Failover#task-1-set-up-geo-replication-for-azure-sql-database)
[Task 2: Test Failover and Failback](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-5:-Geo-Replication-and-Failover#task-2-test-failover-and-failback)
[Milestone 6: Microsoft Entra ID Integration](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-6:-Microsoft-Entra-ID-Integration)
Clone this wiki locally
https://github.com/WayneRose-95/Azure-Database-Migration.wiki.git
Footer

