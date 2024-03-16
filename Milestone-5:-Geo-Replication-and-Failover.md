# Objectives 

* Configure a geo-replication for production database using a failover group.

* Test failover group to demonstrate the cyclical nature of the failover.

# Task 1: Set Up Geo-Replication for Azure SQL Database.

Geo-replication enhances data protection by establishing a synchronised copy of the production database in a secondary region. Ensuring continuous data availability and minimises potential downtime during unforeseen disruptions. This geographical separation is crucial as it bolsters redundancy and resilience, minimising shared risks.

* Move to restored database, select Replicas, select Create Replica.

<img width="1440" alt="Screenshot 2024-03-13 at 22 22 39" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/4a81661d-0664-4eb4-892e-c5b72b70c0b7">

* Select Create new Server, select a new region for this server to be in. 

<img width="1440" alt="Screenshot 2024-03-13 at 22 23 19" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/e9df1480-7188-4c3c-957d-37b666d193d4">

<img width="1440" alt="Screenshot 2024-03-13 at 22 24 09" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/a1a31d7f-a62a-4758-8f35-ef0340a0a9a6">

* create SQL verification details for the new server. 

<img width="1440" alt="Screenshot 2024-03-13 at 22 24 47" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/7dcec4c0-cdde-4abe-8477-1dbf6ba2e197">

* In the replication, select the new server with a different region and select basic storage. 

<img width="1440" alt="Screenshot 2024-03-13 at 22 25 36" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/01116f8f-349c-4e78-88c8-f8a872dc344c">

* Review and create.

<img width="1440" alt="Screenshot 2024-03-13 at 22 30 00" src="https://github.com/Jude-Everitt/Azure-Database-Migration/assets/147021206/b3011742-2a18-4576-b20d-3d53f227f9a5">

# Task 2: Test Failover and Failback 




