## Introduction
This is a demo .NET Core WebAPI project that showcases a full-fledged enterprise solution for most business needs.

## Prerequisites
* Visual Studio 2019
* SQL Server 2014 and above

## Getting Started

<img align="right" src="https://user-images.githubusercontent.com/8641959/90038561-2771f000-dcf8-11ea-8d8a-e74a24d3a0f0.png" width="550"/>

1. Install the latest [.NET Core SDK](https://dotnet.microsoft.com/download)
2. Open the solution using Visual Studio 2019.
3. Under the **Presentation** folder, set **WebAPI_DotNetCore_Demo** as the startup project.
4. Under the same project, open **appsettings.json**, under the **ConnectionStrings** section, edit the connection string to your SQL Server instance's credentials.
5. Run the solution as console as shown by the image to the right (to see logs during execution).
6. Enjoy!

## Technologies
* ASP.NET Core 3.1
* EntityFramework Core 3.1 (_ORM_)
* Serilog (_Logging_)
* XUnit (_Unit test_) & Moq (_Dependency mocking_)
* AutoMapper (_Domain flattening and abstraction_)
* FluentValidation (_Data Validation_)
* Newtonsoft.Json (_Serialisation_)
* MailKit (_SMTPClient_)
* NSwag (_Swagger UI based on OpenAPI specifications_)
* Hangfire (_Background job processing_)

## Disclaimer
The choice of libraries and framework used is solely based on the author's preference and in no way suggests that one library is superior over another.

Much like in life, software engineering does not deal with absolutes, there is no best choice, only the most suitable choice.

## Overview
The following are included in the project for demonstration sake and are chosen to suitably provide enough information/context as to how each component work and complement each other in a real world scenario.

### Design Patterns and Considerations
* Use of Unit of Work pattern to regulate the repositories and manage each WebAPI request transaction.
* Use of Repository pattern to encapsulate and remove duplicate query logic, the direct use of `DbContext` creates queries that are duplicated everywhere in the business logic, hence violating the DRY principle.
* Dependency injection using ASP.NET Core's built in DI mechanism.
* Use of Options pattern to provide related settings in a strongly typed class which is then injected to relevant service classes.

### Solution structuring using Onion Architecture

<img align="right" src="https://user-images.githubusercontent.com/8641959/90036830-0b6d4f00-dcf6-11ea-9aae-88374941ba04.png" width="300">

The solution comprises of 3 major layers:
* Domain (_POCO classes that defines the database tables, relationships and constraints_)
* Application (_Interfaces and implementations for all business logic, interfaces for persistence and infrastructure_)
* Presentation/Infrastructure/Unit Test (_UI, infrastructure and persistence implementations_)

The dependency relationship points inwards like a layered onion, with **Domain** being the inner most layer, followed by the **Application** layer, then the **Presentation/Infrastructure/Unit Test** layer.

The red arrow in the diagram indicates the dependency relationship. The outer most layer can depend on any layer that it encapsulates, not just its immediate layer.

Pros:
* Benefits of this approach is that the external dependency **Presentation/Infrastructure/Unit Test** (outer most layer), can be easily swapped with another implementation without affecting the Application layer, as the business logic has no dependency on the outer layer.
* Unit tests of the application layer becomes possible even without the existence of the outer layer.

Cons:
* Extensive use of interfaces that might be confusing to junior developers.

***

### Code First Approach using EFCore
Packages:
* `Install-Package Microsoft.EntityFrameworkCore`
* `Install-Package Microsoft.EntityFrameworkCore.SqlServer`
* `Install-Package Microsoft.EntityFrameworkCore.Tools`
* `Install-Package Microsoft.EntityFrameworkCore.Design`
* `Install-Package Microsoft.EntityFrameworkCore.Relational`

Pros:
* The database can be created entirely with code alone.
* The source of truth for the entire application is the source code itself, with no external scripts or database to be setup for first run.
* In other words, the database can be maintained by version control system such as Git.
* The migration process intuitively generates both the `Up(MigrationBuilder migrationBuilder)` and `Down(MigrationBuilder migrationBuilder)` methods to help upgrade and downgrade the database, no need for rollback scripts to be written most of the time.
* Developers can be focused on writing code rather than dealing with SQL scripts.
* Developers still have the option to fallback to stored procedure should the LINQ queries becomes too complex or slow.

Cons:
* Some level of expertise in EFCore is to be expected from the developer, e.g. EFCore's convention over configuration behaviour, lazy/explicit/eager loading, entity tracking and so on.

***

### Logging with middleware approach using Serilog
Packages:
* `Install-Package Serilog.AspNetCore`
* `Install-Package Serilog.Sinks.MSSqlServer`
* `Install-Package Serilog.Enrichers.Environment`
* `Install-Package Serilog.Enrichers.Process`
* `Install-Package Serilog.Enrichers.Thread`

Pros:
* All incoming requests and outgoing responses can be logged in the middleware, this achieves a 100% coverage logging for the application.
* No explicit logging is required in the controller or service layer.
* Log level is configurable via `appsettings.json`.
* Logs from Microsoft, System or even external dependency can also be selectively configured in `appsettings.json`.
* Serilog enrichment such as MachineName, ProcessedId and ThreadId can be easily added both in `appsettings.json` and in the source code.
* Different Serilog sinks such as Console, MSSqlServer can be defined in `appsettings.json` and in the source code.

Cons:
* Basic knowledge of setting up Serilog, Serilog's Enrichers and Serilog's Sinks.

***

### Authentication and Authorization using JWT Bearer
Packages:
* `Install-Package Microsoft.AspNetCore.Authentication.JwtBearer`

The solution demonstrates the generation of JWT token using a symmetric signing key that is based on a user defined secret.

The validation parameters of the JWT are made configurable with the JwtSettings section in `appsettings.json`.

Policy based authorization is used by providing a custom `RoleAuthorizationRequirement` and `WebAPIDemoAuthorizationHandler`, which implements/inherits `IAuthorizationRequirement` and `AuthorizationHandler<RoleAuthorizationRequirement>` respectively.

Pros:
* Secured authenticated endpoints.
* Role based access to different API resources.
* Custom authorization handler opens up the possibility of more versatile authorization mechanism as the handler class is susceptible to dependency injection, which makes data access possible during the authorization process.

Cons:
* The approach used does not leverage on ASP.NET Core's `IdentityUser`, but rather a self defined User/UserRole/Role tables which will take more time to understand, this is to provide more versatility and control over the authentication and authorization process.

***

### Data Validation using FluentValidation
Packages:
* `Install-Package FluentValidation.AspNetCore`

Pros:
* All data that is passed to the API passes through this validation framework before reaching the controller, no explicit validation is required at the controller.
* Dirty data that does not obey the specified requirements will not be processed and a `400` will be returned.
* Rules are easily and intuitively defined by creating custom validator classes that inherit the `AbstractValidator<T>` class.
* Validator classes are cohesive and does not cloud the flow of business logic with multiple `if` and `else` checks.

Cons:
* Many validator classes need to be created.
* Dependency on FluentValidation on the Application layer.

***

### Data Mapping using AutoMapper
Packages:
* `Install-Package AutoMapper.Extensions.Microsoft.DependencyInjection`

Pros:
* Abstracts away the real database structure by mapping the domain objects to data transfer objects to be fed back to the client.
* This defines the depth of serialisation for data transfer objects, as compared to domain objects (may have self-referencing objects due to EFCore's relationship definition).
* Data transfer objects are often flattened and are more effective in transferring the data to the client.
* Mapping rules are easily defined using custom mapping profile classes that inherit the `Profile` class.

Cons:
* Many mapping profile classes need to be created.
* Dependency on AutoMapper on the application layer.

***

### Unit Tests using XUnit and Moq
Packages:
* `Install-Package xunit`
* `Install-Package xunit.runner.visualstudio`
* `Install-Package Moq`
* `Install-Package Microsoft.EntityFrameworkCore.InMemory`

Unit testing is made possible with the use of EFCore's `InMemory` database.

Pros:
* Systems under test that has a dependency on `DbContext` can be swapped and injected with an `InMemory` database.
* Business logic can be tested upon different data that exist only in memory.
* Moq enables dependencies that implements one or more interface to be generated and setup on runtime without creating fake classes.
* Business logic can be isolated and tested with the mocking of dependencies that can return different outputs, e.g. `HttpClient` dependency that returns dirty data or experiences down time, these are scenarios that are realistic yet unachievable through manual testing.
* Existing business logic is solidified with the existence of unit tests, developers can proceed to change and refactor codes without fear of breaking existing logic.
* If done right, this eliminates the need for regression almost entirely.

Cons:
* Developer needs to be well versed in certain design principles, e.g. dependency inversion and coding towards an abstraction.
* The confusion may arise during unit test with the dependency of `InMemory` database injection, remember, the unit test is on the business logic, not the persistence framework!

***

### Infrastructure coverage using SmtpClient and HttpClient
Packages:
* `Install-Package MailKit`
* `Install-Package System.Net.Http.Json`

Microsoft recommends the `MailKit`'s `SmtpClient` package over the existing `SmtpClient` due to lack of support for modern protocols in current `SmtpClient`.

The use of `HttpClient` is also demonstrated by the WeatherAPI endpoint that consumes a publicly available API by Singapore's NEA.

There are multiple approach when using `HttpClient`, `IHttpClientFactory` or a strongly typed service class are injected with a pre-configured `HttpClient`. The solution uses the latter approach as the former approach requires the client to be created from the factory each time an API is to be called.

Both these approaches eliminates the need to manage the lifetime of the `HttpClient` instance which might cause socket exhaustion if managed improperly.

***

### Swagger UI using NSwag
Packages:
* `Install-Package NSwag.AspNetCore`

Pros:
* A UI page detailing all the API endpoints and their expected json data can be served by appending `/swagger` at the end of the API base uri.
* Enable the use of `NSwagStudio` to generate API consumption code for different client code, e.g. C#/Typescript client code and so on. (Not covered in this demo project).

***

### Background job processing using Hangfire
Packages:
* `Install-Package Hangfire.AspNetCore`
* `Install-Package Hangfire.SqlServer`

This demo project only scratches the surface when it comes to the usage of this library, there are many other useful features that are yet to be explored.

Pros:
* Enables a long running job (e.g. sending Email using `SmtpClient`) to be ran independently in the background without delaying the completion of the WebAPI request.
* Retry mechanism can be implemented for jobs with high risk of failure.
* A UI dashboard is also available by appending `/hangfire` at the end of the API base uri to monitor jobs.