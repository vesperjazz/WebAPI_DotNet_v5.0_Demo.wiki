## Introduction
This is a demo .NET Core WebAPI project that showcases a full-fledged enterprise solution for most business needs.

## Prerequisites
* Visual Studio 2019
* SQL Server 2014

## Getting Started
1. Install the latest [.NET Core SDK](https://dotnet.microsoft.com/download)
2. Open the solution using Visual Studio 2019
3. Under the **Presentation** folder, set **WebAPI_DotNetCore_Demo** as the startup project.
4. Under the same project, open **appsettings.json**, under the **ConnectionStrings** section, edit the connection string to your SQL Server's instance credentials.
5. Run the solution as console as shown below (to see logs during execution)

![](https://i.ibb.co/1bxsgPj/Web-APIDemo-Run-As-Console.png)

6. Enjoy!

## Technologies
* ASP.NET Core 3.1
* EntityFramework Core 3.1 (_ORM_)
* Serilog (_Logging_)
* AutoMapper (_Domain flattening and abstraction_)
* FluentValidation (_Data Validation_)
* Newtonsoft.Json (_Serialisation_)
* MailKit (_SMTPClient_)
* NSwag (_Swagger UI based on OpenAPI specifications_)
* Hangfire (_Background job processing_)
* XUnit (_Unit test_) & Moq (_Dependency mocking_)

## Disclaimer
The choice of libraries and framework used is solely based on the author's preference and in no way suggests that one library is superior over another.

Much like in life, software engineering does not deal with absolutes, there is no best choice, only the most suitable choice.

## Purpose
The following are included in the project for demonstration sake, they might not be of the best practice, but are chosen to suitably provide enough information and context as to how the each pieces work to complement each other in a real world scenario.

