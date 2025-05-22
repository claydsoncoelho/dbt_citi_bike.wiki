# As-Built Document - Citi Bike

# Introduction
This document outlines all the resources that composed the data platform tailored to 
Citi Bike business needs and operating context. It focuses on the platform’s architecture and 
implementation, supporting future data models and reports. The design addresses integration with 
current and future data sources, as well as security and governance. It also ensures efficient data 
ingestion and transformation to maintain manageable data volumes. The platform is designed to scale 
cost-effectively as data grows, supporting the development of the data products.

# Resource Addresses
This is a brief list of addresses to various resources that comprise the Alpine MDP:

| Name  | Address |
| ------------- | ------------- |
| Azure Blob Source Data | https://citibike4clay.blob.core.windows.net/citi-bike/data/  |
| Amazon S3 Bucket Source Data | http://snowflake-workshop-lab.s3.amazonaws.com  |
| GitHub | https://github.com/claydsoncoelho/dbt_citi_bike  |
| Snowflake| https://qhxkzjt-py85699.snowflakecomputing.com  |
| Power BI| https://app.powerbi.com/groups/me/reports/5b67c3fb-0ad1-4d61-87ba-bc51ff7c239f?experience=power-bi&subfolderId=8864  |
| dbt | https://cloud.getdbt.com/dashboard/98323/projects/393000/ |

# Architecture
The diagram below shows the architecture of the data platform and its resources. The details of each 
resource are presented in the next sections.

![Citi_Bike](https://github.com/user-attachments/assets/d6e04d86-25af-46ac-ac1b-2c9c45b31b70)

## Azure Storage Account

The Azure Storage Account contains all csv files with trip data for the entire year 2018.
**Address**: https://citibike4clay.blob.core.windows.net/citi-bike/data/

![image](https://github.com/user-attachments/assets/ff020fe3-e359-446d-a651-3c5092005de8)

## Amazon S3 Bucket

The Amazon S3 Bucket contains all json files with weather data of New York City.
**Address**: s3://snowflake-workshop-lab/weather-nyc
**Http Address**: https://snowflake-workshop-lab.s3.amazonaws.com

![image](https://github.com/user-attachments/assets/d7853ecc-45f6-4d14-90c0-aa1b66ef0895)

## Snowflake

A temporary Snowflake account was created for this project, which is likely expired by now, but the Snowflake components can be recreated in a new Snowflake account using the deployment script located in this repository, at **/not_dbt_resources/snowflake_deployment.sql**: https://github.com/claydsoncoelho/dbt_citi_bike/blob/prod/not_dbt_resources/snowflake_deployment.sql

### External Stages
Two external stages were created to access the files in their respective storage cloud providers:

| External Stage| Address |
| ------------- | ------------- |
| RAW.CITI_BIKE.AZURE_CITI_BIKE | azure://citibike4clay.blob.core.windows.net/citi-bike/data/ |
| RAW.CITI_BIKE.S3_NYC_WEATHER | s3://snowflake-workshop-lab/weather-nyc |

### Roles

The following roles were created in Snowflake:

![image](https://github.com/user-attachments/assets/6b897b0a-52e9-4fa4-915a-517719360ca5)

| Role | Description |
| ------------- | ------------- |
| ROLE_INGESTION | Used for ingestion tools to ingest data into Snowflake Raw database only. |
| DEV_ROLE_TRANSFORMATION| Used by dbt for data transformation across Snowflake DEV databases. |
| TEST_ROLE_TRANSFORMATION| Used by dbt for data transformation across Snowflake TEST databases. |
| PROD_ROLE_TRANSFORMATION| Used by dbt for data transformation across Snowflake PROD databases. |
| PROD_ROLE_REPORT| Used by Power BI for querying Snowflake PROD DW database only. |

Those roles were created following these Snowflake best practices:
* **Principle of Least Privilege**: Dictates that a user, role, or process should be granted only the minimum necessary permissions to perform its specific authorized functions, and no more. 
* **Role Hierarchy**: When creating roles that will serve as the owners of securable objects in the system, Snowflake recommends creating a hierarchy of custom roles, with the top-most custom role assigned to the system role SYSADMIN. This role structure allows system administrators to manage all objects in the account, such as warehouses and database objects, while restricting management of users and roles to the USERADMIN role.

### Databases
TBD