### Description
You can create clean architecture project with **_SQLite_** database either by using CLI or Visual Studio 2022

First We need to install **_clean architecture template_** using CLI and the command for the same is 

     dotnet new --install Neosoft.Technologies.Templates6.0

  ![Template6 0](https://user-images.githubusercontent.com/87525401/150730745-6d4dcc6d-9d52-46f4-a6d9-3524d33ce8ce.PNG)


  The template is successfully installed.


#### Creating project using CLI
* In the command prompt head over to the folder where you want to create project and enter the following command => **```dotnet new neotech-ca6.0 -db sqlite```**

  ![sqlite](https://user-images.githubusercontent.com/87525401/153549387-2caff4b3-e246-406d-aba1-e8ec60aa2fc7.PNG)
  
  Your project is created successfully.

#### By using Visual Studio 2022
* In the visual studio select **_Neosoft Technologies Clean Architecture (Neosoft Technologies)_** template and click **next**

 ![Template](https://user-images.githubusercontent.com/80381121/152287396-bf01a2bf-803b-4cba-b921-e1e39e849acb.png)

* Give a name to your project and click **next**

  ![Give Project Name](https://user-images.githubusercontent.com/92291258/147340550-c0aee501-920d-44b8-b835-97de73c246c1.PNG)

* Now select **SQLite** database from database provider dropdown and click **create**

  ![SqliteDb](https://user-images.githubusercontent.com/87525401/153551370-57a6a492-e926-4fff-bead-1de5166a1560.PNG)


  Your project is created successfully.

### Code

The changes are reflected in the following files-

* **HealthCheckExtension** 

  ![HealthcheckExtension](https://user-images.githubusercontent.com/87525401/153553759-658be7c5-e6d5-45a2-92c0-8130f96bc276.png)

* **IdentityServiceExtension**
  
  Respective migration files are also added.

  ![IdentityService](https://user-images.githubusercontent.com/87525401/153554400-7e17c220-c235-4be5-943a-36c343443cf7.png)

* **PersistanceServiceRegistration**

  Respective migration files are also added.

  ![PersistenceService](https://user-images.githubusercontent.com/87525401/153554993-22c0d961-e40b-4d7c-ab93-a7363bfa5a13.png)

* **DbFixture**

  ![Dbfixture](https://user-images.githubusercontent.com/87525401/153555478-a53f32b5-3ea4-43c6-bc01-f3a1e398bf8f.png)

### HealthCheckUI

  ![healthcheckui](https://user-images.githubusercontent.com/87525401/153557504-adb71107-f3bb-48b2-9656-6a26c811e349.png)

### Integration Test Case Result

  ![IntegrationSqlite](https://user-images.githubusercontent.com/87525401/153562058-f677bc30-03ff-4f95-93d0-f4b9fa0c745e.PNG)









