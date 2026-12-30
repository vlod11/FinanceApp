# Finance API

An ASP.NET Core and MongoDB API for financial data. Its gross written premium controller exposes `POST /server/api/gwp/avg`, which requests averages by line of business for the years 2008 through 2015.

## Stack and structure

- .NET 6, ASP.NET Core, MongoDB and Swagger.
- [`Web/`](Web) contains the API and startup code.
- [`Services/`](Services), [`Data.MongoDb/`](Data.MongoDb) and [`Core/`](Core) contain the service, persistence and domain code.
- [`Tests/`](Tests) contains service tests.

## Run locally

Install the .NET 6 SDK and run MongoDB locally. Check the `MongoDb` connection and database settings in the web project's configuration before starting the API. Open [`FinanceApp.sln`](FinanceApp.sln) in Visual Studio or Rider, or run:

```sh
dotnet run --project Web/Web.csproj
```

The `Web` launch profile specifies `http://localhost:9090` and `https://localhost:9091`, with Swagger at `/swagger`. The startup code invokes database seeding in debug builds, so use a separate local database when trying it. This older project has not been retested recently.
