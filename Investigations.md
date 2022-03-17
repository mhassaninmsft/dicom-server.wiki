Welcome to the dicom-server Cosmos DB wiki!

1. `dicom-server\src\Microsoft.Health.Dicom.Core\Modules\ServiceModule.cs` : contains many of the different service classes found ion the project

2. Classess responsible for parsing the dicom tags
```
services.AddTransient<IQueryParser<QueryExpression, QueryParameters>, QueryParser>();
services.AddTransient<IQueryParser<BaseQueryExpression, BaseQueryParameters>, WorkitemQueryParser>();
```
3. SQL Server Dependency injection site `dicom-server\src\Microsoft.Health.Dicom.SqlServer\Registration\DicomSqlServerRegistrationExtensions.cs` 

4. In order to react to Query changes, we need to implmenet the interface `QueryFilterConditionVisitor`. This will allow us to construct the Cosmos DB query expression to interact with the database to retreive the required dicom metadata files.


