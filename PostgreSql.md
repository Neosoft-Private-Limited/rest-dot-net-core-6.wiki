### PostgreSql

You can create the **_Clean Architecture Project with PostgreSql Database_** either by CLI or by Visual Studio 2022

First we need to install **_clean architecture template_** using CLI and the command for the same is 

    dotnet new --install Neosoft.Technologies.Templates6.0

![Template6 0](https://user-images.githubusercontent.com/87525401/150730745-6d4dcc6d-9d52-46f4-a6d9-3524d33ce8ce.PNG)

  The template is successfully installed.

#### CLI
* Step 1:- Open the PowerShell in the folder where you need to create the project.
* Step 2:- Write this command:- 

   **```dotnet new neotech-ca6.0 -db PGSQL```**


![DatabaseCLIPgSql](https://user-images.githubusercontent.com/80381121/152332342-82b6ff90-43d0-4a26-9ce0-1a800f4afa76.png)

Your Project is created Successfully.

#### Visual Studio 2022
* Step 1:- In Visual Studio 2022, select the template **_Neosoft Technologies Clean Architecture_** and then click on **_Next_**.


![Template](https://user-images.githubusercontent.com/80381121/152287396-bf01a2bf-803b-4cba-b921-e1e39e849acb.png)

* Step 2:- Give the name of your Project and then click on **_Next_**.


![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Step 3:- Select the PGSQL Database from the Database Provider Dropdown and then click on **_Create_**.


![SelectDatabasePgSql](https://user-images.githubusercontent.com/80381121/152112715-b335454d-0a09-47b9-a4c6-79bfe46eee0d.png)


### Code

The changes are reflected in the following file.

* **HealthcheckExtension.cs**


![HealthCheck](https://user-images.githubusercontent.com/87525401/147347060-ee6cd47f-736a-4b5b-b9f6-f0d81e9d462c.PNG)


* **IdentityServiceExtension.cs**


    Respective Migration files are also created

![Identity](https://user-images.githubusercontent.com/87525401/147345514-e52292f9-af8c-4e21-ae77-8087cc088a4e.PNG)


* **PersistenceServiceRegistration.cs**


    Respective Migration files are also created


![Persistence](https://user-images.githubusercontent.com/87525401/147345572-37d0d1fd-9c7f-4d41-a32c-aac0bf17742e.PNG)


* **DbFixture**


![IntegrationTest](https://user-images.githubusercontent.com/87525401/147347070-3f6e8618-873b-4c0e-9e45-d11d10c604d5.PNG)

### HealthCheck Result

![Health](https://user-images.githubusercontent.com/87525401/147354494-1ea60053-9885-44cd-ac90-8f6fc23d2253.PNG)


### Integration Test Result

![postgresql](https://user-images.githubusercontent.com/87525401/147361156-c87d7e7f-636b-4da7-a5e3-b3c937d51126.png)


