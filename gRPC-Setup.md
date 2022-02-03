### Description
You can create clean architecture project with **gRPC** either by using CLI or Visual Studio 2022

First We need to install **_clean architecture template_** using CLI and the command for the same is 

     dotnet new --install Neosoft.Technologies.Templates6.0

  The template is successfully installed.

#### Creating project using CLI
* In the command prompt head over to the folder where you want to create project and enter the following command => ```dotnet new neotech-ca6.0 -db MSSQL -com GRPC```
  
  Your project is created successfully.

#### By using Visual Studio 2022
* In the visual studio select **_Neosoft Technologies Clean Architecture (Neosoft Technologies)_** template and click **next**

  ![Template](https://user-images.githubusercontent.com/80381121/152112008-d2d07ff6-f7bf-4340-ad1b-c8a44cfd48f1.png)

* Give a name to your project and click **next**

  ![next](https://user-images.githubusercontent.com/42858836/147475356-b347e9dd-1f34-4610-aa4f-65fbc3481c6d.png)

* Now select **GRPC** from Communication Protocol dropdown and click **create**

  ![SelectDatabaseGrpcMSSQL](https://user-images.githubusercontent.com/80381121/152130172-2b7c5146-b143-4de2-8592-504ed53add64.png)

  Your project is created successfully.

### Code

The changes are reflected in the following files-

* **Added GRPC Project** 

  ![Screenshot (256)](https://user-images.githubusercontent.com/42858836/147475484-78656429-c225-4b8e-b808-d630597dac7d.png)



