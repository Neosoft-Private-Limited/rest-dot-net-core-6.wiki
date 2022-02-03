### Description
You can create clean architecture project with **_MSSQL_** database either by using CLI or Visual Studio 2022

First We need to install **_clean architecture template_** using CLI and the command for the same is 

     dotnet new --install Neosoft.Technologies.Templates6.0

  ![Template6 0](https://user-images.githubusercontent.com/87525401/150730745-6d4dcc6d-9d52-46f4-a6d9-3524d33ce8ce.PNG)


  The template is successfully installed.

#### Creating project using CLI
* In the command prompt head over to the folder where you want to create project and enter the following command => **```dotnet new neotech-ca6.0 -db MSSQL```**

  ![DatabaseCLIMsSql](https://user-images.githubusercontent.com/80381121/152326554-110319c5-3e30-499f-9cb7-dd63dd297bcb.png)
  
  Your project is created successfully.

#### By using Visual Studio 2022
* In the visual studio select **_Neosoft Technologies Clean Architecture (Neosoft Technologies)_** template and click **next**

 ![Template](https://user-images.githubusercontent.com/80381121/152287396-bf01a2bf-803b-4cba-b921-e1e39e849acb.png)

* Give a name to your project and click **next**

  ![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Now select **MSSQL** database from database provider dropdown and click **create**

  ![SelectDatabaseMSSQL](https://user-images.githubusercontent.com/80381121/152112719-c7e92ae2-5ce3-4801-b8af-fecfa618297b.png)

  Your project is created successfully.

### Code

The changes are reflected in the following files-

* **HealthCheckExtension** 

  ![healthCheckExtension](https://user-images.githubusercontent.com/92291258/147347345-3c09a0bd-bd89-4cc3-9a36-e646e5eebde6.png)

* **IdentityServiceExtension**
  
  Respective migration files are also added.

  ![IdentityService](https://user-images.githubusercontent.com/92291258/147346585-78d309df-71e0-417c-8f32-0dd4507ad163.png)

* **PersistanceServiceRegistration**

  Respective migration files are also added.

  ![persistanceServiceRegistration](https://user-images.githubusercontent.com/92291258/147346586-024990a7-0769-40e0-82a2-5f2d2962eb7c.png)

* **DbFixture**

  ![apiIntegrationtest(DbFixture)](https://user-images.githubusercontent.com/92291258/147346587-130c5444-c4e1-484c-adad-245278edb621.png)

### HealthCheckUI

  ![HealthCheckUI1](https://user-images.githubusercontent.com/80381121/147356687-2e4e1985-00fe-4764-9389-20bc4d96cadd.png)

### Integration Test Case Result

  ![IntegrationTestCase](https://user-images.githubusercontent.com/87525401/147362122-bd750987-80f6-4584-8bed-ec6585a445a3.jpeg)

